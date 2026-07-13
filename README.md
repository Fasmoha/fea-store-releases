# Fea Store Releases

Public host for the **Fea Store customer app** (`flutter_2`, package `com.fea.store`) APKs and the
source of truth for its **in-app self-update**.

The app checks `GET /api/public/store/app-update` (store-service) on launch and compares its installed
`versionCode` against the active release. The APK binary itself is hosted **here** as a GitHub Release
asset (public `browser_download_url`), so on-device downloads need no auth token.

Update metadata (version, changelog, `mandatory` flag, `minSupportedVersionCode`) is **not** stored in
this repo — it is edited by an admin in **Fea-Admin → System → Fea Store Release**, which writes to the
`app_client_releases` table via `PUT /api/store/admin/app-release`.

## Release runbook

1. **Bump the version** in `flutter_2/pubspec.yaml` — e.g. `version: 0.5.1+2` (`versionName+versionCode`).
   The `+N` build number is the `versionCode`; it MUST increase every release.
2. **Build the release APK** (from `flutter_2/`):
   ```
   flutter build apk --release
   ```
   Output: `build/app/outputs/flutter-apk/app-release.apk`.
3. **Publish a GitHub Release** here and attach that APK:
   ```
   gh release create v0.5.1 build/app/outputs/flutter-apk/app-release.apk \
     --repo Fasmoha/fea-store-releases --title "v0.5.1" --notes "What's new…"
   ```
4. **Copy the asset URL** (`…/releases/download/v0.5.1/app-release.apk`).
5. In **Fea-Admin → Fea Store Release**, set: version name (`0.5.1`), version code (`2`), the download
   URL, changelog, and toggle **Mandatory** if this is a critical fix. Optionally set
   *Min supported version code* to force-gate everyone below a floor.

## ⚠️ Signing must be consistent

The app installs its own APK over itself, so Android requires the update APK to be signed with the
**same key** as the installed build. `flutter_2` currently signs `release` with the local **debug**
keystore (`android/app/build.gradle.kts`), so:

- Building every release on the **same machine** keeps the debug keystore consistent → self-install works.
- For CI or multi-machine builds, configure a dedicated **release keystore** (`keystore.properties` +
  `signingConfigs.release`) so signatures always match. A signature mismatch fails the install.
