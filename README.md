# Star Evolution (main game, beta)

A modular hex-grid strategy wargame for the browser, based on the Star Evolution tabletop game. Pick a faction, command four units plus a reserve, claim areas, open chests, fight the world and each other. It is a single HTML file: no install, no account, nothing is sent anywhere.

**Status: 0.3 beta, work in progress.** Placeholder art, numbers and some systems are still being tuned. Expect rough edges.

## Play

Open `star_evolution.html` in a modern desktop browser (Chrome, Edge or Firefox with WebGL). Mouse and keyboard are the main way to play. Mobile is not the target of this build.
Use this URL to test the game: https://evaunit34.github.io/star-evolution-main-game/ 
Game is WIP expect bugs and revisions.

## Modes

| Mode | What it is |
|---|---|
| Tutorial | Guided, no fog, a small action window (Interact and Finish). The Dungeon Master (DM) toggles systems on one at a time. |
| Ladder | A stepped rule set that grows as you go. |
| Full | Every system on, fog of war, the AI re-rolls the world layout each phase. |
| Chill / Party | Relaxed and silly variants with helps and extra modifiers. |
| Experimental RTS | A real-time take with cooldowns, counter charge and pause. |

Almost every system can be switched on or off (Options, or the DM menu in Tutorial).

## Basics

- **Turn:** draw, action phase, counterplay window, counteraction, end.
- **Each unit has** an Action, a Bonus action and a Move. Default movement is 6 hexes (7 from level 5). Only colored (zone) tiles slow you down, by 1.
- **Attacks:** Grey attack, or a technique. Techniques show their range; a higher range costs more chi.
- **Chests and enemies** appear in phases (placement A, B, or a mix). Enemies and chests near your units are always visible through fog.
- **Areas (forts, mines, caves):** stand on an area and Interact to conquer it (an action). Revisit with bonus actions. Your unit holds it for up to 3 visits or two turns, then the game steps it one hex off and a guard of your faction takes its place. A faction-colored flag marks the area.
- **Stealing an area:** defeat the guard, stand on the area until the end of your turn, then claim it next turn.
- **Counterplay window:** when another side ends its turn you get about 45 seconds to use ONE action: a quickplay magic card, an area-attack technique or a support technique. It is skipped when you have nothing to use.
- **Q/A button** (top bar) answers "why can't I do that?" and explains how things work.

## Controls

| Key | Action |
|---|---|
| Click unit, click blue hex | Select, move (click twice to confirm) |
| Click enemy in range | Grey attack |
| Double-click unit | Shortcut menu (also V) |
| F | Interact |
| X (twice) | Finish unit |
| Enter (twice) | End action phase |
| Right-click | Move or attack (RTS) |

Every key can be rebound in Options. Key hints on buttons can be turned off there too.

## Map builder

From the main menu, **Map builder** opens an editable copy of the Classic map (a preset similar to the table map). Change terrain, zones, blocked hexes, start slots, areas and chest/enemy spots, playtest it, and share it with a code. Blank maps are available too.

## Accessibility and privacy

Text size, color-blind palette with symbols, animations and shake off, confirmations, hints and assist buttons are all in Options. There is no tracking and no routine data collection.

## Build from source

```
npm install
npm run build      # dist/star_evolution.html
npm test           # rules-engine tests
npm run typecheck
```

Rules live in `src/core` (a TypeScript port of the original Godot rules), world logic in `src/game`, the Three.js view in `src/ui`, and tuning numbers in `data/*.json`. See `DEVNOTES.md` for design notes and the changelog. Do not re-run `tools/gd2ts.py` on this copy: it contains hand edits.

## Credits and license

Star Evolution is written by its author, who also writes the light novel series it comes from. Art in this build is placeholder (some AI-generated) and will be replaced. Add your license here before publishing.
