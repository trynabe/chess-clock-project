# Arduino Chess Clock

A two-player chess clock built with an Arduino Uno R3, an LCD, and physical buttons to control each player's time. A future Python integration could log moves and photograph the board for later game analysis.

## Key Features

- Shows both players' remaining time in `MM:SS` format on a 16×2 LCD, with an indicator for the active player.
- Uses two dedicated buttons to select whose timer runs. The button on `A1` starts Player 1's timer, and the button on `A2` starts Player 2's timer.
- Lets each player set a starting time from 1 to 99 minutes, with a default of 5 minutes per player.
- Press `SELECT` to open the time settings. Pick a player with `LEFT` or `RIGHT`, adjust their time with `UP` or `DOWN`, and press `SELECT` again to return to the clock.
- Press `UP` on the clock screen to pause the timer, then press the button on `A1` or `A2` to resume timing that player.
- Shows a game-over message and identifies the losing player when time runs out. Press `SELECT` to reset the game.

## Hardware and Technologies

| Hardware or technology | Role |
| --- | --- |
| Arduino Uno R3 | Target microcontroller board for running the clock and reading button input |
| Arduino C/C++ | Language used in the `perfect-chess-clock.ino` sketch |
| `LiquidCrystal` library | Drives the 16×2 LCD using pins `8, 9, 4, 5, 6, 7` in that order in the sketch |
| LCD keypad buttons and two additional buttons | Reads menu buttons through `A0` and player buttons through `A1` and `A2` |
| Arduino `millis()` function | Measures elapsed time to calculate each player's remaining time |

## Project Structure

```text
chess-clock-project/
├── README.md                # Project overview, features, and references
└── perfect-chess-clock.ino   # Clock logic, settings menu, button input, and LCD output
```

## Related Documentation

- [Chess clock source code](perfect-chess-clock.ino) — Pin assignments, timing logic, and game controls.
- [Arduino Uno R3 documentation](https://docs.arduino.cc/hardware/uno-rev3/) — Board specifications and pinout.
- [LiquidCrystal documentation](https://docs.arduino.cc/libraries/liquidcrystal/) — Using the LCD.
- [Arduino millis() reference](https://docs.arduino.cc/language-reference/en/functions/time/millis/) — Reading the time elapsed since the board started.

## Project Status

The repository contains the Arduino chess clock sketch, including the display, time settings, player selection, pause, and reset controls.

Python move logging, board photography after each move, and data storage for game analysis are future extensions of the original concept. Python code, serial communication, wiring documentation, and hardware test results have yet to be added.

**Project owner** — [trynabe](https://github.com/trynabe)
