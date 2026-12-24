# Othello - Classic Walnut Edition

A two-player Othello (Reversi) web game built as a single HTML, CSS, and JavaScript file.  
You can open `index.html` directly in a browser without any installation or build step.

> Built with the help of **Gemini** (Google's AI).

## Features

- **Local Two-Player Mode**: Black and white alternate moves on one screen, with legal move validation, disc flipping, and automatic pass handling when no moves are available.
- **Live Scoreboard & Winner Detection**: Tracks black and white disc counts in real time, and determines the winner (or a draw) via status text and an alert when all 64 squares are filled or neither player can move.
- **Multi-Language Support**: Switch between Korean, English, and Chinese (中文) on the fly, updating turns, passes, winner announcements, score labels, and the reset button.
- **Visuals & Animations**:
  - Walnut wood frame with a green 8×8 board (including star points)
  - Placement snap animation and spark effects
  - Flip rotation animation when discs are captured
- **Responsive Layout**: Adjusts the language selector and reset button placement across desktop and mobile screen sizes.
- **Game Reset**: Restores the board, scores, turn, and game-over state to their initial values.

## How to Run

1. Clone the repository or download the files.
   ```bash
   git clone [https://github.com/](https://github.com/)<username>/<repo-name>.git
   ```
2. Open `index.html` in a web browser.

## How to Play

- Starting with Black, two players take turns placing discs.
- You can only place a disc where it flanks one or more of your opponent's discs to flip them.
- If the current player has no legal moves, the turn automatically passes to the opponent.
- The game ends when all 64 squares are filled or neither player can move; the player with more discs wins (or it ends in a draw).

## License

MIT License
