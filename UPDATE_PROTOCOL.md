# Update channel preparation

Status: inactive; no live manifest or APK published by this preparation.

Proposed endpoint: https://raw.githubusercontent.com/royanroyani/rworkspace-releases/main/manifest.json

Before activation, obtain the exact manifest parser contract from the current Muse build (field names, types, URL policy, size and SHA-256 handling, certificate validation, version comparison and failure behavior). Do not reuse the legacy testing schema without verification. Require HTTPS, trusted release URLs and safe redirects, package and signing certificate checks, SHA-256 and size verification before invoking Android installer. Reject downgrades and malformed manifests. Keep downloads private, clean temporary files after successful upgrade or failure, and preserve user data. Publish manifest only after owner approval and verified release asset availability.

Build and signing remain in Muse cloud. No GitHub Actions required.
