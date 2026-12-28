# Asteroids With Python PyGame

A classic **Asteroids** clone built with Python and Pygame, developed step-by-step as a tutorial series.

- 🚀 Rotate, thrust, and fire missiles
- 💥 Destroy asteroids to score points
- ☠️ Avoid collisions — one hit and it's game over
- 🔊 Sound effects and background music
- 📜 10 incremental tutorial steps, plus a complete `final.py`

## Screenshot / Demo

Run `final.py` to play the completed game.

---

## 🎮 Controls

| Key | Action |
|-----|--------|
| ← / → | Rotate ship left / right |
| ↑ | Thrust forward |
| SPACE | Fire missile |
| Close window | Quit |

## 🛠️ Requirements

- Python 3.9+
- Pygame 2.x

Install dependencies:

```bash
pip install pygame
```

## ▶️ How to Run

Clone the repo and run from inside the `Asteroids-Pygame/` folder (asset paths are relative):

```bash
git clone https://github.com/halochaudhary/Asteroids-Pygame.git
cd Asteroids-Pygame
python final.py
```

Or play through the tutorial progression step by step:

```bash
python step_1.py   # scrolling background only
python step_2.py
# ...
python step_10.py  # ship + bullets + asteroids + collisions (no sound)
python final.py    # complete game with sounds, score, and game-over screen
```

## 📁 Project Structure

```
Asteroids-Pygame/
├── final.py              # Complete, playable game
├── step_1.py … step_10.py   # Incremental tutorial versions
├── images/
│   ├── bg.jpg            # Starfield background
│   ├── debris2_brown.png # Scrolling debris (parallax)
│   ├── ship.png          # Player ship
│   ├── ship_thrusted.png # Ship with thrust active
│   ├── asteroid.png      # Asteroid sprite
│   ├── shot2.png         # Missile / bullet
│   └── explosion_blue.png # Explosion sprite
├── sounds/
│   ├── game.ogg          # Background music (loops)
│   ├── missile.ogg       # Fire sound
│   ├── thrust.ogg        # Engine thrust sound
│   └── explosion.ogg     # Asteroid destruction sound
├── .gitignore
└── README.md
```

## 🧑‍🏫 Tutorial Steps

| Step | What's Added |
|------|-------------|
| 1 | Window, clock, scrolling background, event loop |
| 2–9 | Ship, rotation, thrust, bullets, asteroids, screen wrapping, collision detection |
| 10 | Ship + bullets + asteroids + collisions (exits on game over) |
| `final.py` | Sound effects, background music, score display, game-over screen |

## 🐛 Known Issues (Tutorial Code)

This is a learning/tutorial project. A few things to be aware of if you extend it:

- Bullets are never removed from memory, so rapid firing grows the bullet lists over time.
- All 5 asteroids actually start at (0, 0) due to a placeholder-list bug (only 5 of 10 initialized positions are used).
- After game over, there is no restart — you must relaunch the script.

## 📜 License

This project is a tutorial/follow-along code sample. No license file is included; check with the original author if you plan to redistribute commercially.

---

Made with Python + Pygame.
