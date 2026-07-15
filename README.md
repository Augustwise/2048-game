# 2048 Game 🎮

A browser-based implementation of the classic **2048** puzzle game. Slide numbered
tiles across a 4×4 grid, merge matching pairs, and keep going until you reach the
**2048** tile — or run out of moves. The game tracks your score in real time and
saves your progress in the browser, so you can pick up right where you left off.

## Live Demo 🚀

Experience the game live: **[2048 Game — Live Demo](https://augustwise.github.io/2048-game/)**

## Technologies Used 💻

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![Parcel](https://img.shields.io/badge/Parcel-21374B?style=for-the-badge&logo=parcel&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)

### Core

- **JavaScript (ES6+)** — game logic built with classes and modules
- **HTML5** — semantic markup and game board structure
- **SCSS (Sass)** — styling and tile animations

### Tooling

- **Parcel** — zero-config bundler and dev server
- **ESLint** — JavaScript linting and code quality
- **Stylelint** — SCSS linting
- **LintHTML** — HTML linting
- **Prettier** — code formatting

### Architecture

- **`Game` class** — encapsulates all game state and logic
- **`localStorage`** — persists the board, score, and status between sessions

## Getting Started 🛠️

Follow these steps to run the project locally:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Augustwise/2048-game.git
   cd 2048-game
   ```

2. **Install dependencies:**

   ```bash
   npm install
   # or
   yarn install
   ```

3. **Run the project locally:**

   ```bash
   npm start
   # or
   yarn start
   ```

## How to Play 🕹️

- Press the **Start** button to begin.
- Use the **arrow keys** (`↑` `↓` `←` `→`) to slide all tiles in a direction.
- Tiles with the same number **merge into one** when they collide, doubling in value.
- After every valid move, a new tile (**2** or **4**) appears on the board.
- Reach the **2048** tile to **win** — but you can keep playing beyond that.
- The game is **lost** when the board is full and no moves are possible.

## Features ✨

- **Full game logic** — move, merge, win, and lose detection in all four directions.
- **Live score tracking** — your score increases with every merge.
- **Win & lose detection** — clear on-screen messages for each game state.
- **Persistent progress** — the board, score, and status are saved to `localStorage`
  and automatically restored on reload.
- **Weighted tile spawns** — new tiles appear as a **2** (90%) or a **4** (10%).
- **Restart anytime** — reset the board and start a fresh game with one click.
- **Keyboard controls** — smooth arrow-key gameplay.

---

> Made with ❤️ — good luck reaching **2048**!
