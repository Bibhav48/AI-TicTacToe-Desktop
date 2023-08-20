# Unbeatable AI Tic-Tac-Toe

A classic Tic-Tac-Toe game featuring an unbeatable Artificial Intelligence opponent powered by the Minimax algorithm. 

## 🚀 Overview
The core mathematical AI logic was originally developed as part of my coursework for **Harvard CS50's Introduction to Artificial Intelligence**. However, I decided to significantly extend the project beyond the curriculum by modifying the game engine, adding a UI wrapper, and compiling it into a standalone macOS desktop executable (`.app`) so it can be played directly without entering the terminal!

## 🛠 Features
- **Minimax Algorithm implementation:** The AI perfectly evaluates the terminal state of the board and propagates the values backward.
- **Alpha-Beta Pruning / Optimization:** Enhances the core minimax logic to ensure the game responds quickly.
- **Graphical Interface:** Built with `pygame` to provide a clean, modern interactive interface featuring smooth animations and text rendering.
- **Standalone Application Build:** Uses `pyinstaller` to bundle the application (`dist/modified.app`) for ease of access, along with customized Python run scripts. 

## ⚙️ How to Play (Code)
1. Install dependencies: `pip install pygame`.
2. To run the graphical version from the source, execute `python runner.py`.
3. Select whether you want to play as `X` or `O`.
