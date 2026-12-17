# Super Cat: one prompt, five runs

One page that runs every version of the Super Cat platformer side by side, each made from the same prompt
by a different coding agent or setup.

Versions 1 to 3 and 5 were made with a second brain: the author's own notes, rules and memory that the
agent reads before it works. Version 4 was made without one, in a clean Claude Code session.

Live: https://teslanika.github.io/super-cat-game-compare/

| # | Agent | Game | Code |
|---|---|---|---|
| 1 | Claude Code, VS Code extension, with a second brain (Opus 5.5) | [play](https://teslanika.github.io/Super-cat-game/) | [repo](https://github.com/teslanika/Super-cat-game) |
| 2 | Claude, desktop app, with a second brain | [play](https://teslanika.github.io/super-cat-game-claude/) | [repo](https://github.com/teslanika/super-cat-game-claude) |
| 3 | Codex, VS Code extension, with a second brain (gpt-6.1-sol) | [play](https://teslanika.github.io/super-cat-game-codex/) | [repo](https://github.com/teslanika/super-cat-game-codex) |
| 4 | Claude Code, VS Code extension, **without** a second brain | [play](https://teslanika.github.io/super-cat-game-no-secondbrain/) | [repo](https://github.com/teslanika/super-cat-game-no-secondbrain) |
| 5 | Kimi Code, VS Code extension, with a second brain (K2.8 Preview, high effort) | [play](https://teslanika.github.io/super-cat-game-kimi/) | [repo](https://github.com/teslanika/super-cat-game-kimi) |

Click a game to play it; the others keep running. Alt+1 to Alt+5 switches games from the keyboard.
**Focus** makes the active game large and stacks the others on the right.

A version that is not published yet shows a placeholder; the page checks for it again every minute.

The page is one static `index.html`; GitHub Pages serves it from `main`.
