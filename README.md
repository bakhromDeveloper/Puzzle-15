# Puzzle-15

The classic 15-puzzle (sliding tiles) for Android, written in Java. Built during the Android course at GITA Academy.

## Screenshots

| Menu | Game | Win | Info |
| --- | --- | --- | --- |
| <img src="screenshots/home.png" width="200"> | <img src="screenshots/game.png" width="200"> | <img src="screenshots/win.png" width="200"> | <img src="screenshots/info.png" width="200"> |

## Features

- 4×4 board: tap a tile next to the empty cell to slide it
- Every shuffle is checked for solvability (inversion count), so the puzzle can always be solved
- Move counter and timer
- Win dialog with the result; both "Next" and "Home" start a freshly shuffled game
- Background music and click sound, with a mute toggle that is remembered
- The board, timer and move count are saved when you leave the app and restored on return
- Square board that fills the screen width in portrait
- Info screen; the statistics screen is a placeholder for now

## Tech stack

- Java
- `MediaPlayer` for music and sound effects
- `Timer` / `TimerTask` for the game clock
- `SharedPreferences` (`LocalStorage`) for the saved state
- AndroidX AppCompat, Material Components, ConstraintLayout

## Project structure

| File | Purpose |
| --- | --- |
| `views/GameActivity.java` | Game screen: board, moves, shuffle, win check, timer, sound |
| `views/MainActivity.java` | Main menu (Play, Info, Share) |
| `views/InfoActivity.java`, `views/StatisticsActivity.java` | About and statistics screens |
| `data/LocalStorage.java` | Saved board, timer, counter and sound setting |
| `data/Coordinate.java` | Position of a tile on the board |

## Build and run

Application id: `uz.bakhrom.puzzle15`.

Requirements: Android Studio, JDK 17, Android SDK 33. Min SDK is 24.

```bash
git clone https://github.com/bakhromDeveloper/Puzzle-15.git
cd Puzzle-15
./gradlew installDebug
```

## Author

Bakhrom Primqulov — [bakhromdeveloper.github.io](https://bakhromdeveloper.github.io)
