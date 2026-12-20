# Sprint Derby 32-bit

Mesin arked vintage "racing betting" dalam gaya pixel art 32-bit: enam pelari berjersi bernombor berlumba di stadium, sementara papan odds gaya mesin lama menunjukkan odds, keputusan terakhir, syiling dan kemenangan.

A single-file, dependency-free HTML5 canvas game (450x800, 9:16 portrait). No build step, no external assets: graphics are drawn in code and all sound is synthesised with the Web Audio API.

> **FOR AMUSEMENT ONLY.** Coins are play money. There is no real gambling, no payments and no network access.

## Run

Open `index.html` in any modern browser, or serve the folder:

```sh
npx serve .
# or
python -m http.server 8000
```

## How to play

- The board is an **exacta** grid: row = 1st place, column = 2nd place (30 cells, no diagonal).
- Click a cell to pick your **BET**. Click the **STAKE** box (or use the arrow keys) to cycle 1 / 2 / 5 / 10 coins.
- `Space` / `Enter` starts the race (it also starts by itself after a few seconds).
- You win **odds x stake** only if your pair matches the **exact** 1st-2nd finish. 3rd place does not count.
- Odds are derived from each runner's hidden strength, but the race itself has plenty of randomness.
- `M` or the "SOUND" box toggles sound. Browsers need one tap before audio can start.

## Hacking

Everything lives in `index.html`:

| Area | Where to look |
| --- | --- |
| Pixel font | `F` glyph table and `T()` |
| Runner sprite | `runner()`, `leg()`, `arm()`, `RUN` (colours and numbers) |
| Stadium and track | `scene()` |
| Odds and race model | `newField()`, `setupRunners()`, `step()` |
| Odds board | `panel()` |
| Chiptune music and effects | the "sound" section (`sched()`, `sfx`) |

## License

MIT, see [LICENSE](LICENSE).
