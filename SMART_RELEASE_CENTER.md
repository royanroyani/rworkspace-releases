# Smart Release Center — implementation contract draft

Build and sign in Muse; GitHub is distribution only. No routine Actions builds. UI: installed version, available version, release notes, download size, progress, cancel/retry, verified ready-to-install status, Android installer confirmation and success on next launch. Preserve navigation during download. Verify HTTPS trusted hosts, redirects, SHA-256, byte size, package ID, versionCode and signing certificate before install. Clean temporary APKs after successful upgrade or failed/cancelled download. Never silently install or downgrade. Handle unknown-source permission and interrupted downloads safely.

Proposed endpoint: https://raw.githubusercontent.com/royanroyani/rworkspace-releases/main/manifest.json

Manifest schema must be agreed with Muse against actual parser before activation. No live manifest yet. Release sequence: owner approval, device QA, signed APK and checksum verification, upload release asset, independently download and verify, publish manifest last. No private keys, secrets or customer data in GitHub.
