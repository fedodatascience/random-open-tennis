# How the game works

Everything is in `index.html`: styles, page markup and one script, with no libraries. The only outside request is for two Google Fonts (Figtree and Lilita One). Without them the game falls back to system fonts.

## A match

1. **Menu.** Pick an event, a player, a difficulty, a match length (one game, first to 3 or first to 6) and optionally Shuffle. Shuffle always changes the rival's style and, in the Random Open, the court. Switching event also makes a new draw.
2. **Server.** Chosen at random for the first game, then alternates each game.
3. **Points.** 0, 15, 30, 40, deuce and advantage, as in real tennis.
4. **Winning.** The first player to the chosen number of games wins. There is no two-game margin, tie-break or set.
5. **Rematch.** Keeps the same court and rival style.

The script tracks this in `mode`:

```
menu -> serve -> toss -> rally -> dead -> serve (next point)
          ^        |                 |
          +--------+                 +--> menu (match over)
        missed toss
```

### Simplified compared with real tennis

- Serves always land in, so there are no faults, double faults or lets.
- The ball never hits the net. `shot()` lengthens the flight until the ball clears it.
- There are no volleys. Every ball is hit after one bounce.
- Your shots can go wide but never long.
- Singles court only, and players do not change ends.

## Courts

Random Open courts are set in `COURTS`. The Žilina court is separate, in `ZILINA`, so it is never drawn at random. `court()` picks the right one for the chosen event.

| Court | Surface | Gravity `g` | Bounce height `cor` | Speed kept `fr` | Flight time `tm` | Grip `grip` |
| --- | --- | --- | --- | --- | --- | --- |
| Terracotta Bay | Clay | 9.8 | 0.80 | 0.62 | 1.08 | 14 |
| Meadow Club | Grass | 9.8 | 0.62 | 0.78 | 0.94 | 14 |
| Harbour Nights | Hard | 9.8 | 0.74 | 0.70 | 1.00 | 14 |
| Glacier Rink | Ice | 9.8 | 0.55 | 0.86 | 1.06 | 2.6 |
| Sea of Tranquility | Moon | 4.0 | 0.86 | 0.66 | 1.50 | 7 |
| Žilina (Žilina Open only) | Clay | 9.8 | 0.78 | 0.66 | 1.03 | 14 |

Higher `tm` means slower shots. Lower `grip` means more sliding. The rival's grip never drops below 6, so ice affects you more than the rival.

## Rival styles

Set in `RIVALS`. The rival carries the name of the player you did not choose, and the style supplies the look and behaviour.

| Style | Speed `sp` | Power `pw` | Base error `er` | Aim for the sides `ag` | Special |
| --- | --- | --- | --- | --- | --- |
| Gran Slam | 3.3 | 0.12 | 0.05 | 1.00 | |
| Benny Boom | 3.7 | 0.30 | 0.13 | 0.80 | |
| Lola Lob | 3.9 | -0.10 | 0.02 | 0.50 | |
| Deuce Duncan | 4.5 | 0.18 | 0.04 | 0.85 | |
| Captain Dropshot | 3.8 | 0.05 | 0.06 | 0.70 | 30% drop shots |

## Difficulty

Set in `LEVELS`; `lv()` returns the chosen one. The rival values multiply the style's own numbers.

| Level | Rival speed `sp` | Rival mistakes `er` | Rival shot time `tm` | Your speed `run` | Your reach `reach` |
| --- | --- | --- | --- | --- | --- |
| Easy | × 1 | × 1 | × 1 | 5.6 m/s | 1.7 m |
| Normal | × 1.1 | × 0.6 | × 0.87 | 4.3 m/s | 1.3 m |
| Hard | × 1.2 | × 0.4 | × 0.8 | 4.0 m/s | 1.1 m |

Easy plays exactly as the game did before levels existed. A lower shot time means a faster ball. The rival's own reach is always 1.7 m.

## Your shots

- **Reach:** you hit any ball within your reach to either side (1.1 to 1.7 m, depending on difficulty). Forward and backward movement is automatic.
- **Aim:** the distance between you and the ring, scaled so that your full reach aims 5 m from the centre. The sideline is at 4.115 m and balls past 4.2 m are out, so using more than 84% of your reach sends the ball wide. Aiming is therefore more sensitive on harder levels.
- **Power:** builds while the ring is within reach and you are moving slower than 2 m/s. It takes 0.8 seconds to fill.
- **Pace:** shots get slightly faster as a rally goes on, up to 14 shots.

## Your serve

The toss lasts 1.05 seconds and peaks halfway. Hitting within about 0.09 seconds of the peak shows "Perfect!" and gives the fastest serve. A worse hit is slower but still goes in. If you miss the toss, you simply toss again.

## The rival

After your shot, the rival waits 0.3 to 0.52 seconds, then runs to where the ball is going, misjudging it by up to 0.55 m. Its chance of hitting out on a shot is:

```
base error + 0.02 + 0.13 * stretch² + 0.006 * rally length (up to 24)
```

The result is multiplied by the level's `er`.

`stretch` runs from 0 (ball at its feet) to 1 (ball at full reach). Making the rival run therefore causes more errors. It hits towards the side you are not on more often than not.

## Saved data

Kept only in the player's browser, in `localStorage` under `random-open`:

| Key | Meaning |
| --- | --- |
| `ev` | Chosen event: 0 Random Open, 1 Žilina Open |
| `lvl` | Difficulty: 0 Easy, 1 Normal, 2 Hard |
| `me` | Chosen player: 0 Matej, 1 David |
| `w`, `l` | Matches won and lost |
| `rally` | Longest rally, in shots, serve included |
| `len` | Match length: 1, 3 or 6 |
| `snd` | Sound on or off |

## Code map

| Section of the script | What it does | Main functions |
| --- | --- | --- |
| Top | Courts, rivals, names, saved data, state | `reset` |
| camera | Turns court metres into screen pixels, paints the background once per size | `P`, `size`, `paint`, `art`, `zilina` |
| sound | Generated effects, no audio files | `snd`, `clap` |
| rules | Scoring, server, messages, end of match | `setup`, `point`, `finish`, `hud` |
| ball | Shots, serves, movement, bounces, hits | `shot`, `hitMe`, `hitOp`, `step` |
| drawing | Players, ball, net, rings | `man`, `drawBall`, `net`, `draw` |
| input | Touch, mouse, keyboard, pause, menu | `act`, `pause`, `menu`, `deal`, `begin` |
| boot | Animation loop and start | `loop`, `start` |

**Coordinates** are in metres. `x` runs left to right with 0 at the centre, `y` runs from your baseline (0) to the rival's (24) with the net at 12, and `z` is height.

In the scores and point code, player `0` is always you and `1` is the rival, whoever you chose.

`window.claude.hot` near the end is only used by the version published on Claude. It keeps a match going when that page updates and does nothing on GitHub Pages.

## Common changes

| To change | Edit |
| --- | --- |
| Player names | `NAMES` |
| Your character's look | `ME` |
| Event names | `EVENTS` |
| Add a Random Open court | A row in `COURTS`. `art` must be one of `bay`, `meadow`, `city`, `ice`, `moon`, or a new scene in `art()` |
| Add a rival style | A row in `RIVALS`. `hat` can be `bun`, `band`, `tail` or `cap` |
| Match lengths | The `[1,3,6]` list in `menu()` |
| Difficulty, including your speed and reach | `LEVELS` |
| The rival's reach | `REACH` |
| Rival mistakes | `er` per style, or the formula in `hitOp()` |
