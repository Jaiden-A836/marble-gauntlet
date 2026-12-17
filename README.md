# Marble Gauntlet

Marble Gauntlet is a maze chase with Tunnel Cruiser movement, Chasers as hazards and Power Pellets rules. It gets harder as you play, keeps your best score and has sound synthesized in code. Python, native desktop window (tkinter); covered by tests, no extra dependencies.

**Works on:** Linux only. **Edition:** Python, native desktop window (tkinter).

## How it plays

| Part | Choice | What it does |
| --- | --- | --- |
| Movement | Tunnel Cruiser | Cruise control with a tunnel linking both sides |
| Rules | Power Pellets | Big pellets let you eat the ghosts |
| Hazards | Chasers | Ghosts that head straight for you |
| Look | Pixel Art | Hard-edged blocks like an old console |
| Theme | Amber CRT | Accent colour #F06600 |

Eat the big corner pellets to frighten the ghosts, then eat them for points. The field is 20 by 13 cells. The game gets faster with every
level, your best score is saved, and a game ends when you lose or after at most 1185 ticks.
Games are deterministic: the same `--seed` always plays out the same way.
All sounds and the music are synthesized by the program; no audio files are shipped.

## Play

You need [Python](https://www.python.org/downloads/) 3.9 or newer with tkinter, which is included in the
standard installers for Windows and macOS. On Linux install it with `sudo apt install python3-tk`.
Nothing else is needed. In this folder:

```bash
python3 main.py
```

A window opens. Arrow keys or W A S D to steer. Your hero keeps moving until it hits a wall. Press `Space` to pause and `M` to mute.
Options: `--seed N` replays a game, `--no-sound` plays silently, `--smoke` runs a quick self check.

## Development

```bash
python3 -m unittest discover -s tests
python3 main.py --smoke
```

## License

MIT, see [LICENSE](LICENSE).
