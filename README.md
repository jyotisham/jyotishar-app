# jyotishar-app

Mobile panchāṅga app: generates a daily panchāṅga on-device from
your phone's GPS location or saved locations, and exports it as an
`.ics` calendar. A thin Capacitor (WebView) wrapper around the same
pure-JavaScript engine that powers the
[jyotishar website's JS calendar page](https://jyotisham.github.io/jyotishar/panchanga-js/) —
no server, no network needed after install.

The JS engine (`www/js/panchanga.js`, shared with the website) is a
low-precision ephemeris (~1–2 arcmin for the Moon): sunrise/sunset
and tithi boundaries can differ by a few minutes from the
research-grade DE441 tables. For exact calendars, use the
[Calendar Lookup](https://jyotisham.github.io/jyotishar/lookup/).

## Build locally

Prerequisites: Node 20+, JDK 21 (the Gradle build auto-provisions
it via the foojay resolver if your default JDK is older), Android
SDK (`ANDROID_HOME`).

```bash
npm install
npx cap sync android
cd android && ./gradlew assembleDebug   # debug APK
./gradlew bundleRelease                 # release AAB (signed if keystore.properties present)
```

## Release signing

Release signing reads `keystore.properties` in the repo root
(gitignored) pointing at an upload keystore `.jks` (also
gitignored). Without it, `bundleRelease` produces an unsigned AAB.

A local upload key has been generated for this project
(alias `jyotishar`, SHA-256
`17:DA:D4:D3:A6:68:87:74:59:7F:71:6E:4E:8A:9C:DF:DC:9F:3C:C2:AB:0E:DB:EB:64:BB:16:2F:67:E4:C6:9C`,
file `jyotishar-upload.jks`, password in the local
`keystore.properties`). **Back this file up somewhere safe** — it is
the Play upload key; losing it means requesting a key reset from
Google. To sign CI builds, add these GitHub repo secrets
(Settings → Secrets and variables → Actions):

- `JYOTISHAR_KEYSTORE_B64` — base64 of the `.jks` file
- `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`

Alternatively generate your own key
(`keytool -genkeypair -keystore jyotishar-upload.jks -alias jyotishar -keyalg RSA -keysize 2048 -validity 10000`)
and use that instead.

## Google Play release

One-time setup (needs your Google account):

1. Create a [Google Play Console](https://play.google.com/console)
   developer account ($25 one-time fee) and complete identity
   verification.
2. Create a new app: name **jyotishar Panchanga**, package name
   **`com.jyotisham.jyotishar`** (must match `capacitor.config.json`
   and `android/app/build.gradle`), category Reference/News.
3. Fill the store listing (short/full description, icon — generate
   a 512×512 icon and feature graphic), content rating
   questionnaire, target API level (35), privacy policy URL
   (e.g. the jyotishar site), data-safety form (app collects no
   data; location is used on-device only).
4. Upload the signed `.aab` from CI (Actions → latest
   "Build Android AAB" run → artifact `jyotishar-release-aab`) or a
   local `bundleRelease` build — first to an internal/closed
   testing track, then promote to production.
5. For later updates: bump `versionCode`/`versionName` in
   `android/app/build.gradle`, rebuild, upload the new AAB.

## License

MIT. See [jyotishar](https://github.com/jyotisham/jyotishar) for the
Rust computation engine and the
[jyotisha](https://github.com/jyotisham/jyotisha) Python package.
