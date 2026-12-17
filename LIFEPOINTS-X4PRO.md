# Cross-Life-Point (Crosspoint 2.1 + Lifepoint Counter) for the Xteink X4 Pro (touch)

> **Tested on a real X4 Pro.** Make a backup before flashing (see below).
> For the button-based Xteink X4, use the `lifepoints` branch and its releases instead
> ([LIFEPOINTS.md](./LIFEPOINTS.md)).

> **Made with AI.** LifePoints was built with [Claude](https://claude.ai), Anthropic's AI assistant,
> guided and reviewed by the project owner. It was **tested on a real Xteink X4 and a real
> Xteink X4 Pro**.

The X4 Pro has a touchscreen, a capacitive Home key, two small nav buttons and no front
buttons. This branch (`lifepoints-x4pro`) adds touch controls to LifePoints. Everything else in
CrossPoint stays unchanged, and on a device without touch the code behaves exactly like
the X4 version.

<p>
  <img src="docs/lifepoints/x4pro/view_game_bottom_player.png" width="400" alt="Game in progress with framed +/- touch fields at both ends">
  <img src="docs/lifepoints/x4pro/view_winner.png" width="400" alt="Game over: trophy for the winner, skull for the other player">
</p>

*Renders of the exact firmware drawing, as seen by the bottom player.*

---

## Controls

Each end of the screen has a framed band with two touch fields. From each player's own
seat, **−** is on the left and **+** is on the right.

| Action | How |
|---|---|
| −1 / +1 | Tap a − or + field |
| −5 / +5 | Hold a field for 0.6 seconds or longer, then lift |
| Cancel a press | Slide the finger out of the field before lifting |
| Show / hide the history | Hold the **Left** nav button for 1 second |
| Close the history | Tap any − or + field (no total changes) |
| Reset to 40/40 | Hold the **Right** nav button for 2 seconds (also clears the history) |
| Back to the home menu | Press the Home key |

**Touch is locked to the four fields.** Taps anywhere else (on the numbers, the divider)
do nothing, and the top-edge swipe that normally opens the control center is turned off
while LifePoints is open. The frontlight can still be switched with the power button.

Everything else works like the X4 version:

- Both players start at 40.
- A small "−6" / "+2" under the total counts along while a player taps (−1, −2, …). Taps less
  than 2 seconds apart add up; the number stays until that player's next round of taps.
  The history records the sum 2 seconds after the last tap.
- A player at 0 gets a skull with crossed bones and "YOU LOSE"; half a second later the other
  player gets a trophy with rays and "YOU WIN".
- **Based on CrossPoint 2.1.0 (new in 2.1.0):** all reading, library and touch fixes of
  the official CrossPoint 2.1.0 release, plus its new Plugins menu entry.
- **Top touch field 1 px lower (new in 2.1.0):** the gaps to the case edge now look the same
  at the top and the bottom on a real X4 Pro.
- **Auto-reset (new in 1.1):** 20 seconds after "YOU WIN" appears, both players are back at
  40/40 and the history is cleared, like a normal reset. Pressing + on the loser within these
  20 seconds cancels it and the game goes on. Leaving for the home menu and coming back starts
  the 20 seconds over.
- **No outer frame (new in 1.1):** the case covers the screen edge, so the screen has only the
  divider in the middle and two larger touch bands, one at each end.
- Full refresh only when opening LifePoints and on reset; fast refresh otherwise.
- **History per player:** each half shows that player's own changes, "Start 40" at the top,
  the newest in bold at the bottom; with more than 9 changes the newest 9 stay.
- **Stays awake:** the device sleeps only after 20 minutes without input while LifePoints is
  open (a longer sleep setting is kept).

Confirmed on a real X4 Pro: the **left** nav button shows the history, the **right** one
resets the game.

## Screens

| Situation | Full screen | Player's view |
|---|---|---|
| Game in progress (bottom player just lost 6) | <img src="docs/lifepoints/x4pro/screen_game.png" width="160"> | <img src="docs/lifepoints/x4pro/view_game_bottom_player.png" width="300"> |
| Top player reaches 0 | <img src="docs/lifepoints/x4pro/screen_skull.png" width="160"> | <img src="docs/lifepoints/x4pro/view_loser.png" width="300"> (loser) |
| 0.5 seconds later | <img src="docs/lifepoints/x4pro/screen_trophy.png" width="160"> | <img src="docs/lifepoints/x4pro/view_winner.png" width="300"> (winner) |
| 20 seconds after YOU WIN | back to 40/40 automatically (+ on the loser cancels it) | |
| History (hold Left 1 s) | | <img src="docs/lifepoints/x4pro/view_history.png" width="300"> (bottom player lost 4, then 5) |

The minus signs in the circles run along the short side of the screen, so they read as a
minus for players looking at the device from the side.

---

## Install

Download `custom-x4pro.bin` from the X4 Pro release under **[Releases](../../releases)**.
It is an app image for address **0x10000** (ESP32-S3, 16 MB flash). Do **not** flash the
X4 `custom.bin` on an X4 Pro or the other way round: the chips are different.

**Option 1, SD card (easiest):** copy `custom-x4pro.bin` to the SD card, then on the device
open **Settings → System → SD Card Firmware Update** and select the file.

**Option 2, USB with esptool:** make a backup first, then:

```bash
esptool --chip esp32s3 write-flash 0x10000 custom-x4pro.bin
```

Backup and restore work like on the X4, with `--chip esp32s3`:

```bash
esptool --chip esp32s3 read-flash 0 0x1000000 backup_x4pro_16MB.bin
# if the read stops with "serial noise or corruption", add --no-stub (slower, but reliable)
esptool --chip esp32s3 write-flash 0 backup_x4pro_16MB.bin
```

Do **not** upload the backup anywhere public: it can contain Wi-Fi passwords and login data.

## Build it yourself

```bash
pio run -e x4pro-gh_release
```

Output: `.pio/build/x4pro-gh_release/firmware.bin` (this is `custom-x4pro.bin`).

## What changed compared to the X4 version

| File | Change |
|---|---|
| `src/activities/lifepoints/LifePointsActivity.*` | touch fields with frames, release-inside-the-field rule, nav buttons for reset, rotated minus on touch devices |
| `src/activities/ActivityManager.cpp` | no control-center swipe while LifePoints is open |
| `docs/lifepoints/x4pro/` | screen renders for this guide |
