# Spatial nav prototype

A clickable blockout prototype of a spatial navigation model for an app shell:

- **X** goes deeper: opening a row slides right and the breadcrumb grows to the right.
- **Y** is the left nav: picking a section slides the screens up or down.
- **Z** is layers. Z 0 is the screens. Z 1 is the left nav, a translucent glass panel that floats above the screens, so they show through it as they move. Z 2 is the top layer: confirm dialogs, error states and modals, always over a scrim, while X and Y hold.
- The **grid button** opens the app menu; each app is its own plane with its own left nav and map. The Programs list and Home have no left nav.

Light mode in the shell colours of the design file, with Inter standing in for Lead Sans. One self-contained `index.html`, no build step. All screens are blockouts and all data is sample data. The Liquidity and Sanctions left navs are placeholders.

Keys: ↑ ↓ left nav, → open, ← back, Esc closes a Z dialog, M toggles the map.
