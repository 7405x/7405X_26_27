# 7405X Robot Guide: Everything in One Place

This is the full guide for the 7405X Achieve (Pinnacle) robot: how to drive it, how to run the code, how to pick and tune autons, how to fix common problems, and how to use Claude to change the code.

Short versions for quick lookup:
- [DRIVER.md](DRIVER.md): one-page driver cheat sheet
- [WIRING.md](WIRING.md): port map and wiring checks
- [README.md](README.md): project overview

---

## Contents
1. [The robot at a glance](#1-the-robot-at-a-glance)
2. [Driver controls](#2-driver-controls)
3. [Controller screen and buzzes](#3-controller-screen-and-buzzes)
4. [Turning the robot on (startup sequence)](#4-turning-the-robot-on-startup-sequence)
5. [Picking an auton](#5-picking-an-auton)
6. [What each auton does](#6-what-each-auton-does)
7. [Pre-match checklist](#7-pre-match-checklist)
8. [During a match](#8-during-a-match)
9. [Getting the code onto the robot](#9-getting-the-code-onto-the-robot)
10. [How the code is organized](#10-how-the-code-is-organized)
11. [Every setting you can change](#11-every-setting-you-can-change)
12. [First-time setup and checks](#12-first-time-setup-and-checks)
13. [Tuning, step by step](#13-tuning-step-by-step)
14. [Field coordinates and writing new autons](#14-field-coordinates-and-writing-new-autons)
15. [Troubleshooting](#15-troubleshooting)
16. [Using Claude to work on the code](#16-using-claude-to-work-on-the-code)
17. [Plan for tomorrow](#17-plan-for-tomorrow)

---

## 1. The robot at a glance

| Part | Details |
|---|---|
| Drivetrain | 6 motors, 3 per side (ports 1–6), blue 600 rpm cartridges (guessed), 3.25" wheels (guessed), 0.75 gear ratio (guessed) |
| Inertial sensor (IMU) | Port 10. Used for straight driving and turning in auton |
| Single bar lift | 1 motor, port 16. Holds its position when you let go |
| Claw | 1 motor, port 17. Squeezes with limited force so it grips without burning out |
| Toggler | No motor. A springy piece on the front that flips rollers when the robot pushes it into them |
| Total motor power | 8 × 11W = 88W (limit is 99W) |

"Front" = the side the robot drives toward when you push the left stick forward.

---

## 2. Driver controls

| Control | What it does | How |
|---|---|---|
| **Left stick** up / down | Drive forward / backward | Hold |
| **Right stick** left / right | Turn left / right | Hold |
| **R1** | Lift up | Hold |
| **R2** | Lift down | Hold |
| **L2** | Claw: open ↔ close | Tap |
| **L1** | Slow mode on / off (40% speed) | Tap |
| **X** | Hold mode on / off (wheels lock when sticks are released) | Tap |

### Driving
- This is **split arcade**: one stick drives, the other turns. You can push both at once to drive in a curve.
- The sticks are **gentle near the middle** and full power at the edge. Small pushes give fine control for lining up.
- Tiny stick movements (under 5%) are ignored so the robot doesn't creep when you aren't touching it.
- At full forward plus full turn, the code scales both sides down together, so the robot still turns as much as you asked instead of going straighter.
- When you let go of both sticks, the robot **coasts** to a stop (smooth), unless hold mode is on.

### Slow mode (L1)
- Cuts drive speed to 40%. Use it for lining up on a loader, goal or roller.
- Tap L1 again to go back to full speed. One short buzz each time.
- Only affects the wheels. Lift and claw speed don't change.

### Hold mode (X)
- When on, the wheels **lock** the moment you let go of the sticks. The robot is hard to push.
- Use it for defense, or for staying put while parked against the loader at the end.
- Two short buzzes each time you toggle it.

### Lift (R1 / R2)
- Hold R1 to raise, R2 to lower. Let go and the lift **stays where it is**, even carrying a pin or cup.
- Pressing both at once does nothing (it holds).
- There are no soft limits yet, so **don't slam it into the top or bottom stop**. The motor can push past where it should stop.

### Claw (L2)
- Tap L2 to close, tap again to open.
- When closed, the claw keeps squeezing at 40% motor force. This grips pieces of any size and doesn't break the motor.
- Squeezing for a long time heats the claw motor. If the controller's temperature reading climbs while the claw is shut, open it for a bit when you can.
- Opening goes back to the fully open position it had at startup.

---

## 3. Controller screen and buzzes

### Controller screen (during driver control, updates every half second)
```
Batt 87%  Mtr 41C
FAST COAST
Lift 90  Claw SHUT
```

| Reading | Meaning | What to do |
|---|---|---|
| **Batt** | Battery charge % | Swap in a full battery before every match. Under about 70%, swap it |
| **Mtr** | Hottest motor on the robot (any of the 8), in °C | Over **55°C** motors lose power. Let the robot cool between matches |
| **FAST / SLOW** | Slow mode off / on | |
| **COAST / HOLD** | Hold mode off / on | |
| **Lift** | Lift angle in motor degrees (0 = all the way down) | Use this to measure lift positions (section 13) |
| **Claw** | OPEN or SHUT | |

Before the match starts, the controller instead shows the **name of the selected auton**.

### Buzzes

| Buzz | Meaning |
|---|---|
| One short | Slow mode toggled |
| Two short | Hold mode toggled |
| Long-short-long-short | **15 seconds left in driver control. Drive back and touch your own alliance loader to park (21 points)** |
| Three long at startup | A cable is unplugged. Look at the brain screen |

The 15-second buzz is timed from when driver control starts (105 second driver period). In Solo Driving there's no parking bonus, so ignore it there.

---

## 4. Turning the robot on (startup sequence)

What happens, in order, when the program starts:

1. **Cable check.** The brain checks all 8 motors and the IMU. If anything is missing, it shows a red **CHECK CABLES!** with the names of the missing parts (`LF LM LB RF RM RB LIFT CLAW`), and the controller buzzes three long times. The message stays for 3 seconds.
2. **IMU calibration.** The brain shows "Calibrating IMU... don't touch the robot". **Do not touch or bump the robot for about 2 seconds.** If it moves, auton turns will be off for the whole match.
3. **Zeroing.** The lift's current position becomes "down" (0) and the claw's current position becomes "open" (0). So **the lift must be all the way down and the claw fully open when you start the program.**
4. **Auton selector.** The brain screen shows `Auton: None` and the IMU heading. Tap to change (section 5).

Motor name key:
| Name | Motor | Port |
|---|---|---|
| LF / LM / LB | Left front / middle / back | 6 / 5 / 4 |
| RF / RM / RB | Right front / middle / back | 3 / 2 / 1 |
| LIFT | Lift | 16 |
| CLAW | Claw | 17 |

---

## 5. Picking an auton

- **Tap the brain screen** to step through the list. Each tap moves to the next one; after the last it wraps back to None.
- The selected name shows big on the brain screen and on the controller.
- It always starts on **None**, so if nobody picks one, the robot sits still in auton (safe, but scores nothing).
- **Taps only work while the robot is disabled** (plugged into field control or a competition switch, before the match). Bumping the screen mid-match does nothing.
- If the robot isn't plugged into field control or a competition switch, the brain counts as enabled, so **taps do nothing**. To test autons at practice, use a competition switch, or the controller's timed run.

### The list (in tap order)

| # | Name | Use for |
|---|---|---|
| 1 | None | Default. Robot doesn't move |
| 2 | Red L: Zone Roller | Alliance match, red, left loader |
| 3 | Red R: Zone Roller | Alliance match, red, right loader |
| 4 | Blue L: Zone Roller | Alliance match, blue, left loader |
| 5 | Blue R: Zone Roller | Alliance match, blue, right loader |
| 6 | Red L: Neutral Roller | Alliance match, red, left loader |
| 7 | Red R: Neutral Roller | Alliance match, red, right loader |
| 8 | Blue L: Neutral Roller | Alliance match, blue, left loader |
| 9 | Blue R: Neutral Roller | Alliance match, blue, right loader |
| 10 | Solo Coding | 60 s Solo Coding match (practice for now) |
| 11 | Test: Drive 24in | Tuning |
| 12 | Test: Turn 90 | Tuning |
| 13 | Test: Square | Tuning |
| 14 | Test: Toggler Press | Tuning |

**"L" and "R" mean which loader, as seen standing in YOUR driver box**, facing the field. Not the field map's left and right.

---

## 6. What each auton does

All match autons start the same way: **back of the robot touching your alliance loader, facing straight out across the field** toward the other alliance's wall.

### Zone Roller (15 s alliance)
Drives out from the loader, up a lane between your goals and the zone line, then turns toward your own wall and pushes the toggler into **your zone's roller**.

- Why: flipping your zone roller is the half of the **autonomous ranking point** this robot can do alone. It also makes yellow halfpins on your alliance goals worth points.
- Path (red, right loader): start → out about 22" → turn left, drive up about 48" → turn left, drive back toward your wall → square up → press → back off 6".
- Risk: the lane between your goal and the slanted pin is tight. The robot may brush one of them. **Not tested on a real field yet.**

### Neutral Roller (15 s alliance)
Drives along the side wall to the **nearest neutral roller**, turns to face it, and presses the toggler in to flip it to your color.

- Why: shorter and simpler than Zone Roller (one drive, one turn). Pick it when your partner is scoring on that neutral goal.
- Does **not** count toward the autonomous ranking point (that needs your own zone roller). The other alliance can flip it back.
- Risk: the first drive will probably push the pin lying near the start. **Not tested on a real field yet.**

### Solo Coding (60 s)
Right now it just runs the red right Zone Roller path. Rollers score 0 in solo matches, so this is practice until the robot can carry pins.

### Test autons (never use in a match)
| Test | What it does | What "good" looks like |
|---|---|---|
| Drive 24in | Forward 24", pause, back 24" | Ends where it started, measured distance is 24" |
| Turn 90 | Turns right 90°, pause, turns back | Stops square both times, no wobbling |
| Square | Drives a 24" square using field positions | Ends on its starting spot. Brain prints where it thinks it ended |
| Toggler Press | Only the push into the roller and the back-off | Roller flips every time. Start with front bumper ~3" from a roller |

Square needs about 4 feet of open floor.

---

## 7. Pre-match checklist

**In the pits**
- [ ] Fresh, fully charged battery in (check Batt % on the controller)
- [ ] All cables clicked in. Pull each one gently
- [ ] Motors cool (Mtr under ~45°C on the controller). If hot, let it sit
- [ ] Nothing loose, rubbing or bent. Toggler springs back when pushed
- [ ] Controller charged and paired

**At the field**
- [ ] Put the **lift all the way down** and the **claw fully open**
- [ ] Place the robot: back against your alliance loader, facing straight out
- [ ] Turn the robot on and start the program
- [ ] **Hands off for 2 seconds** while the IMU calibrates
- [ ] No red CHECK CABLES on the brain, no triple buzz
- [ ] Plug into field control
- [ ] Tap the brain screen to the correct auton. Check red vs blue and L vs R **twice**
- [ ] Confirm the auton name on the controller screen
- [ ] Don't touch the robot again until the match starts

---

## 8. During a match

### Auton (15 s, or 60 s Solo Coding)
- Hands off. The robot drives itself.
- At auton start the lift holds its position and the claw holds open, so they don't flop around.
- The drive uses brake in auton so it stops exactly.

### Driver control (105 s in alliance matches)
- The drive switches to coast (smoother feel).
- Watch **Mtr** on the controller. If it gets near 55°C, go easier on pushing matches and let go of the claw when you're not carrying anything.
- **At the long-short-long-short buzz (15 s left), go park:** drive back and touch your own alliance loader. 21 points if you're touching it when the match ends.
- Turn on **hold mode (X)** once parked so you can't get pushed off.

---

## 9. Getting the code onto the robot

### What you need
- VS Code with the **VEX Robotics** extension installed (it includes the compiler and SDK)
- This repo cloned: the project folder is `Achieve/drive`
- A USB cable to the brain, or to the controller (wireless download through the controller works too)

### Steps
1. In VS Code, **open the `Achieve/drive` folder** (File → Open Folder). Open that folder, not the whole repo, so the VEX extension recognizes the project.
2. Plug the brain (or controller) into the computer with USB and turn the brain on.
3. Click the VEX icon in the left sidebar, or use the buttons in the bottom status bar:
   - **Build**: compiles the code. Errors show in the terminal/Problems panel.
   - **Download**: builds and sends the program to the brain.
   - **Run**: starts it.
4. On the brain, the program shows up in the program slot chosen in the extension (slot 1 by default).

### Getting the latest code
Before you change anything:
```
git pull
```
After you change and test something:
```
git add -A
git commit -m "what you changed"
git push
```
If two people changed code at the same time, `git pull` first and fix any conflicts before pushing. If you're unsure, ask Claude (section 16).

---

## 10. How the code is organized

```
Achieve/drive/
├── include/            settings and declarations (.h files)
│   ├── robot-config.h  PORTS, cartridges, wheel size, gear ratio, drive style
│   ├── drive.h         list of drive functions
│   ├── lift.h          lift positions and limits
│   ├── claw.h          claw grip strength
│   └── autons.h        selector functions
├── src/                the actual code (.cpp files)
│   ├── main.cpp        startup, auton period, driver period, controller screen
│   ├── robot-config.cpp creates the motors; motor reversed flags live here
│   ├── drive.cpp       driver control, PID drive/turn, odometry, health checks
│   ├── lift.cpp        lift driver control and liftTo()
│   ├── claw.cpp        claw toggle, clawOpen()/clawClose()
│   └── autons.cpp      TUNING block, field map, auton routines, selector
├── DRIVER.md  WIRING.md  README.md  GUIDE.md
└── makefile, vex/      build system (don't touch)
```

### How a match runs through the code
1. `main()` registers the auton and driver functions, then calls `pre_auton()`.
2. `pre_auton()` (main.cpp): cable check → IMU calibrate → zero lift and claw → start odometry → show auton selector.
3. When auton starts: `autonomous()` → `runSelectedAuton()` runs the routine you picked.
4. When driver control starts: `usercontrol()` loops every 20 ms calling `driverControlStep()`, `liftControlStep()`, `clawControlStep()`, plus the park buzzer.
5. A background task updates the controller screen every 500 ms.
6. Another background task (odometry) tracks where the robot is on the field every 10 ms.

### Auton building blocks
These are the functions auton routines are made of:

| Function | File | What it does |
|---|---|---|
| `driveDistance(inches, maxVolts, timeoutMs)` | drive.cpp | Drive straight. Negative = backward. Uses the IMU to stay straight |
| `turnToHeading(deg, maxVolts, timeoutMs)` | drive.cpp | Turn in place to face an absolute direction |
| `turnBy(deg)` | drive.cpp | Turn by an amount (positive = right/clockwise) |
| `driveToPoint(x, y)` | drive.cpp | Turn to face a field point, then drive to it |
| `setPose(x, y, heading)` | drive.cpp | Tell the robot where it is on the field |
| `liftTo(deg, wait)` | lift.cpp | Move lift to an angle. Gives up after 1.5 s if jammed |
| `clawClose(wait)` / `clawOpen(wait)` | claw.cpp | Grab / release. Waits 0.6 s if `wait` is true |
| `startAt` / `goTo` / `face` | autons.cpp | Same as setPose / driveToPoint / turnToHeading but **auto-mirrored** for blue and the other loader. Always use these in match routines |
| `pressToggler()` | autons.cpp | Push gently into a roller, then back off |

---

## 11. Every setting you can change

### `include/robot-config.h`: hardware
| Setting | Now | Meaning |
|---|---|---|
| `LEFT_*_PORT`, `RIGHT_*_PORT` | 6,5,4 / 3,2,1 | Drive motor ports |
| `IMU_PORT` | 10 | Inertial sensor port |
| `LIFT_PORT` / `CLAW_PORT` | 16 / 17 | Lift and claw ports |
| `LIFT_CARTRIDGE` / `CLAW_CARTRIDGE` | `ratio18_1` (green, guessed) | Check the cap color on each motor |
| `LIFT_REVERSED` | false | Flip if R1 moves the lift down |
| `CLAW_REVERSED` | false | Flip if tapping L2 to close opens it |
| `DRIVE_CARTRIDGE` | `ratio6_1` (blue, guessed) | blue = `ratio6_1`, green = `ratio18_1`, red = `ratio36_1` |
| `WHEEL_DIAMETER_IN` | 3.25 (guessed) | Printed on the wheel |
| `GEAR_RATIO` | 0.75 (guessed) | Motor gear teeth ÷ wheel gear teeth. 1.0 if direct drive |
| `TANK_DRIVE` | false | true = tank (each stick drives one side) |
| `JOYSTICK_DEADBAND` | 5 | Stick % ignored near center |

### `src/robot-config.cpp`: motor directions
Each drive motor has a `true`/`false` reversed flag. Right side is `true` now. Flip one if that wheel spins backward.

### `src/drive.cpp`: driver feel and PID
| Setting | Now | Meaning |
|---|---|---|
| `CURVE` | 0.5 | 0 = linear sticks, higher = gentler near center |
| `SLOW_MODE_SCALE` | 0.4 | Slow mode speed (0.4 = 40%) |
| `DRIVE_KP` / `KI` / `KD` | 0.6 / 0 / 0.04 | Drive-straight PID |
| `HEADING_KP` | 0.15 | How hard it steers back to straight while driving |
| `TURN_KP` / `KI` / `KD` | 0.12 / 0.004 / 0.008 | Turn PID |
| `DRIVE_SETTLE_IN` / `TURN_SETTLE_DEG` | 0.5" / 1° | How close counts as "arrived" |
| `SETTLE_TIME_MS` | 100 | How long it must stay arrived |

### `include/lift.h` and `src/lift.cpp`
| Setting | Now | Meaning |
|---|---|---|
| `LIFT_DOWN_DEG` / `CARRY` / `SCORE` | 0 / 90 / 200 (placeholders) | Lift positions for autons. Measure them |
| `LIFT_LIMITS_ON` | false | Turn on after measuring, stops the driver hitting the hard stops |
| `LIFT_MAX_DEG` | 220 | Top soft limit |
| `LIFT_DRIVER_SPEED` | 80% | R1/R2 speed |
| `LIFT_AUTON_SPEED` | 60% | `liftTo()` speed |

### `include/claw.h` and `src/claw.cpp`
| Setting | Now | Meaning |
|---|---|---|
| `CLAW_GRIP_TORQUE` | 40% | Raise if pieces slip, lower if the claw motor gets hot |
| `CLAW_SPEED` | 100% | Open/close speed |
| `CLAW_WAIT_MS` | 600 | How long autons wait for the claw |

### `src/main.cpp`
| Setting | Now | Meaning |
|---|---|---|
| `DRIVER_PERIOD_SEC` | 105 | Length of driver control |
| `PARK_WARNING_SEC` | 15 | Seconds left when the park buzz happens |

### `src/autons.cpp`: TUNING block (top of file)
| Setting | Now | Meaning |
|---|---|---|
| `TOGGLER_OFFSET_IN` | 0 | How far the toggler is right (+) or left (−) of the robot's center. **Measure first** |
| `AUTON_VOLTS` | 10 | Auton speed (12 = full). Lower while testing a new path |
| `PRESS_IN` / `PRESS_VOLTS` / `PRESS_MS` | 5" / 5V / 800ms | How far, how hard and how long the toggler pushes |
| `BACKOFF_IN` / `BACKOFF_VOLTS` | 6" / 8V | Back-off after pressing |
| `TURN_CLEARANCE` | 13.5" | Minimum distance from a wall before a big turn |
| `START_X` / `START_Y` | 13 / 12 | Starting spot (red, bottom loader) |
| `LANE_X` | 35 | Lane the Zone Roller path drives up |
| `ZONE_PRESS_Y` | 61 | Where on the zone roller the toggler hits |
| `ROLLER_STOP_X` | 12 | How close to the wall before pressing |
| `NEUTRAL_PRESS_X` | 60 | Where on the neutral roller the toggler hits |

---

## 12. First-time setup and checks

Do these once (or after any rebuild), in this order:

1. **Check the guessed hardware numbers** in `robot-config.h`: drive cartridge color, wheel size, gear ratio, lift and claw cartridge colors.
2. **Check wiring** against [WIRING.md](WIRING.md). Start the program and make sure there's no CHECK CABLES warning.
3. **Check drive motor directions.** Robot on blocks, wheels off the ground. Push left stick forward: all six wheels spin forward. Push right stick right: left wheels forward, right wheels backward. Flip any wrong motor in `robot-config.cpp`.
4. **Check lift direction.** R1 should raise it. If not, set `LIFT_REVERSED = true`.
5. **Check claw direction.** Start with the claw open. Tap L2: it should close. If it opens instead, set `CLAW_REVERSED = true`.
6. **Measure the lift positions** (section 13).
7. **Measure `TOGGLER_OFFSET_IN`** (section 13).
8. **Tune the PID** (section 13).
9. **Walk each auton path on the real field** before running it at full speed.

---

## 13. Tuning, step by step

### Check distance first (before PID)
1. Pick **Test: Drive 24in**, run it, and measure how far the robot actually went.
2. If it's consistently off by a percentage (for example always goes 30" instead of 24"), the wheel size or gear ratio is wrong. Fix `WHEEL_DIAMETER_IN` / `GEAR_RATIO` first. PID can't fix wrong measurements.

### Drive PID
1. Run **Test: Drive 24in**.
2. Stops short and slowly creeps? Raise `DRIVE_KP` a little (e.g. 0.6 → 0.8).
3. Overshoots and rocks back? Raise `DRIVE_KD` (e.g. 0.04 → 0.06).
4. Goal: gets there fast, tiny or no overshoot, stops cleanly.
5. Drifts sideways while driving? Raise `HEADING_KP` a bit. Wobbles side to side? Lower it.

### Turn PID
1. Run **Test: Turn 90**.
2. Same idea: raise `TURN_KP` until it slightly overshoots, then raise `TURN_KD` until the overshoot stops.
3. Stops just short of 90 every time? Raise `TURN_KI` slightly.
4. Use a straight line on the floor (tile seam) to check it's square.

### Odometry check
Run **Test: Square**. It should end where it started. The brain prints `Ended at x=… y=…`; both should be close to 0. If it's way off, retune drive and turn first.

### Toggler press
1. Measure `TOGGLER_OFFSET_IN`: stand behind the robot, measure from the center of the robot's front to the toggler. Right = positive, left = negative.
2. Put the robot with its front bumper about 3" from a roller.
3. Run **Test: Toggler Press**.
4. Roller doesn't flip? Raise `PRESS_VOLTS` or `PRESS_IN`. Robot shoves too hard or stalls? Lower them.

### Lift positions
1. Start the program with the lift all the way down.
2. In driver control, raise it with R1 to each position you care about: carrying height, scoring height, the very top.
3. Read **Lift** on the controller screen at each one.
4. Put those numbers into `LIFT_CARRY_DEG`, `LIFT_SCORE_DEG` and `LIFT_MAX_DEG` in `lift.h` (set MAX a bit below the top hard stop).
5. Set `LIFT_LIMITS_ON = true` so drivers can't slam it.

### Claw grip
- Pieces slip out? Raise `CLAW_GRIP_TORQUE` (40 → 55).
- Claw motor gets hot while holding? Lower it.

### Auton paths
1. Lower `AUTON_VOLTS` to about 6 for the first runs.
2. Run the path, watch where it goes wrong, and fix the numbers in the TUNING block.
3. Only tune the **red right (bottom)** version. The other three are mirrored automatically.
4. Raise `AUTON_VOLTS` back up once the path is reliable.

---

## 14. Field coordinates and writing new autons

### Coordinates
- Inches, from Figure 1.2 of the game manual.
- **x = 0 at the red wall, 144 at the blue wall.**
- **y = 0 at the bottom of the figure, 144 at the top.**
- **Heading 0 = facing up (+y), 90 = facing the blue wall**, clockwise positive.
- Red right loader = bottom of the figure (y ≈ 12). Red left loader = top (y ≈ 132).

The field map (goals, rollers, loaders) is at the top of `src/autons.cpp`. **Those numbers were read off a picture, not measured.** Measure the real field and correct them.

### Turning clearance
The robot is 18" × 18". When it spins in place, its corners swing out 12.7" from the center. Any spot where it makes a big turn must be at least 13.5" (`TURN_CLEARANCE`) from walls and field objects.

### Adding a new auton
1. In `src/autons.cpp`, write a routine for **red, bottom (right) loader** using `startAt`, `goTo`, `face`, `driveDistance`, `liftTo`, `clawClose`, `clawOpen`:
   ```cpp
   static void myRoutine() {
     startAt(START_X, START_Y, 90);   // back on the loader, facing blue wall
     liftTo(LIFT_CARRY_DEG, false);   // start raising while driving
     goTo(35, 13.5);
     clawClose();
     goTo(35, 40);
     face(0);
     liftTo(LIFT_SCORE_DEG);
     clawOpen();
     driveDistance(-6);
   }
   ```
2. Make side versions with `setSide(blue, leftLoader)`:
   ```cpp
   static void redLeftMine()  { setSide(false, true);  myRoutine(); }
   static void redRightMine() { setSide(false, false); myRoutine(); }
   static void blueLeftMine() { setSide(true, true);   myRoutine(); }
   static void blueRightMine(){ setSide(true, false);  myRoutine(); }
   ```
3. Add lines to the `autons[]` list near the bottom: `{"Red L: Mine", redLeftMine},` etc.
4. Build, download, select it, test it slowly.

Rules for routines:
- Always start with `startAt(...)` so the robot knows where it is.
- Use `goTo` / `face` / `startAt`, **not** `driveToPoint` / `turnToHeading` / `setPose` directly, or mirroring won't apply.
- `driveDistance` and `liftTo` are fine to use directly (distances and lift angles don't need mirroring).

---

## 15. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Red **CHECK CABLES!** at startup | A motor or IMU cable is loose | The screen names the part. Reseat that cable until it clicks |
| One wheel spins backward | Reversed flag wrong | Flip it in `robot-config.cpp` |
| Robot drives backward when stick goes forward | Front/back swapped | Swap left/right ports and flip flags, or ask Claude |
| Robot creeps with sticks released | Stick drift | Raise `JOYSTICK_DEADBAND` (5 → 8) |
| Robot feels sluggish / weak late in match | Motors over 55°C, or low battery | Check Mtr and Batt on the controller. Cool down, swap battery |
| Can't change auton by tapping | Not plugged into field control / competition switch, or match running | Plug into a competition switch or field control first |
| Auton runs the wrong side | Wrong selection | Check red/blue and L/R. L/R is from **your driver box** |
| Auton turns are all off by the same amount | Robot moved during IMU calibration | Restart the program and don't touch it for 2 s |
| Auton turns drift more over time | IMU loose or vibrating | Mount it flat and solid, near the center |
| Auton drives wrong distances | Wheel size / gear ratio wrong | Fix them in `robot-config.h`, then retune |
| Robot hits walls when turning | Turning too close to a wall | Move that waypoint so it's at least 13.5" from the wall |
| Lift falls during auton | Lift wasn't held | It's held at auton start now. If it still drops, it's too heavy for the cartridge; use a red cartridge or rubber bands |
| Lift positions are wrong | Lift wasn't down at startup | Always start with lift down, then restart the program |
| Claw won't open fully | Claw wasn't open at startup | Always start with claw open, then restart the program |
| Claw drops pieces | Grip too weak | Raise `CLAW_GRIP_TORQUE` |
| Claw motor overheats | Holding too long / grip too strong | Open it when not carrying, or lower `CLAW_GRIP_TORQUE` |
| Controller screen lags | Normal, it updates every 0.5 s | Nothing to fix |
| Build fails | Typo, missing `;`, wrong folder | Read the first error in the terminal. Make sure you opened `Achieve/drive`. Ask Claude with the error |
| Download fails | Cable / brain off / wrong port | Turn the brain on, try another USB cable, restart VS Code |

---

## 16. Using Claude to work on the code

Claude Code can read and edit this whole project. Open it in VS Code (Claude extension) or run `claude` in a terminal from the repo folder.

### Good habits
- **Say what you saw, not just what you want.** "R1 makes the lift go down" is better than "fix the lift".
- **Give numbers.** "Test: Drive 24in went 27 inches" lets Claude fix the right setting.
- **Paste errors in full.** Copy the whole build error from the terminal.
- **One change at a time**, then test on the robot. Easier to undo if it breaks.
- **Ask it to explain** anything you don't understand. It's faster than guessing.
- **Check before pushing.** Ask "what did you change?" and build before you commit.

### Example prompts you can copy

Setup and hardware
- "The drive motors are green cartridges and the wheels are 4 inch, direct drive. Update the config."
- "The right middle wheel spins backward when I push forward. Fix it."
- "We moved the claw to port 12. Update the code and WIRING.md."
- "R1 makes the lift go down instead of up."

Tuning
- "Test: Drive 24in went 27 inches every time. What should I change?"
- "Test: Turn 90 overshoots by about 10 degrees and wobbles. Adjust the turn PID."
- "I measured the lift: carry is 140, score is 310, the top hard stop is 340. Put those in and turn on the soft limits."
- "The toggler is 3 inches to the right of center. Update TOGGLER_OFFSET_IN."
- "The roller didn't flip during Test: Toggler Press. Push harder."

Driving feel
- "Make slow mode 30% instead of 40%."
- "Drivers want tank drive."
- "Make the lift faster for drivers."
- "Add a button to move the lift straight to scoring height."

Autons
- "In Zone Roller the robot hits the red goal on the way up the lane. Move the lane over 2 inches."
- "Write a new auton that grabs the pin near (24, 20) with the claw and drops it on our goal at (24, 48)."
- "Explain what Red L: Neutral Roller does step by step."

Git
- "Commit and push what we changed with a good message."
- "git pull says there's a conflict. Help me fix it."
- "Undo the last change you made."

Understanding
- "Explain how the PID in driveDistance works like I'm new to this."
- "What happens in the code when the match starts?"
- "Why does the claw use torque instead of a position when closing?"

### What Claude can't do
- It can't see or touch the robot. You have to run tests and tell it what happened.
- It can't download code to the brain for you. You build and download from VS Code.
- The field map came from a picture. Claude can't measure the field; you measure, it updates the numbers.

---

## 17. Plan for tomorrow

A suggested order so the robot is match-ready by the end of the day:

1. **`git pull`** to get the latest code. Build and download it.
2. **Hardware check** (15 min): confirm cartridge colors, wheel size, gear ratio. Update `robot-config.h`.
3. **Direction check** (10 min): drive wheels, lift, claw (section 12). Fix flags.
4. **Lift positions** (10 min): measure and fill in `lift.h`, turn on soft limits.
5. **Drive tuning** (30 min): Test: Drive 24in → fix distance → Drive PID → Turn PID → Test: Square.
6. **Toggler** (15 min): measure offset, tune with Test: Toggler Press.
7. **Field measurements** (20 min): measure where the loaders, goals and rollers really are. Fix the field map numbers.
8. **Auton paths** (rest of the time): run Zone Roller and Neutral Roller slowly (`AUTON_VOLTS` ~6), fix them, then speed up.
9. **Driver practice**: practice the park at the 15 s buzz, slow mode lining up, and claw grabs.
10. **`git commit` and `git push`** everything that works, with a clear message.

Write down every number you measure (wheel size, lift angles, toggler offset, field spots) so nothing gets lost.
