# UI Charter

## Purpose

Solaris UI is a command interface for a grand-strategy simulation. It should feel calm, legible, and diagnostic rather than decorative. The player must always be able to answer what is happening, why it matters, and what action is available next.

Primary UI inspirations are *X4: Foundations* and *Stellaris*: dense strategic information, direct command surfaces, clear map-to-panel relationships, and readable operational controls. Solaris should learn from their strengths without cloning their layouts, iconography, terminology, or visual identity.

## Visual System

| Token | Rule |
|---|---|
| Title font | Orbitron, used only for the game title, major mode names, and rare high-level labels |
| UI font | Titillium Web, used for controls, panels, tables, alerts, and diagnostics |
| Corners | 8 px maximum for panels, buttons, rows, and modal surfaces |
| Primary surface | dark translucent command panels over map or scene content |
| Accent | cool cyan for focus/selection, green for ready/success, amber for loading/warnings, red for errors |
| Motion | subtle and functional only; no ornamental movement that competes with map reading |

Do not build marketing-style hero layouts for in-game UI. The first screen may use cinematic background art, but every functional surface should share the same command-interface language as dashboards.

## Layout Rules

- Prefer full-width bands, anchored command panels, rows, tables, tabs, and segmented controls over decorative cards.
- Avoid cards inside cards.
- Keep fixed-format controls stable with explicit dimensions, grid tracks, or min/max constraints.
- Keep text inside controls readable at all supported window sizes; no viewport-scaled type.
- Use color plus text, icons, labels, or shape. Critical state must never depend on color alone.

## Interaction Rules

- All UI must support mouse and keyboard focus.
- Focus states use a visible cyan outline or border and must not shift layout.
- Disabled actions remain visible when they teach the player what is unavailable, but they must explain the missing backend, prerequisite, or state.
- Empty states should be polished and factual: what is absent, why it is absent, and what action remains valid.
- Settings without persistence are session-only and must not imply saved preferences.
- Destructive or session-ending actions use a shared confirmation dialog. Default focus goes to Cancel, and native commands are sent only after explicit confirmation.
- Modal surfaces use the shared web UI classes and controller in `assets/web/ui.css` and `assets/web/ui.js`; individual pages provide only copy, IDs, and the confirmed action.

## State Language

| State | Meaning | Visual treatment |
|---|---|---|
| ready | available and stable | green or neutral status pill |
| selected | current mode or panel | cyan border/accent surface |
| loading | work in progress | amber status, controls protected from duplicate action |
| unavailable | backend or prerequisite missing | dimmed row with direct reason |
| error | action failed | red status with concise failure cause |

## Main Menu Contract

The main menu is the first command surface. It uses `assets/graphics/mainmenu.jpg`, Orbitron for `SOLARIS`, Titillium Web for all controls, and `assets/sounds/mainmenu.ogg` as menu-only music. New Game launches the current prototype scene. Continue, Load, persistent Settings, and save-dependent flows show empty or read-only states until their backends exist. The main menu may expose explicit shortcut badges and Up/Down navigation for the primary menu list. Its detail pane should keep a stable shell and row rhythm while changing content to match the focused menu item.
