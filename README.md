# Cube Tic-Tac-Toe

A 3D take on tic-tac-toe, played on a 3×3×3 cube instead of a flat grid.
Line up three pieces in a row to win. Rows, columns, depth lines and
diagonals through the cube all count, giving 49 possible winning lines.

Built with HTML and [Three.js](https://threejs.org/) (r128). The whole
game is a single file, with no build step.

## Features

- 3×3×3 board with 49 winning lines
- Play against a friend or a simple computer opponent
- Drag to rotate the cube, pinch or scroll to zoom
- "Spread layers" button to pull the layers apart and see hidden lines
- Animations: drop-in pieces, shockwaves, sparks, a winning beam and screen shake
- Mobile friendly: touch controls, large tap areas, portrait and landscape layouts, vibration feedback
- Respects `prefers-reduced-motion` for the UI animation

## How to play

1. X goes first. Tap or click a cell to place a piece.
2. Drag to turn the cube so you can reach every cell.
3. Get three of your pieces in a straight line to win.
4. Use **Play vs computer** to switch opponents, **Spread layers** to
   separate the layers, and **New game** to restart.

## Run locally

Open `index.html` in a browser. Three.js loads from the cdnjs CDN, so you
need an internet connection.

## Tech

- Three.js r128 (WebGL)
- Vanilla JavaScript, no framework
- Pointer Events for mouse and touch input

## Ideas for later

- Smarter AI
- 4×4×4 board
- Sound effects
- Online multiplayer

## License

MIT