# BelievHER Home & Style

## Purpose

This repository contains the website for BelievHER Home & Style. The current site establishes the homepage structure for the business's curated secondhand apparel, home décor, distinctive furnishings, personal curation and styling, and selected-item donations.

## Current technology

- HTML
- CSS
- Vanilla JavaScript

The project currently has no framework, npm dependency, or build system.

## Open the site locally with VS Code Live Preview

1. Open this repository folder in Visual Studio Code.
2. Install Microsoft's **Live Preview** extension if it is not already available.
3. Open `index.html`.
4. Select **Show Preview** from the editor context menu or use the Live Preview button in VS Code.
5. Confirm the homepage loads and test it at both desktop and mobile widths.

## File structure

```text
BelievherHomeandStyle/
├── assets/
│   └── images/
│       ├── Believher_Home_BG.png
│       └── Believher_logo.png
├── docs/
│   ├── brand.md
│   ├── content-plan.md
│   ├── decisions.md
│   ├── design-system.md
│   ├── development-rules.md
│   └── roadmap.md
├── scripts/
│   └── main.js
├── styles/
│   └── main.css
├── CHANGELOG.md
├── index.html
└── README.md
```

## Add images

1. Add an approved image file to `assets/images/`.
2. Use a clear, stable filename and preserve the correct file extension.
3. Reference it from HTML with a path such as `assets/images/example.png`, or from `styles/main.css` with a path such as `../assets/images/example.png`.
4. Add useful alternative text when an HTML image conveys information.
5. Do not replace an approved image file without confirmation.

## Commit through GitHub Desktop

1. Open this repository in GitHub Desktop.
2. Review the changed-file list and the diff for each file.
3. Confirm that only files related to the focused change are included.
4. Enter a clear summary describing the change.
5. Select **Commit to current branch**.
6. Push the commit when it is ready to be shared on GitHub.

## Current status

The site structure is complete. Styling and content refinement are pending Erin's review and direction.

Erin should not need to edit code directly over the long term. A future phase will provide a simple content-file workflow or CMS/editor interface so Erin can manage text, images, inventory, prices, and links without editing site code.

