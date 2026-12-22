# TFT Random Trait (Set 16)

A tiny command-line toy for Teamfight Tactics: it picks a random origin or class from Set 16, for days when you cannot decide what to play. Made for fun.

The program clears the screen, flashes random trait names for about a second, then prints the result. Press Enter to roll again or `Q` to quit. The trait names and the prompts are in Vietnamese, as they appear in the Vietnamese client (Noxus, Demacia, Hư không, Pháp sư, Xạ thủ, ...).

## Running it

On Windows, download `TFT-Random.exe` from the [latest release](https://github.com/NguyenDinhNhatNguyen/TFT-Random-SET16/releases/latest) and run it. No Python needed.

From source, with Python 3:

```bash
python main.py
```

## Changing the trait list

Edit the `traits` list at the top of `main.py`, then rebuild the exe if you want one:

```bash
pip install pyinstaller
pyinstaller TFT-Random.spec
```

The new exe is written to `dist/`.

Author: Nguyen Dinh Nhat Nguyen
