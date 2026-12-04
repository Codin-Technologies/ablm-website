# ABLM Tanzania website

Static site using Tailwind CSS (CDN) and plain JavaScript. No build step.

## Structure
- `index.html` – page layout and section headings
- `css/styles.css` – colour tokens (light/dark) and base styles
- `js/tailwind.config.js` – Tailwind colours and fonts
- `js/main.js` – content data (stats, objectives, activities, fees, chapters, partners)

## Run locally
1. Open the folder in VS Code.
2. Install the **Live Server** extension, right-click `index.html`, choose *Open with Live Server*.
   (Or run `npx serve .` in the folder.)

An internet connection is needed because Tailwind loads from `cdn.tailwindcss.com`.

## Editing tips
- Change brand colours in `css/styles.css` (`:root` variables).
- Change text, targets and fees in `js/main.js`.
- Add the contact/application form in the `#join` section of `index.html`.

## Production note
The Tailwind CDN script is intended for prototyping. For a production site, move to the Tailwind CLI or Next.js (can be done on request).

## Logo
Header and footer use an inline SVG symbol (`#ablm-logo`) in `index.html` so the logo follows light/dark mode. Standalone logo files are in `assets/`.
