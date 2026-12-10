# Spatial nav prototype

A clickable blockout prototype of a spatial navigation model for an app shell:

- **X** goes deeper: opening a row pushes the next screen in from the right and the breadcrumb grows to the right. Going back, by one step or a breadcrumb jump, pushes in from the left.
- **Y** is the left nav: picking a section pushes the new screen in from above or below, depending on where the item sits in the nav, instead of panning past the sections in between.
- **Z** is layers. Z 0 is the screens. Z 1 is the left nav, a translucent glass panel that floats above the screens, so they show through it as they move; at rest, tables stop at its edge. It fades in and out like the app menu. The nav button in the top bar docks or dismisses it; while it is dismissed, hovering that button or the left edge of the window peeks it over the screen without pushing the content, as in desktop Claude. Z 2 is the top layer: confirm dialogs, error states, modals and the search panel, always over a scrim, while X and Y hold and the rest of the interface (top bar and screens) sinks back by `--z-push`, 1.2%.
- **Undo**: every confirmed action can be undone. For 6 seconds the toast offers Undo (or ⌘Z / Ctrl+Z), which reverts it with no confirm; the toast waits while the pointer or focus is on it. After that, the record's action button has turned into its reverse (Freeze card → Unfreeze card, Delete → Restore, Pause → Resume, Escalate → Return to alerts), which opens its own confirm. Error dialogs have no undo.
- **Search** finds apps, sections, records and actions. On Home it is a bar with results inline on the page; everywhere else the top-bar field or ⌘K / Ctrl+K opens a panel over the scrim. Picking a result is one move: a single push inside the app, or a single plane change into another app that lands on the result. An action result lands on its record and opens its confirm.
- **Case Management** is its own app, right after Home in the app menu, and the Assigned cases card on Home opens it. It is one list of cases with no left nav; opening a case goes deeper on X. Sanctions no longer has a Cases section: escalating an alert opens a case in Case Management.
- Where there is no left nav, hovering, focusing or tapping the nav button shows a tooltip saying so.
- In a program's left nav, the program box shows the program and a circular-arrows switch icon at its far right, which goes back to the program list. Hovering or focusing the icon shows "Switch program" in a tooltip, and screen readers hear the same name. Phones still show no switch.
- **Programs left nav**: Records are Accounts, Applications, Card, Entities and Events. Accounts is a group: its header only opens and closes it (transitions.dev Accordion), and inside it, indented on a guide line, are Accounts, Account Numbers, Balances and Transactions. The group starts closed and opens by itself when you land on one of those four, whether by the nav, the arrow keys, an Overview tile, search or a notification. Closed with the current section inside, its header shows the current state. On phones the four sit inline in the nav strip.
- **Notifications**: the bell in the top bar shows the unread count. Hovering it peeks a glass panel on the right, the mirror of the left nav (same glass, same fade and timing), floating over the screen without pushing it. Clicking the bell keeps the panel open until the bell is clicked again, a click lands outside the panel, or Esc. Each notification (sample items: a case assigned, an alert to review, a wire waiting for approval, an API key rotation, a sweep that ran) opens its record in one move, like a search result, and is marked read. ↑ ↓ move through the list.
- Notifications live only in the page: reloading brings back the unread items and the count.
- **Help**: hovering or focusing the help icon shows "Get help" in a tooltip. Clicking it opens a small help card with placeholder links (Getting started, Keyboard shortcuts, Contact support); Esc, a click elsewhere or a second click closes it.
- The bell and help icons are hidden on phones, like the other top-bar icons.
- The **grid button** opens the app menu; each app is its own plane with its own left nav and map. My Profile is not in the app menu: the avatar in the top bar opens it (with a blue ring while you are there), and search still finds it. The prototype opens on Home. Home, Case Management, My Profile and the Programs list have no left nav.

Light mode in the shell colours of the design file, with Inter standing in for Lead Sans. One self-contained `index.html`, no build step. All screens are blockouts and all data is sample data. The Liquidity and Sanctions left navs are placeholders.

Keys: ⌘K or Ctrl+K search, ↑ ↓ left nav, → open, ← back, Esc closes a Z dialog, the notifications panel or the help card, ⌘Z or Ctrl+Z undoes the last confirm while its toast shows, M toggles the map.

The map card (X, Y and Z position, layers and keys) is hidden at start; the Map button in the top bar shows it.

**Loading** is off at start. The Loading switch at the bottom of the map card turns it on, and the length control next to it sets each load to 0.6 s, 1.2 s (the default) or 2 s. While it is on:

- Every screen move (X, Y, back, a search jump) and every app switch loads. The title shows at once, skeleton rows shaped from the screen's own layout stand in for the content, and then the content cross-fades in.
- Typing in search shows the loader in the results list until the results arrive. Enter while it is still loading takes the first result.
- After Confirm, the confirm button shows the loader until the action completes, then the dialog closes. Cancel and Esc wait until then.

The Map button is hidden on phones, so there the card, and the switch, open only with the M key.

Motion: the push uses `--push-dur` 300 ms, `--push-distance` 40 px, `--push-drift` 16 px and `--push-ease` cubic-bezier(0.22, 1, 0.36, 1), tuned in a separate test page. Switching apps and the left nav (show, dismiss, peek, and the screen making room) use the same timing and curve. The grid icon swap, the dialog close, the tooltips (transitions.dev Tooltip open/close, opening below their button because both sit near the top), and the loading pieces (Matrix dot loader in its scan variant with all 16 dots at the shipped 2 px, 14 px across, Skeleton loader and reveal, the Toggle on the card, and the Accordion for the Accounts group, at its shipped 250 ms) come from transitions.dev with their own tokens; everything else eases in and out. Dialogs and the search panel open at full size and fade in with the scrim over 250 ms while the screen behind sinks back; they close with the transitions.dev modal's 150 ms shrink and fade.
