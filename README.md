# FOUNDER OS

A native Android personal operating system for study, coding, startup work, fitness, kickboxing and daily execution.

**FOUNDER OS is local-first and account-free.** It opens straight to the dashboard. There is no login, registration, account, server, app-level Room/SQLite database, Firebase, Supabase or mandatory cloud sync. WorkManager keeps its own internal scheduling database for background jobs; that is not used to store any notes, tasks, finance or learning data.

- **Package:** `com.founderos.app`
- **Language:** Kotlin + Jetpack Compose + Material 3
- **Architecture:** MVVM, Navigation Compose, DataStore Preferences, local JSON documents
- **Min SDK:** 29 (Android 10)
- **Target / compile SDK:** 36
- **Build system:** Gradle 8.14.3, Android Gradle Plugin 8.13.0, Kotlin 2.2.10, JDK 17

---

## What is implemented

### Dashboard

The dashboard shows:

- Greeting, date, avatar initials, online/offline badge and a notification indicator
- Daily progress ring and a Canvas-projected 3D orbital core
- Today's priorities and completion controls
- Next timetable block and next scheduled alarm
- Academy progress, coding challenge count, active projects, monthly income, weekly workouts and next exam
- Weekly productivity chart based on real completed tasks and habit check-ins
- Motivational message, achievement badges and an overdue-task warning
- Eight quick actions: **Add task**, **Set alarm**, **Learn**, **Workout**, **Project**, **Income**, **Note**, **Review**

No analytics value is fabricated. Empty charts stay empty and explain why.

### Schedule, timetable and tasks

- **Daily**, **weekly** and **monthly** views
- Editable 5 AM timetable template with blocks, categories, start/end times and enable/disable
- Task title, notes, category, priority, due date/time, duration and recurrence (`None`, `Daily`, `Weekly`)
- Completion, overdue detection, rescheduling (`+1 day`) and monthly-date task creation
- **Task reminders** at the due time via WorkManager. These are local notifications and may be slightly late because WorkManager is not an exact alarm.
- Daily/weekly/monthly summaries of blocks, minutes and task counts

### Real alarms

Alarms use Android `AlarmManager`, not in-app timers.

- One-time, daily and weekly alarms by selecting days
- Custom label, category, sound URI, vibration and snooze duration
- Exact alarms when `SCHEDULE_EXACT_ALARM` is available
- Honest fallback: when exact permission is off, an inexact 10-minute window is scheduled and the UI says it may be late
- Full-screen alarm activity, notification actions for **Snooze** and **Dismiss**
- Missed-occurrence tracking and one-time-alarm disabling after a miss
- Boot, package-replacement, time-change and timezone-change restoration
- Quiet hours for routine nudges. Explicit alarms still ring.
- Permission status is refreshed when the alarm/alerts screens resume

The app never reports an alarm as scheduled unless `AlarmManager` accepted it. If scheduling fails, the failure is shown instead of a false success message.

### Learning Academy

- 28 seeded subjects with beginner/intermediate/advanced roadmaps
- Lessons typed as **Reading**, **Practice**, **Exercise**, **Assignment** or **Project**
- Lesson completion, per-lesson notes, estimated duration and continue-learning entry point
- Learning streak based only on explicitly logged learning/coding/startup minutes
- Quizzes, notes, saved resources and bookmarks
- Hindi and English YouTube search resources
- Optional **live YouTube discovery** using a user-supplied YouTube Data API v3 key
- Live results show real title, channel, thumbnail, duration, upload date and description
- Save a real result to local resources, open it in YouTube, or verify video availability
- Explicit handling for missing key, offline state, quota/API errors, empty results and unavailable/private/deleted videos
- With no API key, the app opens real YouTube search URLs in the browser. It does not invent video IDs, titles, channels or availability.

### Coding Lab

- Seeded coding challenges across JavaScript, Python, SQL, HTML/CSS and more
- Language and difficulty filters
- Prompt, starter code, solution, notes and completion tracking
- Explicit coding-minute logging for analytics

### Startup Hub

- Company/profile information, services and goals
- Projects with client link, status, priority, deadline, progress, budget, tasks and notes
- Client pipeline from new lead through won/lost
- INR finance ledger with income/expense, paid state, category, note and client link
- Default monthly target of **₹40,000** (editable; the requested range is ₹30k–₹50k)
- CSV export through the Storage Access Framework
- Business education lessons

No seeded client, project, payment or income record is presented as real data.

### Fitness, kickboxing and exams

- Calisthenics workout logging with exercise sets/reps/weight
- Body metrics (weight, chest, waist, arms)
- Kickboxing technique lessons, checklists, safety notes and Hindi/English search links
- Editable exams with the user-provided dates:
  - **17 November 2026** — Operating Systems
  - **20 November 2026** — Software Engineering & Testing
  - **25 November 2026** — Advanced Computer Networks
- Syllabus checklists, notes, paper URLs and mock scores

### English, habits, notes, mentor and analytics

- English vocabulary with meanings/examples, learned state and speaking/writing practice logs
- Habit schedules, check-ins, streaks and optional habit reminders
- Notes library with categories, pinning, links and search
- Optional AI mentor with any OpenAI-compatible endpoint
- Offline rule-based mentor that works without a key or network
- Analytics derived from local records only
- Achievements unlocked from real activity

### Backup, settings and privacy

- JSON backup export and import through the Storage Access Framework
- Backups are parsed and validated before the replacement confirmation appears; invalid files leave local data untouched
- Atomic JSON writes, `.bak` copies, malformed-file quarantine and backup recovery
- Settings for identity, visual mode, reduced animations, notifications, quiet hours, YouTube key, AI endpoint, default resource language and monthly target
- **Standard**, **Enhanced 3D** and **Battery Saver** visual modes
- Offline/online indicator based on validated Android network capability

---

## Project structure

```
FounderOS/
├─ app/
│  ├─ build.gradle.kts
│  └─ src/
│     ├─ main/
│     │  ├─ AndroidManifest.xml
│     │  ├─ res/                         # theme, icons, strings
│     │  └─ java/com/founderos/app/
│     │     ├─ FounderApp.kt              # Application, repository, channel setup
│     │     ├─ MainActivity.kt            # entry point, permissions, resume rescheduling
│     │     ├─ FounderViewModel.kt        # app actions and transient UI state
│     │     ├─ core/
│     │     │  ├─ Models.kt               # serializable domain models and helpers
│     │     │  ├─ Seed.kt                 # curriculum, templates, exams
│     │     │  ├─ JsonStore.kt            # atomic local JSON persistence
│     │     │  ├─ FounderRepository.kt    # CRUD, analytics, backup, import, reset
│     │     │  ├─ SettingsStore.kt        # DataStore preferences
│     │     │  └─ Network.kt              # connectivity, YouTube API, AI client
│     │     ├─ alarm/
│     │     │  ├─ AlarmScheduler.kt       # real AlarmManager scheduling
│     │     │  ├─ AlarmReceiver.kt
│     │     │  ├─ AlarmActionReceiver.kt  # snooze/dismiss notification actions
│     │     │  ├─ BootReceiver.kt
│     │     │  ├─ AlarmRingingActivity.kt
│     │     │  ├─ AlarmPlayer.kt
│     │     │  └─ NotificationHelper.kt
│     │     ├─ work/
│     │     │  ├─ DailyNudgeWorker.kt
│     │     │  └─ TaskReminderWorker.kt
│     │     └─ ui/
│     │        ├─ FounderRoot.kt          # navigation, bottom bar, visual providers
│     │        ├─ components/             # glass cards, charts, rings, dialogs
│     │        ├─ screens/                # all feature screens
│     │        └─ theme/
│     └─ test/java/com/founderos/app/core/CoreLogicTest.kt
├─ gradle/wrapper/
├─ build.gradle.kts
├─ settings.gradle.kts
├─ TESTING.md
├─ REPORT.md
└─ README.md
```

---

## Build and install

### Prerequisites

- Android Studio with Android SDK Platform 36 installed
- JDK 17
- Windows PowerShell (the commands below are for the included Windows wrapper)

### Build the debug APK

```powershell
cd "C:\Users\kadup\OneDrive\Documents\Default Project\FounderOS"
.\gradlew.bat assembleDebug
```

Output:

```
app\build\outputs\apk\debug\app-debug.apk
```

The debug build is large because it includes Compose, the full Material icon set, Coil and WorkManager; a minified release build would be much smaller.

### Install on a connected device

Enable USB debugging, connect the device, then:

```powershell
adb install -r "app\build\outputs\apk\debug\app-debug.apk"
```

Or open the project in Android Studio and press **Run**.

### Run the unit tests

```powershell
.\gradlew.bat testDebugUnitTest
```

The tests cover curriculum integrity, lesson types, disabled starter alarms, JSON compatibility for older task files, task-reminder round-tripping, alarm time calculation and helper contracts.

### Lint

```powershell
.\gradlew.bat lintDebug
```

Lint reports **0 errors, 23 warnings and 23 hints**. Remaining warnings are dependency-version notices, Compose style suggestions and OEM/SDK target notices, not build failures.

### Clean build

```powershell
.\gradlew.bat clean assembleDebug
```

---

## First launch

1. The app opens directly to the dashboard. No account is created.
2. Grant the notification permission when prompted. Without it, alarms cannot show a notification, and Android may block the full-screen alarm screen. Grant it for reliable alarm delivery.
3. On Android 12+, open **Alarms** or **Alerts** and allow exact alarms if you want precise delivery. The app works without it but reports that alarms may be late.
4. Review the starter timetable, habits, subjects and exams. They are editable templates, not a fabricated history.
5. Configure optional YouTube and AI keys in **Profile → Settings** only if you want those online features.
6. Export a backup from **Profile → Backup** before uninstalling or resetting.

### Storage location

All app data is stored inside the app's private files directory:

```
/data/data/com.founderos.app/files/founderos/*.json
```

Each collection has a `.bak` copy. Malformed files are quarantined as `*.corrupt-<timestamp>` and the backup is tried. Settings are stored separately in DataStore.

Uninstalling the app deletes this data. Use the in-app JSON backup before uninstalling.

---

## Optional online features

Everything except the features below works offline.

### YouTube live discovery

1. Create a Google Cloud project.
2. Enable **YouTube Data API v3**.
3. Create an API key.
4. Paste it into **Settings → YouTube discovery**.
5. Open a subject and use **Search live** or **Refresh**.

Requirements and limitations:

- The key belongs to the user; no key is bundled with the app.
- Quota, billing and API restrictions are controlled by the user's Google Cloud project.
- Results are fetched live and can change or disappear. Use **Verify** on a video to check availability.
- Playlists are returned as playlists; availability verification is video-only.
- Without a key or network, use **Open YouTube search**, which opens a real YouTube search URL in the browser.
- The app does not fabricate IDs, titles, channels, durations or availability.

### Optional AI mentor

1. Set a base URL, model name and API key in **Settings → AI Mentor**.
2. The default is an OpenAI-compatible `https://api.openai.com/v1` endpoint with `gpt-4o-mini`.
3. Any compatible provider can be used.
4. Leave the key blank to use the offline rule-based mentor.

When configured, sending a message sends your prompt and a compact local snapshot to the endpoint you chose. No data is sent unless you send a message. The app does not operate an AI proxy or server.

---

## Design and visual system

- Background `#080D1A`, secondary `#101A2E`, card `#16233A`
- Accent `#397BFA`, secondary accent `#38BDF8`
- Text `#F8FAFC`, secondary text `#94A3B8`
- Success `#22C55E`, warning `#F59E0B`, error `#EF4444`

The visual layer includes glass/floating cards, glowing borders, layered depth, animated gradients, parallax/tilt, neon progress rings, animated charts, badges, pills and transitions.

The "3D" elements are genuine projected Canvas geometry (orbital rings and depth) plus Compose tilt/parallax. The app does not use Filament, OpenGL or a game engine. This keeps the APK self-contained and battery-friendly. **Battery Saver** disables extra motion; **Reduce animations** does the same.

---

## Honest limitations

- **Runtime verification was performed on a Pixel 6 Pro API 36 emulator (host GPU), not a physical device.** Exercised flows: launch and all five tabs; dashboard; daily/weekly/monthly schedule and tasks; task creation and completion; habit check-in; workout and body-metric logging; kickboxing technique completion; exam topic completion; English vocabulary and practice logging; notes; offline mentor; analytics; alerts and permission status; exact one-time alarm firing, snooze and dismiss; boot restoration; startup client/project/income CRUD; finance CSV export; JSON backup export, valid import, invalid import rejection and reset; Battery Saver; no-key YouTube search; and WorkManager task-reminder scheduling.
- **Not yet verified:** actual delivery of a WorkManager task reminder at its due time, quiet-hours suppression, notification action buttons, custom-sound fallback, real YouTube/AI calls with user credentials, OEM battery restrictions, and a signed release build. Alarm delivery and boot restoration were tested on the emulator; OEM behavior still needs a physical-device pass.
- Emulator cold launch measured about 17 s after a reboot and about 7.5 s warm. Debug builds and emulators are not representative of release performance.
- The emulator date advanced to 9 Nov 2026 during testing, so the seeded 7 Nov tasks appeared overdue. That is expected date behavior, not fabricated data.
- Exact alarms depend on Android and OEM policy. Some manufacturers aggressively kill background work. Battery optimization settings may delay or suppress alarms/reminders.
- Task reminders use WorkManager and are **not exact alarms**. Use the Alarms screen for exact wake-up/study alarms.
- Quiet hours suppress routine nudges and task reminders, not explicit alarms.
- Live YouTube discovery requires a user API key. Quota/API errors are shown, not hidden.
- AI mentor is optional. The offline mentor is deterministic/rule-based, not a language model.
- The default resource language setting controls the initial Hindi/English/Both filter for live YouTube discovery. The interface text itself is English; Hindi/English resource links and Hindi vocabulary content are included.
- Backups include configured API keys if settings are present in the backup. Store backup files privately.
- JSON writes are asynchronous. Write failures are logged, but the UI may not surface every storage failure immediately.
- Import validates the backup format and version before replacing data, but the app does not provide transactional rollback across every JSON file.
- The app is a debug build. A release build should be signed and tested separately before distribution.
- No Android widget or Wear OS app is included.
- No cloud sync, account recovery or server-side backup exists by design.

---

## Privacy summary

- No login, account, analytics SDK, ad SDK, Firebase, Supabase or app-level Room/SQLite database. WorkManager's internal scheduling database exists only because the required background-work library uses it.
- Local data stays in private app storage unless the user exports it or explicitly sends an AI request.
- YouTube API keys and AI keys are stored in the app's private DataStore.
- The app only contacts the network for live YouTube discovery, opening external links, and optional AI messages.
- The app does not collect telemetry.

---

## Verification status

| Check | Status |
|---|---|
| `.\gradlew.bat assembleDebug` | Passed |
| Debug APK generated | Yes — `app\build\outputs\apk\debug\app-debug.apk` (72,600,764 bytes / 69.24 MiB) |
| `.\gradlew.bat testDebugUnitTest` | Passed — 8 tests, 0 failures, 0 errors |
| `.\gradlew.bat lintDebug` | Passed — 0 errors, 23 warnings, 23 hints |
| Android runtime tests | Passed on Pixel 6 Pro API 36 emulator for the flows listed in `TESTING.md` |
| Physical-device / OEM testing | Not performed |
| Instrumentation tests | Not included |
| Signed release build | Not produced |

See [TESTING.md](TESTING.md) for the manual test plan and exact expected behavior.
