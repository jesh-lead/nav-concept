# Spatial nav prototype

A clickable prototype of a spatial navigation model for an app shell:

- **X** goes deeper: opening a row slides right and the breadcrumb grows to the right.
- **Y** is the left nav: picking a section slides up or down.
- **Z** is urgent confirm, deny and delete dialogs, which rise on top while X and Y hold.
- The **dial pad** switches apps; each app is its own plane.

One self-contained `index.html`, no build step. All screens and data are placeholders.

Keys: ↑ ↓ left nav, → open, ← back, Esc closes a Z dialog, M toggles the map.
