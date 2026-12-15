# Double Take Bay — Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400) [![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/benzplay/makefun-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400) [![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/benzplay/makefun-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

Five painted postcards, each printed twice — and the second printing quietly
changes seven details. A harbour at dawn, a bakery row, a garden cottage, a
night market and a balloon meadow: every scene is drawn twice from the same
canvas code, and the right-hand copy flips seven named details — a vanished
cloud, a recoloured door, a duck that swam away.

![Double Take Bay mid-hunt: two harbour pictures side by side, three differences ringed, four still to find](screenshots/1-cover.jpg)

## How to play

- **Click a difference in either picture.** Found differences are ringed in
  both pictures with a green tick, and the big counter at the top always
  shows how many are left.
- **Keyboard hunt:** arrow keys or WASD steer the gold ring, `Q`/`E`/`Tab`
  switch picture, `Enter` marks the spot.
- **Wrong clicks cost 5 seconds.** Streaks pay extra points, and leftover
  time turns into score when a postcard is complete.
- **Hints (`H`):** three per postcard, 40 points each, a pulsing gold ring
  around one remaining difference.
- **`P`** pauses, **`R`** restarts the postcard, **`1`–`5`** pick a postcard
  from the title screen.
- Earn up to **three stars** per postcard: fast and flawless takes all three.

## Run it

Open `game/index.html` in a desktop browser — one self-contained file, no
network, no build step. Or serve the repository root with `node serve.ts`
and open the printed address. `node main.ts` hands the game in: it copies
`game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun library.

Entered in the make.fun bounty
[Make the best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400).
MIT licensed; all art, names and sounds are original to this entry.
