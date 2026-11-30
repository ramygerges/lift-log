# LIFT

A workout logger for the gym, built as a web page first so you can use it for a few weeks before
deciding whether it's worth building as a native iPhone app.

- `web/lift-log.html`: the whole app in one page. Published on claude.ai, it saves everything with
  the page (readable only by you), so your phone and laptop show the same workouts. Opened from
  disk, it saves in that browser only. Add it to your phone's Home Screen to open it like an app.
- `web/icons/`: the app icon (five plates on the dark background). `lift-icon.svg` is the
  source; `lift-icon-1024.png` is the size the App Store needs for a native app, and
  `apple-touch-icon.png` (180 px) is also built into the page for the Home Screen.

## What it does

- **Workouts**: start an empty workout or start from a routine. Each set shows what you did last
  time; blank fields fill in from it when you check the set off. Tap a set number to make it a
  warm-up, drop set or failure set, or to delete it. Swiping a set right to left also deletes it:
  a red Delete shows as it slides and turns solid past 60% of the row, and only letting go there
  deletes it (with Undo); a shorter swipe slides it back.
- **Rest timer**: starts when you check off a set (default 2:00, adjustable per exercise), with
  −15 / +15 / Skip. It beeps only while the page is open on screen. Settings → Test sound plays
  the beeps and says whether the browser let them play.
- **Set timer and metronome**: timed exercises (plank, dead hang, cardio) have a play button on
  each set. The metronome beeps on every beat (60 a minute by default, set in Settings), higher
  every 10 seconds, and keeps the same beat past the set's goal (the time typed in the set, else
  last time's), which the timer bar shows but doesn't sound. Done checks the set off and starts
  the rest timer, keeping the set's time as it was; the time on the clock is logged only for a
  set with no time and no earlier time to go by.
- **Records**: estimated 1RM (Epley: weight × (1 + reps / 30)), heaviest weight and best set
  for weight exercises, most reps, longest time. Warm-ups are left out. A set that beats every
  earlier workout gets a PR badge.
- **History**: workouts by month (name and date; tap one for its sets, volume and records), a
  workouts-per-week chart, and each exercise's records, trend chart and past sessions.
- **Routines**: make your own, copy one of the three examples, or save a finished workout as a
  routine.
- **Export**: CSV (one row per set) and JSON (everything, for moving to another app later).

## How the data is stored

The page's database holds these documents. Weights are always kilograms; the page converts to
pounds for display. Times are seconds.

| Path | What it holds |
|---|---|
| `workouts/<id>` | A finished workout: name, start, end, routine, note, exercises with their sets |
| `routines/<id>` | A routine: name and exercises, each with its list of set types |
| `exercises/<id>` | An exercise you added (the built-in library lives in the page) |
| `meta/settings` | Units, default rest, sound, play in Silent mode, keep-screen-on, metronome on/off and beats per minute |
| `meta/active` | The workout in progress, saved as you type |

Each change is also kept in the browser and sent again if the connection drops, so a workout
logged with no signal syncs once you're back online.

## Known limits of the web version

- The rest timer, set timer and metronome can't sound from the lock screen or while you're in
  another app. After you come back, sound returns with your next tap on the page.
- On iPhone, Silent mode (the switch or the Action button) mutes the page's sounds, and web
  pages can't vibrate. Settings → Play in Silent mode (shown in Safari only) gets past it by
  playing like a music player, which can pause music from other apps during a workout. Safari
  ignores its own setting for this inside an embedded page such as claude.ai's, so there the
  page plays a silent looping track instead. Neither path has been tested on a real iPhone yet.
- No Apple Watch, Apple Health, or lock-screen timer (Live Activity).
- Only you can use it: the data is readable only by the page's owner.
