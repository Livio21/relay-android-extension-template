# Relay Android extension template

This is a standalone, separately installed Android **source extension** using Relay's Mihon-style source API. Relay verifies the APK signer against its signed repository catalog, then loads the declared `RelaySource`/`RelaySourceFactory` class from the APK.

## Before building

1. Replace `example.relay.source` everywhere with your stable package and extension ID.
2. Implement `RelaySource` or `RelaySourceFactory`; set the same stable ID in `relay.source.id` and the signed catalog, then declare its class in `relay.source.class`.
3. Set the same extension package name and APK certificate digest in the signed Relay repository catalog's `androidPackageName` and `androidSigningCertificateSha256` fields.
4. Build Relay's source API first, then build the extension with JDK 17: `../gradlew :relay-source-api:jar` followed by `../gradlew -p relay-android-extension-template :app:assembleDebug`.

## Publishing a repository

Run `scripts/create-signing-key.sh` once, place the generated public key in `repository.json` and Relay's trusted repository form, then run `scripts/sign-index.sh` after every `index.json` change. Commit `index.json` and `index.json.sig`; never commit `keys/`.

The committed catalog is a debug-only test release. Replace its APK URL, size, APK certificate digest, and artifact digest after producing your own signed release APK.

## Source API contract

Relay reads `relay.source.api`, `relay.source.id`, and `relay.source.class` from the extension manifest, verifies the API version and catalog identity, creates a child-first APK class loader, then instantiates the declared class. The `dev.relay.music.source.extension` feature marks the APK for source-extension tooling. Relay's source API itself is parent-loaded so the extension must use it as a `compileOnly` dependency and must not package a second copy.

The source owns its own HTTP API requests, authentication, and site parsing. Any endpoint or access method that yields playable audio is fair game: a documented API, the provider's own mobile/web API, a scraped page, the user's own account, or a DRM-protected path. Never embed a credential or ship an account of your own. Relay does not decrypt DRM; if the source handles it, it must do the decryption/remuxing itself and serve Relay a playable URL (loopback is allowed). Return normalised track records to Relay; never write Relay's database or control playback directly. The included demo source exposes three short test streams so browsing, search, and playback can be checked before building a real provider.

Beyond a plain public API, three source shapes are allowed. **Account-based sources** ask the user for their own credentials through `RelaySourceSetting` (`TEXT`) — never embed or log them. **Peer-to-peer sources** speak the network's protocol directly, log in with the user's account, and serve transfers over `http://127.0.0.1:<port>/...`. **DRM/local sources** handle any licence/decryption/remuxing themselves and serve the result from loopback. Relay's host rejects every `http://` URL except loopback (`127.0.0.1` or `localhost`). See `relay-extensions/EXTENSION_AUTHORING.md` §1.1 and §1.5 for the exact rules; the Soulseek source in `relay-extensions` is the reference implementation.

A source can also hand sign-in to Relay. Implement `RelaySourceAccount` with a `RelaySourceAccountSpec` (provider label, HTTPS authorization/token URLs, client ID, scopes); set the manifest and factory API level to 3 and register `relay://oauth/callback` on the provider's OAuth app for browser PKCE sign-in. For a provider's device-authorization flow, use `RelaySourceAccountSpec.deviceCode(...)`, set API level 4, and let Relay open the verification URL and poll for approval; a confidential device client may be supplied a client secret. The template itself remains API level 2; see `docs/SOURCE_API.md` for the browser and device-code account contracts.

Relay sends plain text for an all-field search and `title:`, `artist:`, or `album:` prefixes for field searches. Empty text is always a browse request.

Because trusted source code runs in Relay's process, only add repositories whose signing keys you trust. Relay keeps an APK disabled if its signer, source metadata, API version, or entry class fails validation.
