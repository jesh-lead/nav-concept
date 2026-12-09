# Spatial nav prototype

A clickable blockout prototype of a spatial navigation model for an app shell:

- **X** goes deeper: opening a row pushes the next screen in from the right and the breadcrumb grows to the right. Going back, by one step or a breadcrumb jump, pushes in from the left.
- **Y** is the left nav: picking a section pushes the new screen in from above or below, depending on where the item sits in the nav, instead of panning past the sections in between.
- **Z** is layers. Z 0 is the screens. Z 1 is the left nav, a translucent glass panel that floats above the screens, so they show through it as they move; at rest, tables stop at its edge. It fades in and out like the app menu. The nav button in the top bar docks or dismisses it; while it is dismissed, hovering that button or the left edge of the window peeks it over the screen without pushing the content, as in desktop Claude. Z 2 is the top layer: confirm dialogs, error states, modals and the search panel, always over a scrim, while X and Y hold and the rest of the interface (top bar and screens) sinks back by `--z-push`, 1.2%.
- **Undo**: every confirmed action can be undone. For 6 seconds the toast offers Undo (or ⌘Z / Ctrl+Z), which reverts it with no confirm; the toast waits while the pointer or focus is on it. After that, the record's action button has turned into its reverse (Freeze card → Unfreeze card, Delete → Restore, Pause → Resume, Escalate → Return to alerts), which opens its own confirm. Error dialogs have no undo.
- **Search** finds apps, sections, records and actions. On Home it is a bar with results inline on the page; everywhere else the top-bar field or ⌘K / Ctrl+K opens a panel over the scrim. Picking a result is one move: a single push inside the app, or a single plane change into another app that lands on the result. An action result lands on its record and opens its confirm.
- **Case Management** is its own app, right after Home in the app menu, and the Assigned cases card on Home opens it. It is one list of cases with no left nav; opening a case goes deeper on X. Sanctions no longer has a Cases section: escalating an alert opens a case in Case Management.
- Where there is no left nav, hovering, focusing or tapping the nav button shows a tooltip saying so.
- The **grid button** opens the app menu; each app is its own plane with its own left nav and map. The prototype opens on Home. Home, Case Management, My Profile and the Programs list have no left nav.

Light mode in the shell colours of the design file, with Inter standing in for Lead Sans. One self-contained `index.html`, no build step. All screens are blockouts and all data is sample data. The Liquidity and Sanctions left navs are placeholders.

Keys: ⌘K or Ctrl+K search, ↑ ↓ left nav, → open, ← back, Esc closes a Z dialog, ⌘Z or Ctrl+Z undoes the last confirm while its toast shows, M toggles the map.

The map card (X, Y and Z position, layers and keys) is hidden at start; the Map button in the top bar shows it.

Motion: the push uses `--push-dur` 300 ms, `--push-distance` 40 px, `--push-drift` 16 px and `--push-ease` cubic-bezier(0.22, 1, 0.36, 1), tuned in a separate test page. Switching apps and the left nav (show, dismiss, peek, and the screen making room) use the same timing and curve. The grid icon swap and the dialog open and close come from transitions.dev; everything else eases in and out.
