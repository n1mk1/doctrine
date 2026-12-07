# UI mockups

Interactive mockups of Doctrine's three core screens. They follow [design.md](../design.md) and are the reference for building the real UI.

| File | Screen |
|---|---|
| [Main.dc.html](Main.dc.html) | Playbook editor: the Playbooks list with the tag search bar, closeable panel and delete, plus the Markdown editor and preview |
| [NewPlaybook.dc.html](NewPlaybook.dc.html) | New playbook dialog: side, plan type, round type, map and team, which become the playbook's tags |
| [Versus.dc.html](Versus.dc.html) | Versus: two playbook slots with the tag match check and picker, the live decision trace for each side, the outcome summary, and the Sessions list |
| [canvas.json](canvas.json) | How the three boards are laid out on the design canvas |

## Viewing them

These files are design-canvas sources, not standalone pages. Their markup (`<x-dc>`, `{{ holes }}`, `sc-for`, `sc-if`) and the `Component` script are rendered by the design canvas's runtime (`support.js`), which isn't in this repo, so opening a file directly in a browser won't render the screen.

They are published as a private design canvas on claude.ai, where each board is interactive: https://claude.ai/artifact/NoMRXy9QWTtyQA4DfJkhBg

Each board has options for reviewing states without clicking through:

- **Playbook editor:** `startState` (Editing, Options menu, Delete confirm) and `sidePanel` (Open, Closed)
- **Versus:** `startState` (New session, Saved session, Delete confirm) and `sidePanel` (Open, Closed)

## Sample data

Playbooks, teams and sessions in the mockups are made up. Rival teams show as `[Rival team]`. Every saved session replays the same sample decision trace.
