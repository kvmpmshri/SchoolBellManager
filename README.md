# School Bell Manager – GitHub Actions build project

This is the native Kotlin/Jetpack Compose Android starter project for the PM SHRI KV AFS Manauri school bell system. It includes the supplied Summer and Winter timetables, an editable Examination profile, Monday–Saturday scheduling, MP3 selection by event category, manual audio testing, and a GitHub Actions workflow that builds a debug APK in the cloud.

## Build an APK online for free using GitHub Actions

### A. Create a GitHub repository
1. Sign in at https://github.com/ (create a free account if needed).
2. Click **New repository**.
3. Name it `SchoolBellManager`.
4. For easiest no-cost build minutes, choose **Public**. If school policy requires privacy, choose Private; GitHub Free has a monthly Actions minutes allowance and usage limits may apply.
5. Click **Create repository**.

### B. Upload this project
1. Extract the downloaded ZIP on your computer.
2. Open the newly created GitHub repository.
3. Choose **Add file → Upload files** and upload the contents of the `SchoolBellManager` folder (not the outer folder itself).
4. Make sure the hidden `.github/workflows/android-apk.yml` file is uploaded at exactly that path. If the browser upload does not include hidden folders, create `.github/workflows/android-apk.yml` in GitHub using **Add file → Create new file**, then paste the workflow content from this project.
5. Commit the files to the `main` branch.

### C. Run the cloud build
1. Open the repository's **Actions** tab.
2. Select **Build School Bell Manager APK** from the workflow list.
3. Click **Run workflow** → **Run workflow**.
4. Wait for the run to finish with a green check mark.
5. Open the completed workflow run and scroll to **Artifacts**.
6. Download `SchoolBellManager-debug-apk` and extract it. The file inside is `app-debug.apk`.

A push to `main` or `master` also triggers a build automatically.

## Project requirements
- Android Gradle Plugin 8.7.3
- Gradle 8.9 (installed by GitHub Actions)
- JDK 17
- Android SDK Platform 35
- Minimum Android version: Android 8.0 (API 26)

## Timetable profiles

### Summer
- 07:20 – Morning Assembly Announcement
- 07:38 – Morning Assembly Dispersed
- 07:40 – Period I Start
- 08:20 – Period II Start
- 09:00 – Period III Start
- 09:40 – Period IV Start
- 10:20 – Recess Start
- 10:48 – Recess Close
- 10:50 – Period V Start
- 11:30 – Period VI Start
- 12:20 – Period VII Start
- 13:00 – Period VIII Start
- 13:40 – School Over

### Winter
- 08:00 – Morning Assembly Announcement
- 08:18 – Morning Assembly Dispersed
- 08:20 – Period I Start
- 09:00 – Period II Start
- 09:40 – Period III Start
- 10:20 – Period IV Start
- 11:00 – Recess Start
- 11:28 – Recess Close
- 11:30 – Period V Start
- 12:10 – Period VI Start (interpreted as PM)
- 12:50 – Period VII Start
- 13:30 – Period VIII Start
- 14:10 – School Over

## First use on the Android phone
1. Install `app-debug.apk` (you may need to allow installation from the browser/file manager used to open it).
2. Open School Bell Manager once.
3. Select SUMMER or WINTER manually, or choose EXAM and enter its custom events.
4. Choose MP3 files for ASSEMBLY, PERIOD, RECESS and DISPERSAL. This starter version assigns one sound file per event category.
5. Connect the phone's headphone/USB-C audio output to the PA amplifier AUX input and test at low volume.
6. Grant **Alarms & reminders** exact-alarm access when prompted. Grant notification permission if Android requests it.
7. In Android battery settings, set the app to Unrestricted / Don't optimize where available. Keep the phone charged and do not force-stop the app.
8. Enable automatic operation and test for several school days before relying on it.

## Important operational notes
- The app schedules Monday through Saturday and excludes Sunday.
- Seasonal timetable selection is manual; it does not switch based on calendar dates.
- Examination timing is entered in the EXAM timetable editor using one event per line: `HH:mm | Event name | CATEGORY`.
- Valid categories: `ASSEMBLY`, `PERIOD`, `RECESS`, `DISPERSAL`.
- Android exact alarms and background execution are affected by OS permissions and device-maker battery controls. Exact-alarm access must be granted. Force-stopping the app, shutting down the phone, revoking permissions, or aggressive battery management can interrupt operation.
- This workflow produces a **debug APK** for testing. It is not a Play Store release and is not signed with a school-owned release key. For long-term distribution, create and securely back up a release signing key and build a signed release APK.
- Test the complete system on the actual Android phone and PA amplifier. Do not use it as the only school bell until reliability has been verified over multiple days.

## Timetable editor format

Use 24-hour time, one event per line:

`09:15 | Examination begins | PERIOD`

The first version uses one MP3 per category, not a unique sound for each individual period. Per-event audio assignment and richer examination warning templates can be added in a later version.
