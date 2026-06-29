# Puvio Installer Builder

Wraps a URL + icon into signed Android (APK/AAB) and Electron (EXE/DMG) installers.

Triggered by Puvio via `workflow_dispatch` on `.github/workflows/build.yml`.
Uploads artifacts back to Puvio with an HMAC-signed POST to `PUVIO_CALLBACK_URL`.

Secrets required (already installed):

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `BUILDER_CALLBACK_SECRET`
- `PUVIO_CALLBACK_URL`

Do not commit secret values or replace the Android keystore — every APK ever
published by Puvio is signed with it, and rotating the upload key breaks updates
for end users.
