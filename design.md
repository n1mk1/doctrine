---
version: 0.1.0
name: Doctrine
description: "Doctrine's design system: a dark, monochrome interface for an AI product. A near-black canvas, a four-step surface ladder with hairline borders instead of shadows, light gray text, and white as the only accent, matching the black-and-white Doctrine mark. Type is Geist Sans with tight tracking on display sizes and Geist Mono for code. Corners are small and sharp to echo the angular logo. Hierarchy comes from surface lift, borders and type weight, never from color."

colors:
  # Accent (monochrome: white is the accent)
  primary: "#f5f5f6"
  on-primary: "#0a0a0b"
  primary-hover: "#e2e2e5"
  primary-pressed: "#cfcfd3"
  focus-ring: "#f5f5f6"

  # Text
  ink: "#f5f5f6"
  ink-muted: "#c9c9ce"
  ink-subtle: "#8b8b93"
  ink-tertiary: "#5f5f67"

  # Surfaces (lowest to highest)
  canvas: "#0a0a0b"
  surface-1: "#111113"
  surface-2: "#17171a"
  surface-3: "#1d1d21"
  surface-4: "#232328"

  # Borders
  hairline: "#26262b"
  hairline-strong: "#34343a"
  hairline-tertiary: "#424249"

  # Status (state only, never decoration)
  success: "#2fb457"
  warning: "#e5a50a"
  danger: "#f06066"

  # Overlay
  overlay: "rgba(0, 0, 0, 0.6)"

typography:
  display-xl:
    fontFamily: Geist Sans
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -1.6px
  display-lg:
    fontFamily: Geist Sans
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.10
    letterSpacing: -1.2px
  display-md:
    fontFamily: Geist Sans
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.8px
  headline:
    fontFamily: Geist Sans
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.4px
  title:
    fontFamily: Geist Sans
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: -0.2px
  body-lg:
    fontFamily: Geist Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.60
    letterSpacing: 0
  body:
    fontFamily: Geist Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  body-sm:
    fontFamily: Geist Sans
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0
  caption:
    fontFamily: Geist Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.40
    letterSpacing: 0
  label:
    fontFamily: Geist Sans
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.30
    letterSpacing: 0
  button:
    fontFamily: Geist Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: 0
  eyebrow:
    fontFamily: Geist Sans
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.30
    letterSpacing: 0.6px
  mono:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0

rounded:
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  pill: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  xxxl: 64px
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 8px 14px
    height: 36px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline-strong}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 8px 14px
    height: 36px
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink-muted}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 36px
  button-ghost-hover:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
  button-destructive:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.danger}"
    borderColor: "{colors.hairline-strong}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 8px 14px
    height: 36px
  button-destructive-hover:
    backgroundColor: "{colors.danger}"
    textColor: "{colors.on-primary}"
  icon-button:
    backgroundColor: "transparent"
    textColor: "{colors.ink-subtle}"
    rounded: "{rounded.md}"
    size: 32px
  text-input:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    placeholderColor: "{colors.ink-tertiary}"
    borderColor: "{colors.hairline-strong}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 36px
  text-input-focused:
    borderColor: "{colors.ink-subtle}"
    ring: "2px {colors.focus-ring}"
  text-input-error:
    borderColor: "{colors.danger}"
  field-error-text:
    textColor: "{colors.danger}"
    typography: "{typography.caption}"
  chat-composer:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline-strong}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.xl}"
    padding: 12px 16px
    minHeight: 56px
    maxHeight: 240px
  chat-message-user:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.lg}"
    padding: 10px 14px
    maxWidth: 80%
  chat-message-assistant:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-lg}"
    padding: 0
    maxWidth: 720px
  code-block:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink-muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.mono}"
    rounded: "{rounded.lg}"
    padding: 12px 16px
  inline-code:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.mono}"
    rounded: "{rounded.sm}"
    padding: 1px 5px
  card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  card-hover:
    backgroundColor: "{colors.surface-2}"
    borderColor: "{colors.hairline-strong}"
  dialog:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline-strong}"
    typography: "{typography.body}"
    rounded: "{rounded.xl}"
    padding: 24px
    maxWidth: 480px
  dropdown-menu:
    backgroundColor: "{colors.surface-3}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline-strong}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 4px
  dropdown-item-hover:
    backgroundColor: "{colors.surface-4}"
    rounded: "{rounded.sm}"
  tooltip:
    backgroundColor: "{colors.surface-4}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline-tertiary}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 4px 8px
  toast:
    backgroundColor: "{colors.surface-3}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline-strong}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 12px 16px
  status-badge:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink-muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 2px 8px
  tag-chip:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    keyColor: "{colors.ink-subtle}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 2px 8px
    height: 24px
  tag-chip-invalid:
    borderColor: "{colors.danger}"
  tag-add:
    backgroundColor: "transparent"
    textColor: "{colors.ink-subtle}"
    borderColor: "{colors.hairline-strong}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: 2px 8px
    height: 24px
  skeleton:
    backgroundColor: "{colors.surface-2}"
    rounded: "{rounded.sm}"
  sidebar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    width: 260px
  sidebar-item-active:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    height: 56px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-subtle}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    padding: 64px 32px
---

## Overview

Doctrine is an AI product, and its interface should feel precise and quiet: a dark workspace where the user's content and the AI's answers are the only things that stand out.

The canvas is near-black (`{colors.canvas}` "#0a0a0b"), never pure `#000000`. Panels, cards and menus sit on a four-step surface ladder (`{colors.surface-1}` to `{colors.surface-4}`), each step slightly lighter, with 1px hairline borders. Text is light gray (`{colors.ink}`), with three dimmer steps for secondary information.

**The accent is white.** The Doctrine mark is black and white, so the interface is monochrome too. The primary button, focus ring and active states use `{colors.primary}` (near-white). There is no brand hue. Status colors (`success`, `warning`, `danger`) appear only when they mean something.

**Key characteristics:**
- Dark only for now. Light mode is an open decision (see below).
- Monochrome. White is the only accent; color is reserved for status.
- Hierarchy comes from surface lift, hairline borders and type weight, not shadows or color.
- Small, sharp corners (2–8px for most things) to echo the angular logo.
- Geist Sans with tight tracking on large type; Geist Mono for code.
- Content first: AI responses are set in comfortable reading type with generous line height, not crammed into bubbles.

## Brand

- Logo files are in `brand/`. Use `doctrine-mark.svg` (it uses `currentColor`) for the app icon, favicon and the nav.
- On the dark canvas, the mark is `{colors.ink}`. Never recolor it with a hue or gradient, and never stretch it.
- Clear space around the mark is at least half its height.
- The wordmark (`doctrine-wordmark.webp`) is for marketing pages only. In the app, use the mark alone or the mark next to "Doctrine" set in `{typography.title}`.

## Colors

| Role | Token | Use |
|---|---|---|
| Page background | `canvas` | App and page floor |
| Panels, inputs, cards | `surface-1` | First lift |
| User messages, secondary buttons, hover | `surface-2` | Second lift |
| Menus, toasts | `surface-3` | Floating layers |
| Tooltips, menu item hover | `surface-4` | Topmost layer |
| Default border | `hairline` | Card and section edges |
| Input and control border | `hairline-strong` | Anything interactive |
| Primary text | `ink` | Headings, body, AI responses |
| Secondary text | `ink-muted` | Supporting copy, nav items |
| Meta text | `ink-subtle` | Timestamps, hints, icons |
| Disabled, placeholder | `ink-tertiary` | Never for readable body text |

Rules:
- Body text uses `ink` or `ink-muted`. `ink-subtle` is for short meta text only, and `ink-tertiary` only for placeholders and disabled states (it is below 4.5:1 contrast).
- `danger` is for errors and destructive actions only. `success` and `warning` are for status only. None of them are used for decoration, illustration or emphasis.
- No gradients and no glows.

## Typography

- Fonts: **Geist Sans** and **Geist Mono**, loaded with `next/font` (the `geist` package). Fallback: `ui-sans-serif, system-ui, sans-serif` and `ui-monospace, monospace`.
- App UI runs on `body` (14px). AI responses and the chat composer use `body-lg` (16px) for reading comfort.
- Display sizes (`display-*`) are for marketing pages and empty-state headings only, not inside the app chrome.
- Large type tightens: tracking goes from -1.6px at 64px to 0 at body sizes.
- `eyebrow` is uppercase, used for small section labels.
- Weights: 400 for text, 500 for labels and buttons, 600 for headings. No bold (700) in the app.
- Numbers in tables and counters use tabular figures (`font-variant-numeric: tabular-nums`).

## Layout and spacing

- **The page never scrolls.** This is a core rule. Every app screen fits the viewport (`height: 100vh`, `overflow: hidden` on the shell). When content is longer than the space, the specific panel that holds it scrolls (`flex: 1; min-height: 0; overflow-y: auto`), never the page. Design screens so the fixed parts (header, setup, toolbars) stay compact and the scrolling panels take the remaining height.
- 4px base unit. Use the spacing tokens; don't invent values.
- App shell: `sidebar` (260px, collapsible) on the left, content on the right, `top-nav` (56px) only where needed.
- Chat column: centered, max 720px wide, with `spacing.lg` (24px) between messages.
- Marketing pages: max content width 1200px, `spacing.section` (96px) between sections.
- Mobile: the sidebar becomes a slide-over, the composer is pinned to the bottom, side padding is 16px.

## Shapes

- `rounded.md` (6px): buttons, inputs, sidebar items.
- `rounded.lg` (8px): cards, menus, code blocks, toasts, user messages.
- `rounded.xl` (12px): dialogs and the chat composer only.
- `rounded.pill`: badges only.
- Nothing larger than 12px. No fully rounded buttons.

## Elevation and depth

- No drop shadows on cards or panels. Lift is shown by stepping up the surface ladder and adding a hairline border.
- Floating layers (menus, dialogs, toasts) may use one soft shadow to separate from the content: `0 8px 24px rgba(0, 0, 0, 0.4)`.
- Dialogs sit over `{colors.overlay}`.

## Components

The `components` tokens above define the look. Behavior notes:

- **Buttons:** one `button-primary` per view at most; everything else is secondary or ghost. Icon-only buttons always have a tooltip and an `aria-label`. Loading buttons keep their width and show a spinner in place of the label.
- **Inputs:** labels sit above the field in `label`. Errors show a `danger` border plus a `field-error-text` message below, never color alone.
- **Focus:** every interactive element shows a 2px `focus-ring` with a 2px offset on keyboard focus (`:focus-visible`).
- **Scrollbars:** never the browser default. Thin, with no track and no arrow buttons: a pill-shaped `hairline-strong` thumb that turns `hairline-tertiary` when you hover over the area it scrolls. Set `color-scheme: dark` on the root so native controls match. Use `scrollbar-width: thin` and `scrollbar-color` (Chrome, Firefox), plus matching `::-webkit-scrollbar` rules for Safari: 10px wide, a 3px transparent border around the thumb, no buttons.
- **Dialogs:** for confirmations and short forms only. Destructive confirmations name the thing being deleted and use `button-destructive`. A dialog is never taller than the window: its header and action buttons stay fixed and only the form body between them scrolls.
- **Toasts:** bottom-right on desktop, top on mobile, auto-dismiss after 5s unless they contain an action.
- **Empty states:** a short heading, one sentence, and one primary action. No illustrations.
- **Tags:** shown as `tag-chip`s with square-ish corners (`rounded.sm`), so they never look like the pill-shaped status badges. A structured tag shows its key in `ink-subtle` and its value in `ink` (`map ascent`); a free tag shows just its text. Chips sit in one wrapping row, in the fixed order type, buy, side, map, team, then free tags. A `tag-add` chip ("+ Tag") ends the row where tags are editable. An invalid tag (missing required key, duplicate key) gets `tag-chip-invalid` plus a message in `field-error-text`.
- **Tag filters live in the search bar.** No filter dropdowns or select rows. One search bar everywhere playbooks or sessions are listed (the Playbooks tab, the Versus picker and the Sessions list):
  - Applied filters are `tag-chip`s inside the bar, each with a remove (×) button. Locked filters (like a Versus slot's side) show a lock icon and no ×.
  - Typing opens a suggestion list under the bar (`dropdown-menu`): an empty bar suggests the keys (`side:`, `type:`, `buy:`, `map:`, `team:`); `si` suggests `side:`; `side:` lists its values; a bare value like `pis` jumps to `buy:pistol`; free tags match too. Each key appears once, so a new `side:` chip replaces the old one.
  - Enter applies the top suggestion, Backspace in an empty bar removes the last chip, Escape closes the list. Suggestions apply on mouse-down so the input keeps focus.
  - Text that isn't a tag searches names. A result count and "Clear" sit under the bar, and an empty result says "No playbooks match".
  - It's a real combobox: `role="combobox"` on the input, `role="listbox"`/`option` on the list.
- **Tag matching:** where two playbooks must fit together (Versus), compare their tags and say so in one status line under them. A match shows a check and the shared tags in `ink-subtle`. A mismatch shows in `danger`, naming each key and both values ("buy (pistol vs full)"), outlines the clashing chips with `tag-chip-invalid`, and disables the primary action until it's fixed. Don't pre-filter the user into a match silently; tell them what's wrong.
- **Playbook picker:** a dialog with the tag search bar on top and a scrolling list below. Its bar starts with the counterpart's tags as chips (in Versus: the other slot's type, buy and map), and keys that can't change (the slot's side) show as locked chips. Each row shows name, team and tags; rows that wouldn't match the counterpart say which keys differ. Choosing a row closes the dialog.
- **Stored lists (playbooks, sessions):** a 272px side list beside the screen it feeds: title and a "+" (new) button, the tag search bar, the count, then rows grouped under small uppercase labels (Playbooks by map; Sessions by Today, Yesterday, Earlier). The open item has a `surface-3` background and `aria-current`. Only the list scrolls.
  - **Closeable:** a panel-toggle icon button (a framed rectangle with a left column and a chevron) sits in the list header, left of "+". It closes the list to zero width over 250ms with the motion easing, and the screen beside it widens to fill the space; the icon rail stays. While closed, the same icon (chevron pointing out) sits at the start of the screen's header, and on any empty state that has no header, to open it again. The button carries `aria-controls` and `aria-expanded`, the closed list is `visibility: hidden` so nothing inside it takes focus, and reduced motion drops the slide. Each list remembers its open or closed state per user across visits.
  - **Session rows:** "Attack plan vs Defence plan" on top, then map, buy and winner on the left with the time in Geist Mono on the right. An unsaved "New session" row sits at the top while a run is set up or running. Rows can't be opened or deleted while a run is going.
  - **Delete from a row:** a trash icon button at the row's top right, shown on hover or focus (always shown on touch). It opens the delete confirmation and never deletes straight away.
  - **Delete from the open item:** the playbook editor's "⋯" button opens a `dropdown-menu` (Duplicate, Export Markdown, a separator, then "Delete playbook…" in `danger` at the bottom). A saved session has a `button-destructive` Delete in its actions instead.
  - **Delete confirmation:** an `alertdialog` titled "Delete this playbook?" or "Delete this session?" that names the item in a small `surface-1` card (name, map, side or result, team or time), says what's lost and what isn't, and offers Cancel and a `button-destructive` "Delete playbook" / "Delete session". Escape cancels. A playbook's confirmation says how many saved sessions used it and that they keep their own copy; a session's says both playbooks stay as they are. Afterwards a toast confirms it ("Playbook deleted").
  - **After deleting the open item:** a deleted session returns Versus to a fresh draft with the same playbooks. A deleted playbook leaves the editor on an empty state ("No playbook open", with New playbook as the one action).
- **Saved session view:** a saved session is read-only. The header shows "Saved · Today, 14:32", the Change buttons go away, and the actions become `button-destructive` Delete and primary "Run again". The outcome summary shows (it's a finished run), and the trace is fully there, collapsed to decisions.

## AI interaction patterns

- **Messages:** user messages sit in a `chat-message-user` block, right-aligned. AI responses are full-width text with no bubble, rendered as Markdown (headings, lists, tables, `code-block`, `inline-code`).
- **Streaming:** text appears as it arrives. Show a thin blinking caret at the end while streaming. Don't animate word by word or fade text in.
- **Thinking and waiting:** before the first token, show a small "Thinking…" line in `ink-subtle` with a subtle pulse. Never a full-screen spinner.
- **Visible reasoning (trace):** multi-step AI work (like a Versus simulation) shows as a timeline that builds in real time. The step in progress shows "Thinking…" with its reasoning streaming in `ink-subtle`. A finished step shows its decision in `ink` plus a collapsed "Thought for Ns" toggle that expands to the full reasoning, so any decision can be traced. A panel header shows progress ("Working · 3 of 6 decisions", then "Worked for 14s · 6 decisions") and an "Expand all" toggle. The timeline ends with a "Done" node.
- **Summaries come last:** an outcome or summary card appears only after the run finishes, never before or during it. It is a convenience, so it's dismissible and can be reopened.
- **Stop:** while a response streams, the send button turns into a stop button in the same place.
- **Errors:** show an inline error under the failed message in `danger` text with a "Retry" ghost button. Don't drop the user's message.
- **Actions on a response:** copy, retry and feedback icons appear on hover (always visible on touch), in `ink-subtle`.
- **Composer:** grows with its content up to 240px, then scrolls. Enter sends, Shift+Enter adds a new line. The composer keeps focus after sending.
- **Long responses:** the view auto-scrolls while streaming only if the user is already at the bottom; if they scroll up, stop auto-scrolling and show a "Jump to latest" button.

## Motion

- Durations: 120ms for hover and press, 200ms for menus and toasts, 250ms for dialogs and the sidebar.
- Easing: `cubic-bezier(0.2, 0, 0, 1)`.
- Respect `prefers-reduced-motion`: drop movement and keep simple fades.

## Accessibility

- Text contrast is at least 4.5:1. `ink`, `ink-muted`, `ink-subtle`, `danger`, `success` and `warning` all pass on every surface; `ink-tertiary` does not (placeholders and disabled only).
- Text on a filled `primary` or `danger` background uses `on-primary` (dark), never `ink`.
- Everything works with the keyboard, in a logical tab order, with visible focus.
- Streaming responses sit in an `aria-live="polite"` region.
- Touch targets are at least 40px on mobile.

## Implementation (Tailwind + shadcn/ui)

Tokens become CSS variables in `app/globals.css` and map onto shadcn/ui's theme variables:

| shadcn variable | Doctrine token |
|---|---|
| `--background` | `canvas` |
| `--foreground` | `ink` |
| `--card` | `surface-1` |
| `--popover` | `surface-3` |
| `--primary` / `--primary-foreground` | `primary` / `on-primary` |
| `--secondary` | `surface-2` |
| `--muted` / `--muted-foreground` | `surface-1` / `ink-subtle` |
| `--accent` | `surface-2` |
| `--destructive` | `danger` |
| `--border` | `hairline` |
| `--input` | `hairline-strong` |
| `--ring` | `focus-ring` |
| `--radius` | `rounded.md` (6px) |

Use Tailwind classes that map to these variables (`bg-background`, `text-muted-foreground`, `border-border`). Don't use raw hex values or Tailwind's default palette (`bg-zinc-900`, `text-blue-500`) in components.

## Do's and don'ts

**Do**
- Let content carry the page; keep chrome minimal.
- Step up the surface ladder to show hierarchy.
- Keep one primary action per view.

**Don't**
- Add a brand hue, gradients or glows.
- Use shadows on cards.
- Use status colors for decoration.
- Use corners larger than 12px or pill-shaped buttons.
- Put the AI's responses in chat bubbles.

## Open decisions

- **Light mode:** not designed yet. When added, it needs its own token set; the logo becomes black.
- **Charts and data colors:** not defined. Pick a palette when the first chart is needed.
- **Marketing site:** layout patterns (hero, pricing, testimonials) aren't defined yet.
