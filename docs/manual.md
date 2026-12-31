# Almighty Hyrox: User manual

Português: [manual.pt.md](manual.pt.md)

In short: the app times every run and station of the race, shows the load for the division, and needs only two buttons while racing. START pauses and LAP moves to the next run or station. It works on the watch alone.

**What it does.** Follows the full race sequence on the Garmin watch (8 times 1 km of running plus a strength station), with GPS on the runs only, and records the time of every segment. The activity, with heart rate, calories and route, is saved in Garmin Connect. The weights change with the category and, in the heat of competition, are easy to forget or mix up, so the screen shows them.

**Privacy.** It works offline on the watch. Nothing leaves the watch except the activity saved in Garmin Connect. No account, no telemetry, no ads. The application does not check for updates itself; updates come through the Garmin Connect IQ Store.

Screens are shown on a fenix 6X Pro. Every supported watch has the same screens and buttons. The last section shows all of them.

Contents: 1 Modes, 2 Buttons, 3 Menu wheel, 4 Hyrox and Hybrid, 5 HIIT, 6 GPS check, 7 Workout screen, 8 The ring, 9 Auto mode, 10 Sensors, 11 Finish and save, 12 Garmin Connect, 13 History, 14 Settings, 15 Supported watches, 16 Battery and memory, 17 Privacy, 18 Questions and problems, 19 Known limits, 20 Screenshots on every supported watch.

## 1. Modes

| Mode | What it is |
|---|---|
| Hyrox | 8 x (1 km run + station) with the official division loads |
| Hybrid | The same course with the Hybrid Day loads and categories |
| HIIT | 8 rounds: 40 s run, 20 s station, no station after the last run |

Videos: [choose the mode and the category](videos/01-choose-mode.mp4), [a manual race](videos/02-manual-race.mp4), [Auto mode](videos/03-auto-mode.mp4), [finish, feel and save](videos/04-finish-and-save.mp4).

## 2. Buttons

| Button | Menus | Workout |
|---|---|---|
| UP, DOWN | Turn the wheel | Change a value (effort, feeling) |
| START | Select | Pause or resume |
| BACK (LAP) | Go back | Next run or station. While paused: end menu |
| Hold UP | | End menu |

The buttons are the same on every watch. On watches with a different label, LAP is the BACK button.

## 3. Menu wheel

<img src="screenshots/en/01-wheel.png" width="240" alt="Wheel">

The chosen entry is large and white in the middle, with the ones above and below smaller and gray. UP and DOWN turn the wheel, which wraps around. Choices: Hyrox, Hybrid, HIIT, History, Settings.

## 4. Hyrox and Hybrid

Both modes use the same course: 8 times a 1 km run followed by a station, always in this order. Every race starts with a run and ends with the Wall Balls.

| # | Station | Distance or reps |
|---|---|---|
| 1 | SkiErg | 1000 m |
| 2 | Sled Push | 50 m |
| 3 | Sled Pull | 50 m |
| 4 | Burpee Broad Jumps | 80 m |
| 5 | Rowing | 1000 m |
| 6 | Farmers Carry | 200 m |
| 7 | Sandbag Lunges | 100 m |
| 8 | Wall Balls | 100 reps |

After the mode, pick the type. The loads come from the type and from the Gender setting. The last type is saved.

<img src="screenshots/en/02-division.png" width="240" alt="Hyrox types"> <img src="screenshots/en/02b-hybrid-category.png" width="240" alt="Hybrid types">

**Hyrox types**: Open, Pro, Doubles, Mixed. **Hybrid types**: Singles, Pro, Doubles, Doubles Pro, Mixed.

### Hyrox loads (kg)

| Division | Sled push | Sled pull | Farmers (each hand) | Lunges | Wall ball |
|---|---|---|---|---|---|
| Open Women | 102 | 78 | 16 | 10 | 4 |
| Open Men | 152 | 103 | 24 | 20 | 6 |
| Pro Women | 152 | 103 | 24 | 20 | 6 |
| Pro Men | 202 | 153 | 32 | 30 | 9 |

Sled weights include the sled. Doubles use the Open loads of each gender. Mixed doubles use the Open Men loads.

### Hybrid Day loads (kg)

| Category | Sled push | Sled pull | Farmers (each hand) | Lunges | Wall ball |
|---|---|---|---|---|---|
| Women | 100 | 75 | 16 | 10 | 4 |
| Women Pro | 150 | 100 | 24 | 20 | 6 |
| Men, Mixed | 150 | 100 | 24 | 20 | 6 |
| Men Pro | 200 | 150 | 32 | 30 | 9 |

Doubles and relay categories use the same loads as the matching singles category. There is no partner logic: the watch times the whole race as one athlete. The wall ball height is not shown on the watch.

## 5. HIIT

<img src="screenshots/en/13-hiit.png" width="240" alt="HIIT">

HIIT alternates a run and a station for 8 rounds: 40 s run, 20 s station, no station after the last run. The screen is the same as in the races ("Round 2/8", RUN or STATION). The watch beeps before each change. BACK skips the phase. GPS follows the phase: on in runs, off in stations. Nothing to set.

## 6. GPS check

<img src="screenshots/en/03-gps-warning.png" width="240" alt="GPS">

Before the start the screen shows **GPS OK** (green) or **Searching GPS** (yellow). Without a fix, the first START shows "START: no GPS". Pressing START again begins without GPS. Indoors this is normal.

## 7. Workout screen

<img src="screenshots/en/04-run.png" width="240" alt="Run"> <img src="screenshots/en/05-station.png" width="240" alt="Station">

The same layout in every mode and on every watch, top to bottom:

1. **Total time** `hh:mm:ss`.
2. **Stage**: "Run 3/8", "SkiErg 1/8", or "Round 2/8" in HIIT.
3. **Detail**: distance run so far (runs), or the load, distance or reps (stations).
4. **Segment time** `mm:ss`: the biggest number, the time of this run or station.
5. **Pace and heart rate**.
6. A dot under the last row shows the Auto state (see Auto mode). When a run or station may be wrong, the hint AUTO? or LAP? replaces the detail row. While paused, the screen dims and the word PAUSED is shown over it with the time spent paused.

**Colours**: warm (orange) is a run, cool (blue) is a station. This is the same on every screen, including the result. The colours are fixed.

When a run reaches its distance the watch vibrates once. Each LAP vibrates too.

<img src="screenshots/en/14-paused.png" width="240" alt="Paused"> <img src="screenshots/en/15-end-menu.png" width="240" alt="End menu">

START pauses: time and recording stop. While paused, BACK (or holding UP) opens the end menu.

## 8. The ring

A ring around the dial fills up as the race goes. A dim ring shows the whole race, and a band grows over it clockwise from 12 o'clock. One complete turn is the whole race, so the ring closes at the last station.

- Warm colour is a run, cool colour is a station. The band has no gaps: each run or station starts where the last one ended. The dim ring is the part of the race still to come.
- The size of each piece follows the time the run or the station really took. A slow station gets a bigger piece than a fast one.
- The part still to come is sized for the current pace, so a slow race stretches to fit the turn and a fast one does not leave a gap.
- In HIIT the ring is split into 16 equal parts: a run and a station for each of the 8 rounds. The current part fills as the phase runs.

The ring is calculated again on every screen update from the times so far. Pressing LAP by mistake and fixing it, or undoing an Auto change, always gives the right ring.

## 9. Auto mode

Auto mode is optional (Settings, **Auto: performance** or **Auto: battery**; the default is **Manual**). It is for Hyrox and Hybrid. HIIT stays timed.

> **Manual switching with LAP is always the most reliable.** Auto is less accurate indoors and is not guaranteed even outdoors. Manual mode gives the best result. In Auto mode, LAP should always be within reach.

**What it does.** The watch finds by itself when a run ends and a station starts, and when a station ends and a run starts. The time is counted from the moment the change really started, not from the moment the watch was sure. Each automatic switch vibrates.

**How it decides**

1. The watch reads the speed (GPS) and the steps (its motion sensor and cadence). It learns the athlete's running speed and step rate during the first run. Standing still counts as not running. The motion sensor is on only while Auto is on.
2. **Run to station.** A clear, steady drop in how much it looks like running means the athlete arrived at a station. It counts only after enough of the run was done: 70% of the run distance (60% for the first and the last run). The switch is moved back to the moment the drop started.
3. **The station spot.** The place where the drop happened is remembered. In later rounds, when the athlete is within 40 m of it, a smaller drop is enough. If a run is much longer than planned (130%), a smaller drop is enough too.
4. **Station to run.** A station that moves (Sled Push, Sled Pull, Burpee Broad Jumps, Farmers Carry, Sandbag Lunges) ends when about 90% of its distance is covered. Other stations end when running resumes for about 5 s more than 20 m from the spot.
5. **Stops.** If running resumes within 20 s, it was a stop (traffic light, tying a shoe), not a station. The time stays in the run and no lap is left in the recording.
6. **The last segment** never ends by itself. LAP finishes it.

**Dot and hints**

| Shown | Meaning |
|---|---|
| Green dot | GPS and cadence are both usable and the watch is deciding |
| Yellow dot and AUTO? | Only one of them is usable, so the watch waits longer. LAP is the safe choice in doubt |
| Yellow dot and LAP? | A run or station lasts much longer than expected. LAP is needed |
| Gray dot | No usable GPS and no cadence for 15 s. Only LAP changes the segment. Auto comes back when a signal returns |

<img src="screenshots/en/12-auto-manual.png" width="240" alt="Auto dot">

**LAP corrects.** LAP moves to the next segment at once. When LAP is pressed at the end of a run, the place is also saved as a station spot.

**Indoor arenas.** GPS is often weak inside. With a gray dot, LAP works as usual. Starting the race outside or near a window lets the watch get a fix and learn the running speed.

For stations that move, the result shows metres per minute instead of a pace.

### GPS in Auto mode

The Auto setting has three values. Manual is the default.

| Value | Race | GPS |
|---|---|---|
| Manual | LAP changes the segment | On in runs, off in stations |
| Auto: performance | Auto detection | Always on. Best distance and fastest detection. The recorded track can jump around inside a building |
| Auto: battery | Auto detection | Off in a station once the switch is confirmed (about 21 s). On again at about 70% of the expected station time, or when the watch sees running. Less battery and a clean gap in the track. Without a motion sensor it keeps GPS on |

With Auto: battery the first metres of the next run can be missing from the distance, while the watch gets a fix again. Indoors the fix may not come back at all. Auto detection works from steps and motion while GPS is off, so a switch can come a few seconds later (the time is still moved back to the real start).

This is new and was tested with the simulator and test data. A gap in the saved track in Garmin Connect has not been checked on a real watch yet.

## 10. Sensors

- **Heart rate**: the wrist sensor, or a chest strap paired to the watch (ANT+ or Bluetooth). A strap paired in the watch is used by the app automatically.
- **Foot pod or Stryd**: if paired in the watch, it is used automatically. It improves speed and cadence indoors, where GPS is weak.
- The app has no sensor settings of its own. The accessory is paired in the watch menu before the race.

## 11. Finish and save

1. Pausing with START and then pressing BACK opens the end menu: **Save** or **Discard**.

<img src="screenshots/en/06-recovery.png" width="200" alt="Recovery"> <img src="screenshots/en/07-effort.png" width="200" alt="Effort"> <img src="screenshots/en/08-feeling.png" width="200" alt="Feeling"> <img src="screenshots/en/09-summary.png" width="200" alt="Result">

2. **Recovery**: 60 s standing still. The watch reads the heart rate to get the rest heart rate. START or BACK skips it.
3. **Effort** 0 to 10. UP raises, DOWN lowers, START keeps, BACK skips.
4. **Feeling**: Very weak, Weak, Normal, Strong, Very strong.
5. **Result**: total time, average run pace, average heart rate, rest heart rate, effort, feeling, then each run (time and pace) and station (time). UP and DOWN scroll.

### If the watch closes the app during a race

The race is saved on the watch every 30 seconds and at every change of segment. If the watch or the app closes mid-race, the activity so far is saved to Garmin Connect as it is. On the next start the wheel shows **Unfinished workout**: **Resume** goes on with the same race (same segment, same times), **Discard** drops it.

- A resumed race continues in a new activity, so Garmin Connect shows two activities for that race.
- The time while the app was closed counts as race time, up to 6 hours, when the race was running. A paused race stays paused.
- The distance of a run in progress restarts at zero on resume. The km buzz and the Auto switch for that run count from there.
- Anything unreadable or older than 6 hours (for a running race) is ignored.

## 12. Garmin Connect

The activity is saved to Garmin Connect, with one lap for each run and station: sport running for Hyrox and Hybrid, training (HIIT) for HIIT. In Auto mode the lap of a switch to a station is written 21 s later, when the undo window has closed, so an undone switch leaves no extra lap. The times shown on the watch are exact. Effort, feeling and rest heart rate are added to the activity.

## 13. History

<img src="screenshots/en/16-history.png" width="240" alt="History">

History keeps the last 10 results of each mode on the watch. Picking a mode and then a result opens the same result screen. Old results are replaced by new ones. Garmin Connect keeps all activities.

## 14. Settings

<img src="screenshots/en/10-settings.png" width="240" alt="Settings">

START flips the choice in focus.

| Setting | Choices | What it does |
|---|---|---|
| Gender | Male, Female | Picks the loads for Hyrox and Hybrid |
| Auto | Manual, Auto: performance, Auto: battery | Race mode and GPS in stations (default Manual). See "GPS in Auto mode" in section 9 |

Settings are saved on the watch.

## 15. Supported watches

fenix 6X Pro, Forerunner 55, Forerunner 255, 255 Music, 255S, 255S Music and Forerunner 265.

The app is in English and Portuguese (Portugal). The Forerunner 55 has only English.

## 16. Battery and memory

The app is very light: one update per second, GPS only when needed, the motion sensor only with Auto on. It uses about 65 kB of memory while running, well under the 124 kB limit of the smallest supported watch (measured in the simulator, Forerunner 55, published version 0.9.4).

## 17. Privacy

No phone app, no account, no server. Nothing leaves the watch except the activity saved to Garmin Connect. Results kept in History stay on the watch.

## 18. Questions and problems

**The watch says Searching GPS.** Waiting outside gives a fix; pressing START twice starts without GPS.

**Auto switched at the wrong moment.** LAP corrects it. In places with weak GPS, manual mode is the better choice.

**The dot stays gray.** There is no usable GPS or cadence, so only LAP changes the segment. A foot pod helps indoors.

**The ring looks different from expected.** The ring shows the time each piece really took. Slow pieces are bigger. The part to come uses the current pace.

**A result is missing from History.** Only the last 10 results of each mode are kept. All activities are in Garmin Connect.

**Where do the loads come from?** From the official Hyrox divisions and from the Hybrid Day rulebook figures. The Women Pro wall ball (6 kg) and the Doubles loads are the ones to double check with the race organiser.

## 19. Known limits

- Doubles and relay are only categories with the right loads. There is no partner logic.
- Auto is a help and can be wrong, most of all indoors.
- Only the last 10 results of each mode stay on the watch.
- Crossers and DEKA FIT are not supported.
- The source code is not published.

## 20. Screenshots on every supported watch

The 255 Music and 255S Music use the same screens as the 255 and the 255S.

| Watch | Wheel | Run | Station | Auto | Settings | Result |
|---|---|---|---|---|---|---|
| Forerunner 255 and 255 Music | <img src="screenshots/en/models/fr255-01-wheel.png" width="110"> | <img src="screenshots/en/models/fr255-02-run.png" width="110"> | <img src="screenshots/en/models/fr255-03-station.png" width="110"> | <img src="screenshots/en/models/fr255-04-auto.png" width="110"> | <img src="screenshots/en/models/fr255-05-settings.png" width="110"> | <img src="screenshots/en/models/fr255-06-summary.png" width="110"> |
| Forerunner 255S and 255S Music | <img src="screenshots/en/models/fr255s-01-wheel.png" width="110"> | <img src="screenshots/en/models/fr255s-02-run.png" width="110"> | <img src="screenshots/en/models/fr255s-03-station.png" width="110"> | <img src="screenshots/en/models/fr255s-04-auto.png" width="110"> | <img src="screenshots/en/models/fr255s-05-settings.png" width="110"> | <img src="screenshots/en/models/fr255s-06-summary.png" width="110"> |
| Forerunner 265 | <img src="screenshots/en/models/fr265-01-wheel.png" width="110"> | <img src="screenshots/en/models/fr265-02-run.png" width="110"> | <img src="screenshots/en/models/fr265-03-station.png" width="110"> | <img src="screenshots/en/models/fr265-04-auto.png" width="110"> | <img src="screenshots/en/models/fr265-05-settings.png" width="110"> | <img src="screenshots/en/models/fr265-06-summary.png" width="110"> |
| Forerunner 55 (English only) | <img src="screenshots/en/models/fr55-01-wheel.png" width="110"> | <img src="screenshots/en/models/fr55-02-run.png" width="110"> | <img src="screenshots/en/models/fr55-03-station.png" width="110"> | <img src="screenshots/en/models/fr55-04-auto.png" width="110"> | <img src="screenshots/en/models/fr55-05-settings.png" width="110"> | <img src="screenshots/en/models/fr55-06-summary.png" width="110"> |

The Forerunner 55 has a screen with few colours, so the ring and the text are drawn in red, white and a few more basic colours, and the pause hides the screen with black lines instead of dimming it.

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](../LICENSE).
