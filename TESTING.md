# FOUNDER OS — Testing Guide

## Current verification status

| Layer | Result |
|---|---|
| Kotlin compile (`compileDebugKotlin`) | **Passed** |
| Debug APK build (`assembleDebug`) | **Passed** |
| JVM unit tests (`testDebugUnitTest`) | **Passed** — 8 tests, 0 failures |
| Android lint (`lintDebug`) | **Passed** — 0 errors, 23 warnings, 23 hints |
| Android runtime testing | **Passed on Pixel 6 Pro API 36 emulator (host GPU)** for the flows below |
| Physical-device / OEM testing | **Not performed** |
| Instrumentation/UI tests | Not included |

The APK is at:

```
app\build\outputs\apk\debug\app-debug.apk
```

APK size: **72,600,764 bytes (69.24 MiB)**. This is a debug build; a minified release build would be smaller.

### Runtime verification performed

| Area | Result |
|---|---|
| First launch and navigation | Dashboard opened directly; Home, Schedule, Learn, Startup and Profile rendered; no login/account screen |
| Schedule and tasks | Daily, weekly, monthly and task views rendered; task creation and completion persisted; 5 AM timetable template rendered |
| Alarms | Exact one-time alarm fired; full-screen ringing UI appeared; Snooze re-fired after the snooze interval; Dismiss disabled the one-time alarm; exact-alarm permission status refreshed |
| Boot restoration | After an emulator reboot, `BOOT_COMPLETED` was delayed by the system (~3 min 19 s), then `BootReceiver` ran and scheduled the enabled daily alarm exactly. This delay is emulator broadcast scheduling, not an app failure |
| Habits | Habit check-in persisted to `habits.json`; the daily progress ring showed `0/8` rather than a raw list |
| Fitness and metrics | Workout session saved; body metric saved and displayed |
| Kickboxing | Technique completion persisted and the completion count updated |
| Exams | Seeded 17/20/25 Nov 2026 dates and countdowns rendered; syllabus topic completion persisted |
| English Academy | Vocabulary learned state persisted; speaking practice minutes saved |
| Notes | Note creation persisted and appeared in the library |
| Offline mentor | Rule-based response used real local tasks, exam, finance and workout data; new response showed a readable exam date instead of raw epoch millis |
| Analytics | Counts and weekly chart used only the real local records created during testing |
| Alerts | Exact-alarm, notification and quiet-hours status rendered accurately |
| Startup Hub | Client, project and income CRUD persisted; finance totals and target gap updated |
| Finance CSV | CSV exported through SAF with quoted fields and correct headers |
| Backup and import | Backup exported; valid import restored data; invalid `{}` file was rejected before any replacement confirmation and local data remained unchanged |
| Reset | Reset returned to Home, reseeded templates, cleared test records, left alarms disabled and cancelled old alarm history |
| Visual modes | Battery Saver saved and produced no continuous idle frame drops |
| YouTube without key | No-key state explained; **Open YouTube search** opened a real external YouTube search |
| Task reminders | WorkManager job was queued with latency matching the due time; actual delivery at the due time was not waited for |

### Not yet executed

The full manual matrix below is still the regression plan. These cases were not completed on a physical device or with real external credentials:

- Actual delivery of a WorkManager task reminder at its due time
- Quiet-hours suppression of routine nudges
- Notification action buttons (Snooze/Dismiss from the notification rather than the full-screen alarm UI)
- Custom alarm sound URI and broken-URI fallback
- Live YouTube results with a real API key, quota errors and deleted/private videos
- AI mentor with a real compatible endpoint and invalid key
- OEM battery-restriction behavior
- Android instrumented UI tests
- Signed release build

---

## 1. Build verification

From the project directory:

```powershell
.\gradlew.bat clean assembleDebug
.\gradlew.bat testDebugUnitTest
.\gradlew.bat lintDebug
```

Expected:

- `BUILD SUCCESSFUL`
- APK exists at `app\build\outputs\apk\debug\app-debug.apk`
- Unit tests report zero failures

### Unit-test coverage

`app/src/test/java/com/founderos/app/core/CoreLogicTest.kt` checks:

1. Exactly 28 seeded subjects exist with unique IDs and three roadmap levels.
2. Every subject has lessons with positive durations and an estimated hour count.
3. The curriculum contains Exercise, Assignment and Project lesson types.
4. Starter alarms are disabled by default.
5. Older task JSON without `reminderEnabled`/`seriesId` still decodes with safe defaults.
6. Task reminder flags and due dates round-trip through JSON.
7. A daily alarm chooses the next matching local time.
8. A one-time alarm whose time has passed moves to the next day.
9. Currency/time helper contracts.

### Install for manual testing

```powershell
adb install -r "app\build\outputs\apk\debug\app-debug.apk"
```

Or run from Android Studio with a connected API 29+ device/emulator.

---

## 2. Manual test cases

Use a test device that can be wiped. Export a backup before destructive tests.

### A. First launch and offline behavior

| # | Steps | Expected |
|---|---|---|
| A1 | Launch the app with no account and no network | Dashboard opens directly; no login/registration screen |
| A2 | Check the online badge | Shows offline when airplane mode is on |
| A3 | Turn airplane mode off | Badge updates to online without restarting the app |
| A4 | Kill and relaunch the app | Local data and settings persist |
| A5 | Open every bottom-nav destination | Home, Schedule, Learn, Startup and Profile all render |

### B. Permissions

| # | Steps | Expected |
|---|---|---|
| B1 | Launch on Android 13+ and deny notifications | App still works; Alerts shows notifications blocked |
| B2 | Grant notifications in system settings, return to Alerts | Status refreshes to allowed |
| B3 | On Android 12+, deny exact alarms | Alarms screen says exact alarms are not allowed |
| B4 | Enable exact alarms in system settings, return to Alarms | Status refreshes to exact allowed |
| B5 | Tap the exact-alarm settings action | Android opens the app-specific exact-alarm settings page |

### C. Tasks and schedule

| # | Steps | Expected |
|---|---|---|
| C1 | Add a task with title, category, priority, due date/time, duration | Task appears in daily view and dashboard priorities |
| C2 | Complete the task | Checkbox/progress updates; analytics completion count increases |
| C3 | Create a daily recurring task and complete it | A new unchecked occurrence is created with the next due date |
| C4 | Create a weekly recurring task and complete it | New occurrence is seven days later |
| C5 | Create an overdue task, then use `+1 day` | Due date moves forward from today, not from the old past date |
| C6 | Switch to Weekly view | Blocks grouped by weekday with totals |
| C7 | Switch to Monthly view and add a task on a selected date | New task defaults to that selected date |
| C8 | Edit a timetable block | Changes persist after app restart |
| C9 | Add a task with **Remind me** enabled | A WorkManager reminder is queued; a notification appears around the due time |
| C10 | Edit the reminder time or disable it | Old reminder is replaced/cancelled |
| C11 | Delete a task with a reminder | Reminder does not fire |
| C12 | Check the weekly summary | Minutes and block counts match enabled blocks |

Task reminders are inexact. A reminder may arrive late under Doze/OEM restrictions. Explicit alarms are the exact mechanism.

### D. Alarms

| # | Steps | Expected |
|---|---|---|
| D1 | Create a one-time alarm 2 minutes ahead, exact permission allowed | Alarm fires within a few seconds of the target |
| D2 | Create the same alarm with exact permission denied | Alarm is scheduled in an inexact window; UI says it may be late |
| D3 | Check an enabled alarm with a failed schedule | UI does not claim it is scheduled |
| D4 | Let the alarm ring | Full-screen alarm activity appears and sound/vibration play |
| D5 | Tap **Snooze** on the notification | Sound stops; alarm re-fires after the snooze interval |
| D6 | Tap **Dismiss** on the notification | Sound stops; one-time alarm is disabled; repeating alarm keeps its next occurrence |
| D7 | Snooze, then reboot before it fires | Boot receiver restores enabled alarms |
| D8 | Miss a one-time alarm (e.g. power off across its time), then boot | Alarm is marked missed and disabled |
| D9 | Miss a repeating alarm, then boot | Missed occurrence is recorded and the next occurrence is scheduled |
| D10 | Enable quiet hours over the alarm time | Routine nudges are suppressed; explicit alarm still rings |
| D11 | Create an alarm with a custom sound URI | Selected sound plays; invalid URI falls back safely |
| D12 | Create alarms with same time but different labels | Both are stored and scheduled with distinct IDs |

### E. Learning Academy

| # | Steps | Expected |
|---|---|---|
| E1 | Open Learn | All 28 subjects appear |
| E2 | Open a subject | Beginner/intermediate/advanced roadmap and lessons appear |
| E3 | Filter lessons by level | Only matching lessons remain |
| E4 | Complete a lesson | Progress and continue-learning text update |
| E5 | Add lesson notes | Notes persist after restart |
| E6 | Open Quiz and answer questions | Correct/incorrect feedback and explanation work |
| E7 | Add a subject note and save it to the Notes library | Note appears in Notes |
| E8 | Bookmark/unbookmark a saved resource | State persists |
| E9 | Log learning minutes | Analytics learning chart increases only for logged minutes |
| E10 | Check learning streak | Streak counts only consecutive days with explicitly logged minutes |
| E11 | Verify lesson types | Exercise, Assignment, Practice, Project and Reading appear where seeded |

### F. YouTube discovery

| # | Steps | Expected |
|---|---|---|
| F1 | Leave the API key blank and search | Status explains no key; no fabricated results |
| F2 | Use **Open YouTube search** with no key | Real YouTube search opens in the browser |
| F3 | Enable airplane mode and search with a key configured | Offline message; saved resources still open |
| F4 | Configure a valid key and search | Real titles, channels, thumbnails, durations and upload dates appear |
| F5 | Change language, level and type filters | Query/results reflect the filters |
| F6 | Search again with **Refresh** | Results refresh without inventing cached data |
| F7 | Save a live result | Resource is stored locally and appears under Saved resources |
| F8 | Use **Verify** on a video | Live availability reason appears |
| F9 | Use **Verify** on a playlist | UI explains verification is video-only |
| F10 | Use an invalid/exhausted key | Quota/API error is shown; no fake results |
| F11 | Open a deleted/private video | Verify reports unavailable; app does not claim it exists |
| F12 | Search with no matching results | Empty-result message appears |

### G. Coding Lab

| # | Steps | Expected |
|---|---|---|
| G1 | Filter challenges by language and difficulty | Matching challenges only |
| G2 | Open a challenge | Prompt, starter code and solution are visible |
| G3 | Mark complete and add notes | State persists |
| G4 | Log coding minutes | Only explicit logs appear in analytics |

### H. Startup Hub

| # | Steps | Expected |
|---|---|---|
| H1 | Edit company/profile details | Dashboard/profile reflect the change |
| H2 | Add a project with client, budget, deadline and status | Project appears in overview and projects tab |
| H3 | Add/edit/delete project tasks and expand a project card | All controls work; no inert buttons |
| H4 | Change project status to Delivered | Active count and pipeline value update |
| H5 | Add a client and move it through pipeline statuses | Pipeline counts update |
| H6 | Add a paid income entry and an expense | Monthly income/expense and target progress update |
| H7 | Export finance CSV | SAF picker opens; file contains real entries; failure shows an error |
| H8 | Check default target | ₹40,000 unless changed in Settings |
| H9 | Open Business education | Lessons render and can be completed |

### I. Fitness, kickboxing and exams

| # | Steps | Expected |
|---|---|---|
| I1 | Log a calisthenics workout with exercises | Workout and exercise data persist |
| I2 | Add body metrics | Metrics appear in history |
| I3 | Open kickboxing lessons and check checklist items | Completion/check state persists |
| I4 | Open an exam | Seeded date is 17/20/25 Nov 2026 as applicable |
| I5 | Edit an exam date and title | Changes persist and countdown updates |
| I6 | Check syllabus topics and add a mock score | Progress and score list update |
| I7 | Add a paper URL and open it | External browser opens the real URL |

### J. English and habits

| # | Steps | Expected |
|---|---|---|
| J1 | Mark a vocabulary word learned | Learned count updates |
| J2 | Log a speaking/writing session | Session appears with minutes |
| J3 | Create a habit with selected days and reminder time | Habit appears and reminder alarm is scheduled |
| J4 | Check in today | Streak/history updates |
| J5 | Uncheck/check on non-scheduled days | Streak logic only counts scheduled days |
| J6 | Delete a habit | Its reminder is cancelled |

### K. Mentor and analytics

| # | Steps | Expected |
|---|---|---|
| K1 | Send a mentor message with no AI key | Offline rule-based response appears |
| K2 | Send with an invalid AI key | Clear error; app remains usable |
| K3 | Send with a valid compatible endpoint | Response appears and conversation persists |
| K4 | Open Analytics with no data | Empty states explain that no data exists |
| K5 | Complete tasks/habits and log minutes | Charts and counts update from real records only |
| K6 | Check income chart | Only paid income entries are counted |

### L. Notes, backup, import and reset

| # | Steps | Expected |
|---|---|---|
| L1 | Add, edit, pin, search and delete notes | All operations work |
| L2 | Save a lesson note to the library | Note is visible in Notes |
| L3 | Export JSON backup | SAF create-document picker opens; valid JSON is written |
| L4 | Change data, then import the backup | Data is restored; success message appears |
| L5 | Import a random text file | Clear “not a FounderOS backup” error; existing data remains |
| L6 | Import a newer-version backup | Clear version error; existing data remains |
| L7 | Reset all local data | Confirmation appears; starter templates return; app leaves Settings |
| L8 | Reboot after reset | Old alarms do not fire; seed alarms remain disabled |
| L9 | Import a backup containing enabled alarms | Old alarms are cancelled and imported alarms are rescheduled |
| L10 | Import `{}` or a file with a valid-looking format but missing `profile`/`tasks` | Clear “incomplete backup” error; existing data remains |

Backup files may include configured API keys. Store them privately. Import validates the envelope before replacing any data.

### M. Visual modes and settings

| # | Steps | Expected |
|---|---|---|
| M1 | Switch Standard / Enhanced 3D / Battery Saver | Motion and 3D tilt change as described |
| M2 | Enable Reduce animations | Motion is reduced |
| M3 | Check the appearance section | Fixed dark palette is explained; only visual modes/reduced motion are offered |
| M4 | Change display name, company and monthly target | Dashboard and Startup reflect changes after Save |
| M5 | Change quiet hours | Routine nudge suppression window changes |
| M6 | Restart app | Settings persist |

### N. Storage resilience

| # | Steps | Expected |
|---|---|---|
| N1 | Back up app data with Android backup tools, corrupt one JSON file, relaunch | App recovers from `.bak` and logs recovery |
| N2 | Corrupt both primary and backup | App quarantines malformed primary, starts with defaults, does not crash |
| N3 | Make rapid consecutive edits | Newest in-memory value wins on disk |

These cases require root/adb access to the app's private files and are optional for normal QA.

---

## 3. Device test commands

```powershell
adb devices
adb install -r "app\build\outputs\apk\debug\app-debug.apk"
adb shell am start -n com.founderos.app/.MainActivity
adb logcat -s FounderOS
```

Useful checks:

```powershell
adb shell dumpsys alarm | Select-String "com.founderos.app"
adb shell dumpsys notification --noredact | Select-String "founder"
adb shell dumpsys jobscheduler | Select-String "founderos"
```

Alarm and WorkManager behavior varies by OEM. Test on at least one stock Android device and one heavily customized OEM device if possible.

---

## 4. What is intentionally not claimed

- No claim that a physical device or OEM-specific behavior has been verified; runtime tests used an API 36 emulator.
- No claim that a WorkManager task reminder was observed arriving at its exact due time; only the queued job was verified.
- No claim that live YouTube or AI calls succeeded; they require user credentials and network.
- No claim that notification action buttons or a custom sound URI were exercised.
- No claim that the app works around every OEM battery restriction.
- No claim that backups are transactional across all files.
- No claim that a signed release build exists.
