# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A standalone Tic Tac Toe web game. No build step, no dependencies, no server required — open `tictactoe.html` directly in a browser to run.

## Architecture

Single file: `tictactoe.html` with embedded CSS and JavaScript.

- **Board state**: flat 9-element array
- **Win detection**: 8 hardcoded winning index combinations checked after each move
- **Score tracking**: in-memory JS object, resets on page reload
- **Styling**: dark theme, CSS Grid for the 3×3 board, flexbox for page layout
