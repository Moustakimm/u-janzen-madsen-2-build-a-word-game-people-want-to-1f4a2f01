# Letter Thief 🎭

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Moustakimm/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Moustakimm/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

An original word game for the [make.fun Build a Word Game People Want to Play bounty](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01).

You build words from a rack of 7 letters — but after **every word you play,
the Thief steals your most valuable remaining letter** and drops a random new
one in its place. The stolen letter goes to his vault, gone for good. Use the
★ fresh letter in your next word for a +10 bonus. Plan your next word before
you play this one.

## How to play

- **Goal:** play 4 words in each of 3 rounds (12 words total) and score as
  much as you can before the Thief leaves you with nothing useful.
- **Build words:** click the letter tiles or type letters. Words must be
  3–7 letters, in the word list, and built only from your rack.
- **Score:** letter points add up; 5+ letter words earn a +5 bonus, and using
  the ★ fresh letter earns +10.
- **Stuck?** Beg the Thief once per round for a fresh rack (−5 points).
- **Controls:** `Enter` play the word, `Backspace` clear, `?` how to play.

## Run it

Open `game/index.html` in desktop Chrome — no install, no network, no build
step. Or serve it locally: `node serve.ts`, then open http://localhost:8080.

## Hand in

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output directory
and writes `dossier.json` with the vendored make.fun library:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
