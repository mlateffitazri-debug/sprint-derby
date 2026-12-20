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

Every round is interactive, nothing starts by itself:

1. **Pick a bet.** The board is an *exacta* grid: row = 1st place, column = 2nd place (30 cells, no diagonal). Tap a cell, or press two number keys (`3` then `5` = runner 3 wins, runner 5 second).
2. **Insert coin.** Tap **INSERT COIN** (or press `C`) once per coin, up to 10. **CLEAR** (`X`) refunds them.
3. **START** (or `Space` / `Enter`). The race is random; odds only tilt it a little.

You win **odds x coins** only if your pair matches the **exact** 1st-2nd finish. 3rd place does not count. The board shows **odds x coins**, so every cell reads 0 until you pick a bet and insert coins. The song ends on the finish line and rewinds for the next round. `M` or the SOUND box mutes. Browsers need one tap before audio can start.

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

## Audio

Background music is `audio/racing-william-tell-overture.mp3`. It belongs to the race round: it starts near its ending when you press START and its playback rate is nudged during the race so the song ends exactly as the leader crosses the finish line, then it rewinds for the next round. Sound effects are synthesised with the Web Audio API, and a built-in chiptune loop is used as a fallback if the MP3 cannot play.

> The MP3 is a third-party recording that is **not** covered by the MIT licence below. Rossini's composition is in the public domain, but the recording may carry its own rights. Replace it with your own or a freely licensed track before reusing this project.

## License

MIT for the code, see [LICENSE](LICENSE). The audio file is excluded, see above.
