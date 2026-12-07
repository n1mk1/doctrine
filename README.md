<p align="center">
  <img src="brand/doctrine-wordmark.webp" alt="Doctrine" width="320">
</p>

# Doctrine

A framework for Valorant teams to build, test and compare their macro playbook.

> Status: concept and design. No application code yet. This repository holds the product intent, the vision, the UI/UX design system and the UI mockups that the build will follow.

## Intention

Valorant teams already have a playbook. It lives in coaches' heads, VOD notes, Discord threads and half-finished docs. Doctrine gives it one home and one shape, so a team can write its plans down, test them against an opponent, and see exactly where and why a plan holds or breaks.

Doctrine is for Valorant only. Coaches and players are the users.

## Vision

### Playbooks

A playbook is a Markdown document tied to a map and a team. There are two kinds:

- **Roundplan:** one side and one round type (Pistol, Force, Full, Save, Half).
- **Gameplan:** a whole half, for one side.

There is no separate "scouting" or "predictive" playbook. A rival's playbook is just an ordinary playbook, written from watching them play, with the rival as its team. Prediction is built in, not bolted on.

### Versus: the core loop

Versus runs any playbook against any other: yours against a rival's, or two of your own. An AI plays out both sides and shows each side's decisions live, step by step, with the reasoning behind every decision traceable.

**The decision trace matters more than the result.** A win or loss says little on its own; the trace shows *why* a plan works or where it breaks.

Every finished run is saved as a **session**: a read-only record with a snapshot of both playbooks as they were, both decision traces and the outcome summary. Sessions survive edits to, or deletion of, the playbooks they came from. "Run again" starts a fresh session.

### Tags

Tags are how everything is typed, filtered and matched. They live in each playbook's Markdown frontmatter, so the file carries its own metadata:

```markdown
---
tags: [type:roundplan, buy:pistol, side:attack, map:ascent, team:main-roster, execute]
---
# A Main Execute
```

| Key | Values | Rule |
|---|---|---|
| `type` | `roundplan`, `gameplan` | Required, exactly one |
| `buy` | `pistol`, `force`, `full`, `save`, `half` | Exactly one on a roundplan; never on a gameplan |
| `side` | `attack`, `defence` | Required, exactly one |
| `map` | e.g. `ascent`, `bind`, `haven` | Required, exactly one |
| `team` | e.g. `main-roster` or a rival | Required, exactly one |

Free tags (`execute`, `retake`, `lurk`, `fake`) cover anything else.

Tags drive:

- **Filtering:** one tag search bar for playbooks and sessions (`side:attack map:ascent`).
- **Versus matching:** both playbooks must share `map` and `type` (and `buy` for roundplans) and have opposite `side`s. A mismatch can't run, and the UI names each clashing key.
- **Validation:** a missing required key, or two values for a one-value key, is flagged in the editor.
- **AI context:** tags go to the model with the playbook, so it knows the situation without parsing prose.

## UI/UX design

The full design system lives in [design.md](design.md) and is the source of truth for every UI decision. In short:

- **Dark and monochrome.** A near-black canvas (`#0a0a0b`), a four-step surface ladder with hairline borders, light gray text. White is the only accent, matching the black-and-white Doctrine mark. Color appears only for status (success, warning, danger).
- **Hierarchy without decoration.** Depth comes from surface lift, borders and type weight. No shadows on cards, no gradients, no glows.
- **Sharp and precise.** Small corners (2 to 12px) echo the angular logo. No pill buttons.
- **Type:** Geist Sans with tight tracking on large sizes, Geist Mono for code and timestamps.
- **The page never scrolls.** Every screen fits the viewport; only the panel holding long content scrolls.
- **Tags as chips.** Structured tags show key and value (`map ascent`) in a fixed order. Filtering happens inside one search bar with chips and suggestions, never in dropdowns.
- **Visible reasoning.** A Versus run builds as a live timeline: each step streams its reasoning, then collapses to its decision with a "Thought for Ns" toggle. The outcome summary appears only after the run finishes.
- **Stored lists.** Playbooks and sessions sit in a closeable side list with the tag search bar, grouped rows and delete that always asks first.
- **Accessible by default.** 4.5:1 text contrast, full keyboard use, visible focus rings, reduced-motion support.

## Brand

Logo files are in [`brand/`](brand/):

- `doctrine-mark.svg`: the icon, an open book made of three slanted panels. Uses `currentColor`.
- `doctrine-mark.webp`: the original icon image.
- `doctrine-wordmark.webp`: the "DOCTRINE" wordmark.

Keep them single-color (black, or white on dark). Don't stretch, recolor or redraw them.

## Planned stack

- Next.js (App Router), React, TypeScript
- Tailwind CSS and shadcn/ui
- Nebius (OpenAI-compatible) via the Vercel AI SDK
- Render Postgres with Drizzle ORM
- Hosted on Render from a Dockerfile

## Repository

| File | What it is |
|---|---|
| [README.md](README.md) | This overview |
| [design.md](design.md) | Design system: tokens, components, interaction patterns |
| [CLAUDE.md](CLAUDE.md) | Product rules and conventions for building Doctrine |
| [mockups/](mockups/) | Interactive UI mockups of the playbook editor, new playbook dialog and Versus |
| [brand/](brand/) | Logo files |
