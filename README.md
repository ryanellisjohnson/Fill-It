# Filled It!

A browser arcade game in the Qix / Xonix tradition, written as a single HTML file with no dependencies.
It is an original homage to **Fill It!** (1998), the Java applet by Burkhard Ratheiser.

**Play it now:** <https://ryanellisjohnson.github.io/Fill-It/>

Or open `index.html` in any modern browser. There is nothing to build or install.

## How to play

- You travel along the **edge** of the open field. Steer into the open to draw a trail.
- Return to the edge and the area you cut off is **filled**. Filled ground is solid: you can only move around its edge, and you stop at the edge until you press a direction again.
- Bouncing **aliens** roam the open field. If one touches you or your trail, you lose a life and the trail is wiped.
- Seal an alien into a pocket cut off from the main field to **trap** it for a bonus.
- Fill **75%** of the field, or trap every alien, to clear the level. Each level adds an alien and more speed, and grants an extra life.
- Big captures score extra. Your best score is remembered in the browser.

## Controls

| Action | Keys |
| --- | --- |
| Move | Arrow keys or W A S D |
| Pause / resume | P or Esc |
| Restart (asks first) | R |
| Start / continue | Enter or Space |
| Touch | Swipe on the field, or use the on-screen pad |

## Scoring

- 1 point per filled cell, multiplied by the level.
- Captures of 120+ cells earn a 50% bonus; 300+ cells double.
- Each trapped alien is worth 500 × level.
- Clearing a level: 500 × level, plus a bonus for filling past 75% or for trapping every alien.

## Files

- `index.html` — the whole game: markup, styles and script.

## Credits and license

Game design in this genre goes back to Taito's *Qix* (1981) and *Xonix* (1984). The direct inspiration is
*Fill It!* by Burkhard Ratheiser (1998). No code, art or sound from any of those games is used here;
everything in this repository is original and released under the [MIT License](LICENSE).
