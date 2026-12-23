# Tenzies 🎲

A small dice game built with React and Vite. Roll ten dice, click a die to hold its value, and keep rolling until all ten show the same number. Winning plays a sound and fills the screen with confetti.

**Live demo:** https://tenzies-game-liart-eight.vercel.app

## Features

- Ten dice with hold/unhold on click
- Win detection when every die is held and shows the same value
- Confetti (`react-confetti`) sized to the window, plus sound effects on rolls and on a win
- New game starts with the same button after a win

## Tech stack

React 18 · Vite · JavaScript · react-confetti · react-use · nanoid

## Run locally

```bash
npm install
npm run dev
```

Then open the URL that Vite prints (usually http://localhost:5173).
