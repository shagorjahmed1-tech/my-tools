# My Tools — অল-ইন-ওয়ান টুলবক্স

**Package:** `com.shagor.mytools` · **Version:** 1.0 (versionCode 1) · minSdk 26, targetSdk 34
**Owner's private build: NO ads, NO premium, NO limits, NO watermark. Fully offline — no Firebase, no account, no server. The only network use is the in-app update check (a small version file on GitHub).**

One app, nine tools. The dashboard (graphite-navy glass + fresh mint) shows a greeting header, a crafted tile grid, and a **Recent** strip (latest note, today's planner tasks, latest scan — read live from the tools' own stores). Every tool is the real, proven engine from the owner's existing apps, copied into this project under its original package:

| Tile | Engine | Source project |
|---|---|---|
| Scanner | `com.shagor.myscanner.*` (camera/gallery → crop/perspective → filters → multi-page PDF, share as document; BD job-photo/signature sizing; annotate; App Lock) | Me Scanner — **minus** the Google/Drive account code, removed for this offline build |
| QR & Barcode | `com.shagor.meqrscanner.*` (live camera scan, full safety result screen, gallery decode, create QR, torch, history) | Me QR Scanner — with the freemium layer switched off (`LicenseStore.isPremium()` always true: no ads, no limits) |
| PDF Tools | new `PdfActivity` (framework PdfRenderer/PdfDocument) | merge, split (per-page to a folder, or a page range), compress, PDF→images, images→PDF |
| Notes | `com.shagor.mynotes.*` (text + checklist, folders, pin, search, per-note lock, reminders, JSON backup) | My Notes, full |
| Planner | `com.shagor.myplanner.*` (today/calendar/upcoming/done, daily-weekly-monthly recurring, reminders, stats, JSON backup) | My Planner, full |
| Calculator | `com.shagor.mycalculator.*` (standard + scientific, history, খাতা, special calculators, its own converter screen with land units + BMI + loan) | My Calculator, full |
| Converters | new `ConvertActivity` + pure-JVM `CalcTools` | length, weight, area (sq ft/m, acre, hectare, **শতাংশ = 435.6 sq ft, কাঠা = 720 sq ft, বিঘা = 20 কাঠা = 14,400 sq ft**), temperature, data (1024-based); BMI; age calculator; date difference |
| Device Tools | new `DeviceActivity` | flashlight (CameraManager torch), compass (rotation-vector/magnetic sensors, honest no-sensor state), stopwatch with laps + countdown timer, sound level meter |
| Image Tools | new `ImageActivity` | compress to a target KB, resize to exact pixels, job photo 300×300 ≤100 KB, signature 300×80 ≤60 KB on white |

**Settings** (gear on the dashboard): language (বাংলা default / English — one switch drives the dashboard, Scanner, Notes, Planner and Calculator, which share the same `lang` preference; the QR tool keeps its own in-tool language setting, and the dashboard switch also writes it), whole-app **App Lock** (salted-PIN + fingerprint/device unlock, `LockUi` pattern, its own `mytools_lock` preferences so it gates only the dashboard entry point), manual update check, About.

**Updater (standing standard):** Refresh/manual check in Settings, auto check on launch and on return to foreground after 5+ minutes, update dialog with both **Update now** (in-app download → system install) and **GitHub** (release page). Feed: `https://raw.githubusercontent.com/shagorjahmed1-tech/my-tools/main/update.json` (see `hosting/update.json`). Every copied module's own updater was repointed to this same feed, so an update check inside any tool offers the My Tools update.

## Honest limits

- **Sound meter is an approximate estimate**, from microphone amplitude — it is labelled as such in the app and is NOT a calibrated measurement.
- Compass accuracy depends on the phone's magnetic sensor and calibration; phones without the sensor get an honest "no sensor" message.
- Nothing in v1.0 has run on a phone yet (see below).

## Verification (actually run, 2026-12-07)

- Clean no-Gradle build (aapt2 → javac → d8 → zipalign → apksigner): **success**, 93 sources + ZXing jar, 2 dex files.
- APK: `my-tools-v1.0.apk`, 643,607 bytes. Badging: `com.shagor.mytools`, versionCode 1 / "1.0", minSdk 26, targetSdk 34, launchable activity `com.shagor.mytools.MainActivity`.
- Signing cert SHA-256: `808142a4840f0440fc2d58a0936c63beb47cdd5f203de06fe6802e11eee0809b` (new in-project keystore, alias `androiddebugkey`).
- JVM tests, all passing:
  - Notes store (from My Notes): **50 checks, 0 failures**
  - Planner store + recurrence (from My Planner): **71 pass, 0 fail**
  - Calculator battery (from My Calculator): **1216 passed, 0 failed**
  - QR decode/safety classification (from Me QR Scanner): **all passed**
  - CalcTools (new converters/BMI/age/date): **16/16** independent checks (plus the author's 20 assertions during development)

## Device-unverified (needs the owner's phone pass)

Camera flows (scanner capture/crop, QR live preview + torch + refocus), compass/sound-meter behaviour on real sensors, flashlight on real hardware, reminder alarms actually firing (Notes + Planner), biometric/Keyguard unlock paths, file-picker round-trips (PDF tools, image tools, notes/planner backup), in-app update download/install hand-off, and all visual rendering.

## Notes for future work

- Each copied module keeps its own internal settings/lock screens. The modules' own App Lock state shares one `applock` preference file across Scanner/Notes/Planner (a side effect of merging standalone apps); the dashboard gate is separate (`mytools_lock`). Session-unlock flags are per-module, so a tool may ask for its PIN again even after the dashboard was unlocked — expected in v1.0.
- Rebuild: `./build-apk.sh` (JDK + Android SDK under `~/workspace`). Source zip: `my-tools-v1.0-source.zip`.
