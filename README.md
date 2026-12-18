# Imposed Wallet Releases

Official Android production releases for Imposed Wallet.

- Application ID: `com.imposed.wallet`
- Current source version: 1.2.0 (version code 3)
- Supported assets in this build: Bitcoin (BTC) and Scala (XLA)
- Minimum Android version: Android 8.0 (API 26)
- Release APKs are published here and exposed to Imposed Store through `latest.json`.

## Build pipeline

The workflow downloads the private `imposedentertainment-art/imposed-wallet` source using the `IMPOSED_SOURCE_TOKEN` Actions secret, then builds against pinned ScalaVault and Scala MobileMiner upstream revisions.

The release workflow expects these repository Actions secrets:

- `IMPOSED_SOURCE_TOKEN`: read-only Contents access to the private wallet source repository.
- `WALLET_SIGNING_KEYSTORE_B64`: Base64-encoded persistent Android signing keystore.
- `WALLET_SIGNING_STORE_PASSWORD`
- `WALLET_SIGNING_KEY_ALIAS`
- `WALLET_SIGNING_KEY_PASSWORD`

Do not rotate or replace the signing keystore after publishing. Future releases must use the same signing identity so Android can update the installed app.

## Security

Back up wallet recovery phrases offline. Mining is optional and does not guarantee rewards. This project has not undergone an independent security audit; do not store significant funds in an unaudited release.
