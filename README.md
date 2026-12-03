# Roleplay Machine — Website

Public launch site for **Roleplay Machine**, a 100% local-first Android BYOK client for instant Situation Roleplay.

Live: https://rm.mranex.com

## What's here

- `index.html` — landing page (EN/VI toggle, features, free Gemini key guide, download links to itch.io)
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Use & BYOK Disclaimer
- `styles.css` — site styles
- `vercel.json` — `cleanUrls` so `/privacy` and `/terms` work without `.html`
- `LAUNCH_KIT_EN.md` — launch kit (Reddit / Discord / itch.io copy). Not deployed — excluded via `.vercelignore`.

## Deploy

Static site on Vercel, project `roleplay-machine-web` (team `mranex`), custom domain `rm.mranex.com`. No build step, no env vars.
