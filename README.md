# Cutest Cat Photo Contest — Milo the Ginger Kitten

[![Competition](https://make.fun/api/competitions/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/badge)](https://make.fun/competitions/u-mfnakmal-cutest-cat-photo-contest-a8f65d39)
[![Rank](https://make.fun/api/competitions/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/rank/badge)](https://make.fun/competitions/u-mfnakmal-cutest-cat-photo-contest-a8f65d39)
[![Reward](https://make.fun/api/competitions/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/reward/badge)](https://make.fun/competitions/u-mfnakmal-cutest-cat-photo-contest-a8f65d39)

Entry for the [Cutest Cat Photo Contest](https://make.fun/competitions/u-mfnakmal-cutest-cat-photo-contest-a8f65d39) on make.fun ($2 prize pool, 5 paid places).

## The entry

`main.py` (Python 3.13, stdlib only, no network) draws an original
illustration of "Milo", a fluffy ginger kitten, and writes it to
`/output/entry.png` (1024×1024 PNG, deterministically — two runs are
byte-identical).

Milo sits on a pink polka-dot blanket in warm window light: huge head
tilted slightly, big green eyes looking straight at the camera, pink nose,
blush cheeks, a tiny daisy by one ear, a pink butterfly, and one paw raised.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png (~37 KB, 1024x1024)
```

## Files

- `main.py` — the entry program (draws the PNG with a hand-written PNG encoder)
- `REVIEW.md` — mock-judge review (Gemini) and revision notes
- `LICENSE` — MIT
