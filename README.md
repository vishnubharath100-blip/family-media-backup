# Family Media Backup website

This is a static, mobile-friendly website containing:
- `index.html` — app information / primary access page
- `privacy.html` — public privacy policy
- `assets/style.css` — shared styling

## Publish free with GitHub Pages

1. Sign in to GitHub and create a **public** repository, for example `family-media-backup`.
2. Upload the contents of this folder to the repository root (not the containing folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish. The website URL will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/family-media-backup/`

Use that URL as the **Primary access URL** in the YouTube API audit form.
Use the same URL followed by `privacy.html` as the **Privacy policy URL**:
`https://YOUR-GITHUB-USERNAME.github.io/family-media-backup/privacy.html`

GitHub Pages provides HTTPS.

## Important before submitting to Google

The privacy policy is a carefully scoped draft based on the app's intended functionality, not a verified audit of the current source code. Confirm the actual app behaviour before submitting. In particular, check:
- Android media permissions and selected-folder access
- Exact Google OAuth scopes and YouTube API data accessed
- Whether Gemini requests include only descriptive metadata or media content
- Local database, logs, crash reporting, analytics, and retention
- Whether any data is transmitted to any other service

Update the policy if the implementation differs. Do not claim the app is publicly downloadable; the current site accurately says it is a private-use project and does not offer a download.
