# Hokie Matcha — Mailspring theme

Matcha-style layout in Chicago Maroon (#861F41), Burnt Orange (#E5751F) and Hokie Stone gray.

![Hokie Matcha](screenshot/hokie-matcha.png)

## Install
1. Clone the repo:
   ```
   git clone https://github.com/<your-username>/hokie-matcha-mailspring-theme.git
   ```
2. Install and select the theme:
   - **Mailspring 2.x:** Preferences → Appearance → install the `hokie-matcha-mailspring-theme` folder, then choose Hokie Matcha under Theme.
   - **Mailspring 1.x:** Edit → Install Theme… and choose the folder, then Edit → Change Theme… → Hokie Matcha.

Installed copy lives in `~/.config/Mailspring/packages/hokie-matcha-mailspring-theme` (Snap: `~/snap/mailspring/common/packages/hokie-matcha-mailspring-theme`).

## License
MIT. See LICENSE.md.

## Editing
- Colors: `styles/ui-variables.less`
- Component overrides: `styles/index.less`
- Reload after edits: Mailspring 2.x reloads the active theme automatically when files change on disk. On 1.x, switch to another theme and back.
