[Read the illustrated case study](https://cosmicmule.github.io/elf-around-and-find-out/dev-specs.html) · [Source](https://github.com/cosmicmule/elf-around-and-find-out) · [[Home]]

## Why ribbons?

Manny wanted a Christmas game where Santa could stop a thief without hurting anyone. Ribbons made distance matter. A long shot stops an elf, but Santa still has to cross the room and collect them. That gave the player a reason to move toward trouble.

## Who did what?

| Contributor | Main responsibilities | Example |
|---|---|---|
| Manny | Creative direction and playtesting | Flagged hand fatigue and chose the nonviolent capture loop |
| Codex | Visual assets, front end and asset checks | Supplied character sheets, placement notes and the loading screen |
| Claude | Gameplay, level systems and integration | Designed boss encounters and connected artwork to live stages |

## How the game works

The side-scroller starts in **scroll.html**. JavaScript modules update the world and draw a 640 × 360 view to a 1920 × 1080 canvas. Web Audio mixes recorded character lines, effects and two music loops. Dialogue is generated during production, so playing requires no voice-service credentials.

## Lessons we kept

1. **Measure effort separately from difficulty.** Hold-to-fire and automatic collection reduce repetitive input. Rush timing controls enemy pressure independently.
2. **Write down sprite geometry.** Kevin’s 128 × 128 frames use a foot anchor at (64, 120). Draw the sleigh back, rider and front rail in that order. Check all six frames for slipping.
3. **Track delivery separately from release.** A painting can pass its size checks before a level uses it. Record what was drawn, what was integrated, what was playtested and what reached GitHub Pages.
4. **Leave one reproducible test.** For example, open the cellar in Practice, wrap an elf and approach it. Check that Santa collects it without an extra keypress and that the gift count matches the recovery.
