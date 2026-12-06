---
title: Eightfold user guide
---

# Eightfold user guide

Eightfold is a personal training app for a Hyrox race. It builds a plan that
counts down to race day and fits around your week, then helps you follow it:
today's session, fast logging, progress, benchmarks, a race simulator and live
heart rate from a chest strap. Everything stays on the phone.

The screenshots show [demo mode](#demo-mode), so the data in them is made up.

- [Setting up your race](#setting-up-your-race)
- [Today](#today)
- [Plan](#plan)
- [Logging a workout](#logging-a-workout)
- [Workouts outside the plan](#workouts-outside-the-plan)
- [Log](#log)
- [Import from a watch](#import-from-a-watch)
- [Progress](#progress)
- [Benchmarks](#benchmarks)
- [EMOM / AMRAP timer](#emom--amrap-timer)
- [Race simulator](#race-simulator)
- [Goal splits](#goal-splits)
- [Heart rate](#heart-rate)
- [Morning check](#morning-check)
- [Backup](#backup)
- [Demo mode](#demo-mode)

## Setting up your race

<img src="images/race_setup.png" width="240" alt="Race setup: race name, division, race date, plan start and a one-week evening schedule">

On first launch you enter the race: its name, division and date, and when
training starts. The plan runs from the start date to race day in Monday to
Sunday weeks.

**Evenings** describe your usual week. Tap a day to switch it between:

- **Free:** gym and run sessions go here.
- **Home:** only home sessions, such as evenings with the kids.
- **Sport:** another sport, such as floorball. It gets its own session, and
  planned training stays off it.

If your weeks differ, such as a two-week custody rhythm, use **+** to make the
schedule repeat every two weeks, or up to eight. Each week then has its own
row, and **Same as previous week** copies the week above it: four weeks of one
pattern and four of another is an eight-week schedule. **Week 1 starts** sets
which Monday the schedule counts from.

Saving builds the whole plan: base, build, race-specific and taper phases,
with a lighter deload week every fourth week. You can edit all of this later
from the race card at the top of the Plan tab.

## Today

<img src="images/today.png" width="240" alt="Today: race countdown and a rest day">

The top card counts down to the race and shows where you are: the week,
the phase and whether it is a deload week.

Below it is today's session as a checklist of its exercises. Tick them off as
you go, then:

- **Log workout** to record what you did (see below),
- **Complete** or **Skip** without logging,
- **Move** to another day. If that evening doesn't suit the session, for
  example a gym session on a home evening, the app asks first.

On a rest day it says so and shows the next session.

## Plan

<img src="images/plan.png" width="240" alt="Plan: weeks with their sessions"> <img src="images/week.png" width="240" alt="A week: deload switch and its evenings">

The Plan tab lists every week with its sessions, and opens on the current week.
Tap a session to see it in full.

Each week's calendar button opens that week:

- **Deload week:** turn it on or off, to move a lighter week (say, after
  being ill). The taper and past weeks can't be changed.
- **Evenings:** change a single evening for that week only, such as a swapped
  kids' day.

Before anything changes, you see which sessions would move, be added or be
replaced, and nothing happens until you confirm. Sessions you've done, logged
or moved by hand always stay as they are.

When a newer version of the app brings an improved plan, the Plan tab offers to
**update** your planned sessions from today on, again showing the changes
first.

## Logging a workout

<img src="images/log_workout.png" width="240" alt="Logging a tempo run, with live heart rate"> <img src="images/session_done.png" width="240" alt="A logged session with effort, heart rate and logged values">

**Log workout** opens a form already filled in from the plan, so logging a
session as planned takes three taps: effort, then Save.

- **Effort** from 1 (easy) to 5 (max).
- Each exercise shows the fields that matter for it: reps and kilos for lifts,
  metres and time for runs. **More fields and notes** shows the rest.
- **Add set** adds a row for a ramp, such as 2 reps at 60 kg, 2 at 70 and 1
  at 80. Untick an exercise you skipped.
- **In each hand** marks a weight held in each hand, such as two 10 kg
  dumbbells, so the log reads "@ 2 × 10 kg". It's on already where the workout
  says so, such as a timer workout with two dumbbells, and otherwise under
  **More fields and notes**. In a workout outside the plan, the exercise's
  planned line changes with it.
- With a heart rate strap connected, the live heart rate shows at the top and
  **Record heart rate** saves it with the log.
- On a run, or any outdoor session, **Record run** uses the phone's GPS for
  live pace and distance, with your heart rate too if the strap is on. It keeps
  going with the screen off and the phone in a pocket, under a "Recording your
  run" notification. **Stop recording** fills in the run's time and distance;
  the session then shows your average pace. Only distance and pace are kept,
  never the route. Leaving the form while recording asks first.

The session then shows what you logged, your effort and, if recorded, your
average and max heart rate and time in each zone. **Edit log** changes it;
**Delete log** removes it and plans the session again.

## Workouts outside the plan

<img src="images/extra_workout.png" width="240" alt="Logging a floorball session outside the plan">

For training that isn't in the plan, such as floorball or an extra run, tap
**Log a workout outside the plan** on Today, or **Log a workout** on the Log tab.
Pick what it was, the date and how long, then log it like any session,
including heart rate.

These workouts show in the Log tab and count towards your weekly running, but
not towards how much of the plan you've done.

## Log

<img src="images/log.png" width="240" alt="Log: past sessions, newest first">

The Log tab lists everything you've done or skipped, newest first, with the
effort and how much was logged. Tap one to see it or edit its log.

## Import from a watch

Workouts recorded on a watch, such as a Polar Pacer Pro, can be brought in
afterwards through Android's **Health Connect**. First turn on Health Connect
in the watch's app (in Polar Flow: settings, then Health Connect), and let the
watch sync.

On the Log tab, tap the watch button. The first time, **Allow** lets Eightfold
read workouts, heart rate, speed and distance from Health Connect. It reads
only when you import and never writes there. The list shows the last 30 days.
Other apps write to Health Connect too, such as walks Google Fit notices, so
chips above the list choose which apps' workouts show: at first only Polar
Flow. Tap a workout to see what it brings: time, distance, pace, heart rate and
laps. Then:

- **Fill in** a session of that day: the log form opens with the watch's time,
  distance and heart rate filled in. Pick the effort and save. In a session of
  several parts, such as intervals, only heart rate is filled in, and the
  watch's totals show at the top.
- **Log as a workout outside the plan**, for training that isn't in the plan.
- **Save as a simulation**, when you pressed lap at every run and station: 16
  laps make the full race, 8 either half, to compare with your other
  simulations and goal splits.

A workout that was imported is marked and isn't offered again.

## Progress

<img src="images/progress.png" width="240" alt="Progress: this week, phases and shortcuts"> <img src="images/progress_charts.png" width="240" alt="Progress charts: running and sessions per week">

At the top: this week, how many sessions are done, and how far you've run. The
strip below shows the phases, with this week marked.

The charts show **running per week** (logged distance) and **sessions per week**
(done against planned; your other sport isn't counted). Tap a bar for its
numbers.

From here you also reach benchmarks, heart rate settings and the race
simulator.

## Benchmarks

<img src="images/benchmarks.png" width="240" alt="Benchmarks: exercises with latest and best"> <img src="images/benchmark_trend.png" width="240" alt="SkiErg trend over three results">

Record tests such as a SkiErg 1000 m time or a 5-rep deadlift: the eight
stations, 1 and 5 km runs and the main lifts, or anything else you name. Each
exercise shows its latest and best result, and a trend once it has two.

## EMOM / AMRAP timer

The timer button on Today opens your saved timers, with how each went last
time, and **New timer**. Choose the type and the minutes (or rounds and rest),
then the moves: each with reps, seconds or metres, and what it's done with, from bodyweight, dumbbells, the
sandbag and the wall ball to the gym's kettlebells, rower, barbells and
machines. Give it a name and save it to start it again later.

Start typing a move's name to pick it from the suggestions, or tap the arrow
in the field for the whole list: the plan's exercises, and moves from your
saved timers and earlier timer workouts. A move from the plan fills in its
usual amount and unit, such as 1000 m for a run, and is logged under the
plan's own name, so it lines up with your planned sessions. A move that isn't
on the list can be typed as it is.

- **EMOM** (every minute on the minute): the moves take turns, one a minute,
  so two moves alternate odd and even minutes. The screen shows the minute's
  move in large type, what's left of the minute, and the next minute's move.
- **AMRAP** (as many rounds as possible): the moves make up a round. Tap
  **Round done** at the end of each; the screen shows the time left, the round
  you're on and the last round's time, and the end lists every round's time.
- **Rounds** (rounds for time): a set number of rounds of the moves, with rest
  between them. Tap **Round done** at the end of each; the rest then counts
  down with the next round's moves shown, and beeps 3, 2, 1 before it starts.
  The screen shows the round you're on, the total time and this round's time,
  and the end lists every round's time, rest left out.

**Alternate with…** on a move adds another that takes turns with it by round,
such as push-ups in rounds 1, 3 and 5 and burpees in rounds 2 and 4. In an EMOM
a round is one pass through the moves; in an AMRAP or rounds it's a round of
them. Each
alternate is logged as its own exercise, with the sets it came up.

After **Start** there are 10 seconds to get ready. Beeps count down 3, 2, 1
before each minute, round (after a rest) or the end, with a longer beep and a vibration on the
change; music keeps playing alongside. The screen stays on, and the live heart
rate shows with a strap. **Stop** ends early, after asking.

To keep the beeps from interrupting other audio on the phone, such as a story
or a call, turn on **Mute sounds** from the ⋮ menu on Today. The timer then
only vibrates at each change. It stays muted until you turn it off, even after
closing the app; while it's on, the speaker button at the top of the timer
shows it, and one tap turns the sounds back on.

At the end, an AMRAP asks for the reps of a round you didn't finish. **Save to
log** logs it as a workout outside the plan: each move with its sets, reps and
load, the heart rate, and the result, such as *6 rounds + 3*, with each round's
time. Pick the effort and save. A saved timer then shows *Last time: 6 rounds +
3*.

### Starting from the plan

The plan's EMOMs, home circuits and compromised runs have a **Start timer**
button on their card. It opens the timer set up as planned: the moves with
their reps or distance and the plan's load, such as *Walking lunges, 2 ×
10 kg*. Change the minutes, rounds, rest or reps for today's run; the plan
stays as it is. A warm-up or a lift before or after the rounds isn't in the
timer.

**Save to log** then opens that session's log form, filled in from the run:
each move with the sets it came up, the heart rate, and the result as the
note. A move that never came up is left unticked, and the rest of the session
is as planned. A move added on the day isn't one of the session's exercises,
so it isn't logged. Running a logged session's timer again replaces what was
logged of its timed moves. Leaving the form without saving keeps nothing, and the session
stays planned.

## Race simulator

<img src="images/simulator_setup.png" width="240" alt="Simulator setup: presets and segments"> <img src="images/simulator_run.png" width="240" alt="A simulation running, with heart rate and target">

Time a full race, either half, or any segments you pick (**Clear** unticks them
all). The run screen has one big button: **Start**, then **Next** as each run
or station ends, then **Finish**. **Undo** takes back a mistaken tap.

The screen stays on while it runs, and the times stay right if you switch apps,
lock the phone or the app is closed. With a strap, heart rate is recorded too,
and with [goal splits](#goal-splits) each segment shows its target and your
share.

<img src="images/simulation.png" width="240" alt="A saved simulation with heart rate"> <img src="images/compare.png" width="240" alt="Two simulations compared segment by segment">

Save a finished simulation with notes. Saved ones list newest first, and any
two can be compared segment by segment: which got faster or slower, and by
how much.

## Goal splits

<img src="images/goal_splits.png" width="240" alt="Goal splits: a goal spread over segments with station shares">

Set a goal time and **Spread goal** shares it across the 16 segments; adjust
any target after. For each station, write down your share of the work as
agreed with your partner, such as *500 m each*. **Share with partner** sends
the plan as text.

## Heart rate

<img src="images/heart_rate.png" width="240" alt="Heart rate settings with Karvonen zones">

Set your **max heart rate**, and your **resting** heart rate if you use
Karvonen zones. Zones are either a share of max, or Karvonen: resting plus a
share of the reserve (max minus resting), as in Polar's heart rate reserve
zones. Each zone's range shows in bpm.

**Find a strap** connects a chest strap such as the Polar H10 over Bluetooth.
Put the strap on (it wakes when the electrodes are moist), pick it from the
list and save. The app asks for Android's *Nearby devices* permission the first
time, and never for location.

The live heart rate then shows when logging and in the simulator. If the strap
isn't on, it says **No strap** with a **Connect** button to try again once
you've put it on. It says **No skin contact** when the strap comes off, and
**Strap disconnected** if the connection drops, and then reconnects by itself
for a couple of minutes.

## Morning check

<img src="images/morning_check.png" width="240" alt="Morning checks: today's HRV and resting heart rate against the normal range, with trends">

With a strap, Today has a **Morning check** card. Soon after waking up, put
the strap on, lie still and tap **Check now**: after 30 seconds to settle, the
app measures for 2 minutes. It shows your **HRV** (heart rate variability, as
RMSSD in milliseconds) and your **resting heart rate**.

After five checks, the app knows your normal range from the last 30 days, and
says how today compares: *normal for you*, *higher than usual*, or *lower than
usual: consider an easier day*. A low HRV often follows hard training, poor
sleep or a coming cold. Tap the card for the trend over the weeks.

Lie still for the whole check. If too many beats are missed, for example when
the strap is dry, the app asks you to try again. A second check on the same
day replaces the first.

## Backup

The Plan tab's backup button exports everything to one file through the
Android share sheet, for example to Drive or email. **Restore from backup**
replaces all data with a backup file after asking first. On a fresh install,
the setup screen has **Restore** too.

## Demo mode

To show the app without your own data, turn on **Demo mode** from the ⋮ menu on
Today. The app then shows a plan well under way, with logs, heart rate,
benchmarks, simulations and morning checks, and a demo strap for live heart
rate. In demo mode the heart rate settings can also be set to no strap, or to
a real one such as your H10.

Demo data lives separately: your own data isn't touched, and turning demo mode
off (from the menu or the banner) brings it back as it was. What you log or
record in demo mode stays with the demo, until **Reset demo data** starts it
afresh from today. Backups are off in demo mode.
