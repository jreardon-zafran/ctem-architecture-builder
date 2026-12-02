# CTEM Architecture Builder

A single-page tool for drawing a customer's security technologies across the seven CTEM phases (Discovery, Detection / Scanning, Prioritization, Validation / Mitigation Controls, Communication, Remediation / Patching, Reporting) and showing how each one connects to Zafran.

- Drag tiles between phase lanes, draw directional arrows, and label each tile with the Zafran capabilities in use.
- Each catalog technology carries its Zafran integration guide links, a Collector flag, and the data it sends or receives.
- Export the diagram as PNG or SVG, save and load layouts as JSON, and download the guide links as a web page, Markdown or CSV to send to a customer.
- A logo library keeps logos you upload for future diagrams.

Everything runs in the browser. There is no server, no build step and no tracking. Layouts and the logo library are stored in the visitor's own browser (localStorage), so nothing a visitor enters leaves their machine.

## Publish with GitHub Pages

1. Create a public repository, for example `ctem-architecture-builder`. (A repository named `<your-username>.github.io` is served at the root of your personal page.)
2. Add `index.html` and `.nojekyll` from this folder, plus this README.
3. In the repository, open Settings > Pages, choose "Deploy from a branch", select `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository>/`.

## Notes

- Zafran guide links come from a snapshot of the Zafran help center taken 2 Dec 2026. Guide titles and article ids can change, so re-check before relying on them.
- Vendor logos come from the open Simple Icons and gilbarbara/logos collections (both CC0). Logos are trademarks of their owners. Where only the company mark was available, the tile says it is a vendor logo.
- The page loads IBM Plex fonts from Google Fonts and falls back to system fonts if they cannot load.
- This repository has no license yet. Add the one you want before sharing widely.
