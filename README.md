# Super Cat: one prompt, four runs

One page that runs every version of the Super Cat platformer side by side, each made from the same prompt
by a different coding agent or setup.

Live: https://teslanika.github.io/super-cat-game-compare/

| # | Agent | Game | Code |
|---|---|---|---|
| 1 | Claude Code, VS Code extension with the Knowledge Twin vault (Opus 5.5) | [play](https://teslanika.github.io/Super-cat-game/) | [repo](https://github.com/teslanika/Super-cat-game) |
| 2 | Claude, desktop app | [play](https://teslanika.github.io/super-cat-game-claude/) | [repo](https://github.com/teslanika/super-cat-game-claude) |
| 3 | Codex, VS Code extension (gpt-6.1-sol) | [play](https://teslanika.github.io/super-cat-game-codex/) | [repo](https://github.com/teslanika/super-cat-game-codex) |
| 4 | Claude Code, VS Code extension, no second brain | [play](https://teslanika.github.io/super-cat-game-no-secondbrain/) | [repo](https://github.com/teslanika/super-cat-game-no-secondbrain) |

Click a game to play it; the others keep running. Alt+1 to Alt+4 switches games from the keyboard.
**Focus** makes the active game large and stacks the others on the right.

A version that is not published yet shows a placeholder; the page checks for it again every minute.

The page is one static `index.html`; GitHub Pages serves it from `main`.
