# Deepstack Bounty Calculator — iPhone install package

This is a free, installable Progressive Web App (PWA). It works in Safari on iPhone once hosted over HTTPS.

## Install on iPhone
1. Publish the contents of this folder to a free static HTTPS host (GitHub Pages is one option).
2. Open the published website in **Safari** on your iPhone.
3. Tap **Share** → **Add to Home Screen** → **Add**.
4. Launch Deepstack Bounty from the new Home Screen icon. After the first load, the app can work offline.

## Free hosting with GitHub Pages
1. Sign in or create a free account at https://github.com.
2. Create a new public repository, for example `deepstack-bounty`.
3. Upload all files from this folder to the repository's root.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the published HTTPS address in iPhone Safari and follow the install steps above.

## Calculation rules copied from the supplied workbook
- Total collected = buy-in × player count.
- Year-end fund = $20 × player count (editable in the app).
- Net amount for the pools = (buy-in − year-end contribution per player) × players.
- Prize pool = net amount × 60%.
- Bounty pool = net amount × 40%.
- The workbook has ten bounty tiers with shares 35%, 20%, 12%, 9%, 7%, 5%, 3%, 3%, 3%, 3%.
- Tiers 2–10 are rounded to the nearest $10 by default. Tier 1 is the remaining bounty pool after the other nine tiers.
- Each tier has a quantity field. As in the workbook, the total bounty amount sums the ten per-bounty tier amounts; quantities are displayed separately.

The app stores settings on the device using browser local storage. It does not send tournament data to a server.
