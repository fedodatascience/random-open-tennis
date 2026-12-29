# Game review

Reviewed on 28 December 2026, at commit `48c547d`. The review itself changed no game code. Problems 2, 3 and 5 have since been fixed, as marked below.

## Summary

The game is complete and playable. It looks good, the five courts feel different, and it needs no build or server. The main weakness is difficulty: **the rival almost never wins a point through its own play, except on ice.** It also found small pause bugs, now fixed, and some keyboard gaps.

The Žilina Open was added after this review. The same simulation on its court gives the same result as the other non-ice courts: 100% of points won against every rival style.

### Update, 29 December 2026: difficulty levels

Problem 1 is addressed by Easy, Normal and Hard. Easy is the game as reviewed below. The levels were tuned with 16,200 simulated points and less perfect automatic players, which react late and misjudge where to stand. Points won, averaged over all six courts and five rival styles:

| Simulated player | Reaction | Easy | Normal | Hard |
| --- | --- | --- | --- | --- |
| Beginner | 0.55 s | 81% | 39% | 20% |
| Average | 0.40 s | 97% | 67% | 41% |
| Good | 0.28 s | 99% | 87% | 67% |

These skill profiles are estimates, not measurements of real people. Ice stays the hardest court on every level (a good player wins 26% of points there on Hard) and the Moon the easiest (99%).

## What was tested

- Read all of the code.
- Ran the game in a desktop browser and checked the serve, pause, match end and menu by script.
- Looked at the match screen at phone portrait (375 × 812) and phone landscape (740 × 340) sizes.
- Simulated 20,000 points: 400 for each of the 25 court and rival combinations, with two styles of automatic player.

Not tested: a real phone, sound, Safari, Firefox or screen readers.

## Difficulty

The automatic player starts moving 0.25 seconds after the rival hits and always knows where the ball will arrive. A person is less precise, so read these as an upper limit. The **safe** player aims away from the lines and the **aggressive** player aims close to them.

| Court | Points won, safe | Points won, aggressive |
| --- | --- | --- |
| Terracotta Bay | 100% | 100% |
| Meadow Club | 100% | 100% |
| Harbour Nights | 100% | 100% |
| Glacier Rink | 99 to 100% | 62 to 75% |
| Sea of Tranquility | 100% | 100% |

Ranges cover the five rivals, with serving and receiving combined.

- **Off the ice, the simulated player did not lose a single point.** You run at 5.6 m/s, reach 1.7 m each way and swing automatically, so every ball can be reached.
- **Safe play wins by waiting.** Nearly all of those points ended with the rival hitting out.
- **On ice, most lost points were the player's own shots going wide** while sliding.
- **Deuce Duncan, "the hard draw", is hardest only on ice.** Elsewhere the difference is longer rallies.
- **Rallies can drag.** Averages were 6 to 18 shots, and the longest point took about 2.5 minutes, on the Moon. No point got stuck.

## Problems found

### Fix first

| # | Problem | Status | Where |
| --- | --- | --- | --- |
| 1 | The rival is too easy to beat, as above | **Fixed** with difficulty levels | `RIVALS`, `hitOp()`, `step()` |
| 2 | Pausing just after a "Perfect!" serve makes the "Paused" message disappear. After resuming, "Perfect!" stays on screen until the next message | **Fixed** | Timer in `serveMe()` |
| 3 | Pausing right after the last point does not hold the game: the result screen still appears | **Fixed** | Timer in `point()` |
| 4 | Keyboard players cannot aim the serve. Its direction is random | From the code | `serveMe()` |

### Smaller

| # | Problem | Status | Where |
| --- | --- | --- | --- |
| 5 | Space and Enter do not resume a paused game, although tapping the court does | **Fixed** | `act()` |
| 6 | After a match, keyboard focus is not on Rematch, so you have to Tab to it | Reproduced | `finish()` |
| 7 | Wins, losses and longest rally are shared, so Matej and David do not have separate records | Reproduced | `store` |
| 8 | In phone landscape, messages cover part of the net and far court | Seen | `#call` style |
| 9 | "Get there early to hit harder" does not mention that you must also slow down, and nothing says that standing left aims right | From the code | Menu text |
| 10 | The reduced-motion setting only stops the crowd jumping | From the code | `draw()` |
| 11 | The score is not announced to screen readers, though point messages are | From the code | `hud()` |

### Maintenance

- The code is very compact, with many statements per line and one-letter names. That makes changes harder to review.
- There are no automated tests.
- The game also exists as a separate copy published on Claude, which does not update from GitHub.
- The repository and site are public, including the names Matej and David.

## Suggested order

1. ~~Fix the pause bugs (2, 3 and 5).~~ Done.
2. ~~Rebalance the rival (1).~~ Done, with Easy, Normal and Hard.
3. Add keyboard serve aiming (4) and clearer instructions (9).
4. Keep separate records for Matej and David (7).
