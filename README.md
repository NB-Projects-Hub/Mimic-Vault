# Mimic Vault

A short one-thumb mobile roguelike where you type a few words and the game turns them into a relic. Your last build becomes the boss you fight next time.

Built as a prototype for a game design written test (core loop plus a day-1 hook).

**Play:** add your link here

## How to play
- Drag anywhere to move. Your hero shoots on its own.
- Clear 5 rooms, then face the Mimic.
- Between rooms, take a relic. From room 3 you can type 2-4 words to forge your own.
- Keyboard: arrows or WASD to move, Space to dash, E for Nova, Q for Aegis, Esc or P to pause.

## About the AI forge
When you type a phrase, the game asks Claude for a small relic as JSON. Every number is clamped and run through a power budget so the AI cannot break balance. If the AI is not available, a keyword-based offline forge makes the relic instead. The relic card shows which one made it.

The AI call only works when the page is hosted where Claude's runtime is available. On a plain static host such as GitHub Pages, the offline forge is used.

## Tech
Single HTML file. three.js (r128) loaded from cdnjs for the 3D scene. No build step. Progress is saved in the browser's local storage.

## Built with
Designed by me, built in conversation with Claude.
