# lift-log

A workout logger for the gym, built as a web page first so you can use it for a few weeks before
deciding whether it's worth building as a native iPhone app.

- `web/lift-log.html`: the whole app in one page. Published on claude.ai, it saves everything with
  the page (readable only by you), so your phone and laptop show the same workouts. Opened from
  disk, it saves in that browser only. Add it to your phone's Home Screen to open it like an app.

## What it does

- **Workouts**: start an empty workout or start from a routine. Each set shows what you did last
  time; blank fields fill in from it when you check the set off. Tap a set number to make it a
  warm-up, drop set or failure set, or to delete it.
- **Rest timer**: starts when you check off a set (default 2:00, adjustable per exercise), with
  −15 / +15 / Skip. It beeps only while the page is open on screen.
- **Records**: estimated 1RM (Epley: weight × (1 + reps / 30)), heaviest weight and best set
  for weight exercises, most reps, longest time. Warm-ups are left out. A set that beats every
  earlier workout gets a PR badge.
- **History**: workouts by month with duration, volume and best sets, a workouts-per-week chart,
  and each exercise's records, trend chart and past sessions.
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
| `meta/settings` | Units, default rest, sound, keep-screen-on |
| `meta/active` | The workout in progress, saved as you type |

Each change is also kept in the browser and sent again if the connection drops, so a workout
logged with no signal syncs once you're back online.

## Known limits of the web version

- The rest timer can't alert you from the lock screen or while you're in another app.
- No Apple Watch, Apple Health, or lock-screen timer (Live Activity).
- Only you can use it: the data is readable only by the page's owner.
