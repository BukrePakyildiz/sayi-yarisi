# sayi-yarisi
A real-time number-hunting race for 2 or 3 players, built with Flask and hosted on PythonAnywhere.

# Sayı Yarışı

A real-time number-hunting race for 2 or 3 players, built with Flask and hosted on PythonAnywhere.

## How it works
- Create a room and share the 6-character code or link. Friends join with just a name.
- **2 players:** Each round, one player picks a number and the other hunts for it in a shuffled grid. While the hunt is on, the picker fills squares on a 10×10 sheet, one click per square. Roles swap every round.
- **3 players (ring mode):** A picks for B, B for C, C for A. Everyone hunts at the same time. Finding your number unlocks your sheet, and you keep filling until your own number is found.
- A wrong click locks the grid for 2 seconds. A round ends when the number is found or after 20 seconds.
- The first player to fill all 100 squares wins.
- Levels: Easy (1–36), Medium (1–64), Hard (1–100).

## Tech
- Flask Blueprint + SQLite (no extra packages)
- Polling instead of WebSockets (works on the PythonAnywhere free tier)
- Vanilla JavaScript, sound effects generated with the Web Audio API

## Run locally
```bash
pip install flask
python flask_app.py
```
Then open http://127.0.0.1:5000

## Deploy
See [KURULUM.md](KURULUM.md) for PythonAnywhere setup (in Turkish).

---
Inspired by an existing online game; made for private play with friends.
