# FOUNDER OS — Delivery Report

**Date:** 9 November 2026  
**Package:** `com.founderos.app`  
**Build:** debug APK, Kotlin 2.2.10, Jetpack Compose, Material 3, min SDK 29, target/compile SDK 36

## Delivered

- Complete Android Studio project in `FounderOS/`
- Debug APK: `app/build/outputs/apk/debug/app-debug.apk`
- Build/install/API/privacy documentation: `README.md`
- Manual and runtime test documentation: `TESTING.md`
- This honest delivery report

## Build and test status

| Check | Result |
|---|---|
| `.\gradlew.bat assembleDebug` | Passed |
| `.\gradlew.bat testDebugUnitTest` | Passed — 8 tests, 0 failures, 0 errors, 0 skipped |
| Debug APK size | 72,600,764 bytes (69.24 MiB) |
| `.\gradlew.bat lintDebug` | Passed — 0 errors, 23 warnings, 23 hints |
| Signed release build | Not produced |

Lint warnings are dependency-version notices, Compose style suggestions and OEM/SDK target notices, not build failures.

## Runtime environment

- Emulator: Pixel 6 Pro, API 36, headless, host-GPU rendering
- App: debug build installed with `adb install -r`
- Data inspected through `adb shell run-as com.founderos.app`
- The emulator clock advanced from 7 Nov to 9 Nov 2026 during the test session. Seeded 7 Nov tasks then appeared overdue; that is expected date behavior.

## Verified at runtime

### Core app and navigation

- App opens directly to the dashboard; no login, registration or account screen
- Home, Schedule, Learn, Startup and Profile destinations render and navigate
- Dashboard greeting, date, online badge, notification count, progress ring, quick actions, priorities and analytics render
- Profile, settings, alerts and all feature links open without a crash

### Schedule and tasks

- Daily, weekly and monthly views render
- 5 AM timetable template renders with real blocks and durations
- Task list, search, category filters and task actions render
- Task creation and completion persist to `tasks.json`
- WorkManager task-reminder job was queued for the task's due time

### Alarms and notifications

- Exact-alarm permission status refreshed correctly after granting `SCHEDULE_EXACT_ALARM`
- One-time exact alarm fired through `AlarmManager`
- Full-screen `AlarmRingingActivity` appeared with SNOOZE and DISMISS
- Snooze updated `snoozeUntil`/`nextAt` and re-fired the alarm after the snooze interval
- Dismiss disabled the one-time alarm and cleared its notification
- Enabled daily alarm was restored after reboot; the emulator delayed `BOOT_COMPLETED` by about 3 minutes 19 seconds before `BootReceiver` ran and scheduled it exactly. The delay was system broadcast scheduling, not an app failure.
- Notification permission was granted and Alerts reported the real status

### Learning and English

- All 28 seeded subjects render with roadmaps, lessons and resources
- Subject detail, roadmap and resource tabs render
- English vocabulary learned state persisted
- English speaking practice minutes persisted and appeared in analytics

### Startup and finance

- Client, project and income records were created and persisted
- Finance totals and monthly target gap updated from real records
- CSV export wrote a real file with quoted fields and a correct header
- Default monthly target is ₹40,000 and is editable in Settings

### Fitness, kickboxing, exams, habits, notes and mentor

- Workout session persisted and appeared in workout history
- Body metric persisted and displayed
- Kickboxing technique completion persisted and the completion count updated
- Exam dates 17/20/25 Nov 2026 rendered with countdowns; syllabus topic completion persisted
- Habit check-in persisted to `habits.json`; daily habit ring shows a clean count such as `0/8`
- Note creation persisted and appeared in the notes library
- Offline mentor used real local task, exam, finance and workout data; new responses show a readable exam date, not raw epoch millis
- Analytics used only real local records created during testing

### Backup, import and reset

- JSON backup exported through SAF
- Valid backup imported successfully
- Invalid `{}` file was rejected **before** the replacement confirmation appeared; local data remained unchanged
- Reset returned to Home, reseeded templates, cleared test records and left alarms disabled

### Visual modes and YouTube

- Battery Saver saved and produced no continuous idle frame drops in the tested build
- Reduce-animation and Battery Saver paths stop the continuous background/orbital/badge animations
- With no YouTube API key, the app showed an honest no-key state and opened a real external YouTube search

## Fixes made during runtime hardening

- Fixed startup crash caused by `JsonStore` property initialization order
- Fixed habit ring showing a raw `Habit(...)` list instead of a count
- Fixed monthly target field showing `40000.0` instead of `40000`
- Fixed offline mentor showing raw exam epoch millis
- Removed double period in invalid-import message
- Backup is now validated before the user is asked to confirm replacement
- Battery Saver and Reduce Animations now avoid starting continuous background/orbital/badge animations
- Earlier hardening also covered stale alarm guards, alarm/notification cleanup, boot restoration, import envelope validation, CSV injection protection, task-reminder cancellation and alarm recovery

## Not verified / known limitations

- No physical-device or OEM-specific testing was performed. OEM battery managers may delay or block alarms and background work.
- Actual arrival of a WorkManager task reminder at its due time was not observed; only the queued job was verified.
- Quiet-hours suppression was not exercised.
- Notification action buttons (Snooze/Dismiss from the notification) and custom sound URI fallback were not separately exercised.
- Live YouTube results, quota errors and deleted/private-video handling require a user API key and were not exercised.
- AI mentor with a real endpoint or invalid key was not exercised.
- No Android instrumentation/UI tests are included.
- No signed release build was produced.
- JSON writes are asynchronous; a disk write failure may not surface immediately in the UI.
- Import is not transactional across every JSON collection.
- Backups can contain configured YouTube/AI API keys; store them privately.
- Debug-build cold start measured about 17 seconds after a reboot and about 7.5 seconds warm on the emulator. This is not representative of a release build on a physical device.

## How to build and install

```powershell
cd "C:\Users\kadup\OneDrive\Documents\Default Project\FounderOS"
.\gradlew.bat assembleDebug
adb install -r "app\build\outputs\apk\debug\app-debug.apk"
```

The app needs no account or backend. Grant notification permission for alarm notifications. On Android 12+, allow exact alarms from the Alarms or Alerts screen for precise delivery. Optional YouTube and AI features require user-supplied credentials.
