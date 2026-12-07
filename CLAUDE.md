# doctrine

## What Doctrine is

A framework for Valorant teams (Valorant only) to build their macro playbook. Coaches and players write playbooks: Roundplans (one side and one round type: Pistol, Force, Full, Save, Half) and Gameplans (a whole half, per side), each tied to a map and team.

There is no separate "predictive" playbook type. A playbook of a rival is just an ordinary playbook, written from watching them play, with the rival as its team. Prediction is built in, not a feature of its own.

The core loop is comparison. Versus runs any playbook against any other (yours against a rival's, or two of your own) and shows each side's decisions live, with the reasoning traceable.

The decision trace matters more than the win/loss result: it shows *why* a plan works or breaks.

## Tags

A playbook is a Markdown document, and tags are how it's typed, filtered and matched. There are no separate fields for plan type, buy, side, map or team: they are all tags, stored in the Markdown frontmatter so the file carries its own metadata.

```markdown
---
tags: [type:roundplan, buy:pistol, side:attack, map:ascent, team:main-roster, execute]
---
# A Main Execute
```

**Structured tags** are `key:value`, lowercase, values in kebab-case. Each key has a fixed meaning:

| Key | Values | Rule |
|---|---|---|
| `type` | `roundplan`, `gameplan` | Required, exactly one |
| `buy` | `pistol`, `force`, `full`, `save`, `half` | Exactly one on a roundplan; never on a gameplan |
| `side` | `attack`, `defence` | Required, exactly one |
| `map` | a map name, e.g. `ascent`, `bind`, `haven` | Required, exactly one |
| `team` | a team name, e.g. `main-roster` or a rival's | Required, exactly one. Your team or a rival's; that's what makes a playbook a prediction |

**Free tags** have no key (`execute`, `retake`, `lurk`, `fake`). Any number, for anything the structured keys don't cover.

What tags drive:
- **Filtering:** the playbook list and search filter by any tag (`side:attack map:ascent`).
- **Versus matching:** the two playbooks must share `map`, and `type` (and `buy` for roundplans), and have opposite `side`s. A mismatched pair can't run: the UI disables Run and names each clashing key, and the API must reject the run too, not just the UI.
- **Validation:** a playbook missing a required key, or with two values for a one-value key, is flagged in the editor and can't run in Versus.
- **AI context:** tags are sent with the playbook so the model knows the situation without parsing prose.

## Versus sessions

Versus runs are stored the way playbooks are, as **sessions**, listed and filtered beside the Versus screen.

- **Saved automatically:** a run is saved when it finishes. A stopped run isn't saved.
- **What's kept:** both playbooks, each side's full decision trace (decisions and reasoning), and the outcome summary.
- **Snapshots:** a session keeps a copy of both playbooks as they were when it ran, so its trace still reads correctly after either playbook is edited or deleted.
- **Read-only:** a saved session can't be edited. Run again starts a new session with the same playbooks.
- **Tags:** a session takes `type`, `buy` and `map` from its playbooks, a `team` for each side's team, and adds `winner:attack` or `winner:defence`. It's filtered with the same tag search bar as playbooks.
- **Delete:** deleting a session asks first, is permanent, and never touches the playbooks. Deleting a playbook doesn't delete its sessions.

## Stack

Full-stack AI app, one Next.js codebase (frontend + API).

- **Framework:** Next.js (App Router), React, TypeScript
- **UI:** Tailwind CSS, shadcn/ui
- **AI:** Nebius (OpenAI-compatible API) via the Vercel AI SDK (`ai` + `@ai-sdk/openai-compatible`). The API key lives in `NEBIUS_API_KEY`, read only on the server, never in client code.
- **Database:** Render Postgres, accessed with Drizzle ORM
- **Hosting:** Render web service built from a Dockerfile (Next.js `output: "standalone"`)

## Commands

```powershell
# install
# dev
# test
# lint
# build
```

## Project layout

<!-- Key folders and what lives in them. -->

## Design

[design.md](design.md) is the source of truth for every UI/UX decision: colors, type, spacing, radius and components. Read it before building or changing any UI. Use its tokens rather than ad-hoc values, and when a new UI decision is made, record it in design.md.

## Brand

Logo files live in `brand/`:

- `doctrine-mark.svg`: the icon (an open book made of three slanted panels). Vector, uses `currentColor`, so it takes the surrounding text color. Use this for favicons, app icons and UI.
- `doctrine-mark.webp`: the original icon image.
- `doctrine-wordmark.webp`: the "DOCTRINE" wordmark. Raster only for now; there is no SVG yet.

Both logos are black on white. Keep them single-color (black, or white on dark backgrounds) and don't stretch, recolor with gradients, or redraw them.

## Conventions

- Keep changes small and focused; match the style of surrounding code.
- Never commit secrets. `.env*` files stay out of git.
- Run tests and lint before calling a change done.

## Notes for Claude

<!-- Gotchas, things to avoid, decisions already made. -->
