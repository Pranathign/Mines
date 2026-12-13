# Mines

A modern, browser-based Minesweeper game built with HTML, CSS, JavaScript, and Canvas.

The game uses a 10 × 10 board with a randomly generated mine density of 25–40%. It includes a hand-drawn visual style, custom cursor and icons, first-click protection, cell flags, mine highlighting, and responsive layouts for desktop and mobile screens.

[![Play the Game](https://img.shields.io/badge/PLAY_THE_GAME-5865F2?style=for-the-badge&logo=gamepad&logoColor=white)](https://pranathign.github.io/Mines/Game/page.html)

## Screenshots

<p align="center">
  <img src="Screenshots/Screenshot%20From%202026-06-22%2017-24-41.png" alt="Mines game screen" width="360">
  <img src="Screenshots/Screenshot%20From%202026-06-22%2017-24-44.png" alt="Mines game in progress" width="360">
</p>

## Features

- 10 × 10 Minesweeper board
- Random mine placement on every game
- 25–40% mine density
- Safe first reveal
- Left-click to reveal a cell
- Right-click to place or remove a flag
- Automatic clearing of adjacent empty cells
- Numbered clues for nearby mines
- Win and game-over states
- Restart control
- Responsive portrait and landscape layouts
- Custom canvas rendering, sprites, fonts, and textures

## How to Play

1. Open the game in a browser.
2. Left-click a cell to reveal it.
3. Right-click a covered cell to place or remove a flag.
4. Use the revealed numbers to identify cells that contain mines.
5. Reveal every safe cell to win.
6. Revealing a mine ends the game.

## Run Locally

```bash
git clone https://github.com/Pranathign/Mines.git
cd Mines
python3 -m http.server 8000
```

Open `http://localhost:8000/Game/page.html` in your browser.

You can also open `Game/page.html` directly in a browser, although a local HTTP server is recommended for consistent asset loading.

## Project Structure

```text
Mines/
├── Game/
│   ├── page.html       # Game markup
│   ├── style.css       # Responsive layout and game UI styles
│   ├── script.js       # Board generation and game logic
│   └── *.svg           # Icons and sprites
├── Front/              # Front-end fonts and assets
├── Screenshots/        # README screenshots
├── cursor.svg          # Custom cursor
└── README.md
```

## Technologies

- HTML5
- CSS3
- JavaScript
- Canvas 2D API
- Custom SVG and raster assets

## Live Demo

[Play Mines](https://pranathign.github.io/Mines/Game/page.html)
