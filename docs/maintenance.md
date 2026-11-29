# Maintaining the website

The initial site uses plain HTML, CSS and JavaScript, with no build dependency. This is intentional for a small portfolio: it works on any static host and is easy to edit. It can be migrated to Next.js when advanced tools require it.

## Preview locally
Run `python -m http.server 8000` from the repository root and open http://localhost:8000.

## Update content
Edit content.js. Add an object to work (unique id, title, category, description, visual, context, overview, methods, tools, note). Add corresponding desktop and mobile SVGs in assets, or extend artwork() for photos. The selected-work grid and individual case-study URLs use the same data. Projects and publications accept title, description and an optional url. Add approved public CV to assets and set cv to its path. Set verified LinkedIn and professional email only when ready to publish. Do not upload confidential work or private data to this public repository.

## Hosting
Import this repository into Vercel with framework preset Other, no build command, root output. No deployment has been initiated here.

## Design notes
The desktop Figma introduction and Projects wording are used at all viewport sizes. The mobile-only Publications section is retained across sizes as a separate section so the navigation works. The six original Figma SVG exports are retained unmodified. Buttons display CV details until a real CV is supplied. Case studies are draft high-level summaries for review, not published research.
