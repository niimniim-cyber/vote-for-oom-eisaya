# Vote for Oom Eisaya

A fan-made voting hub for Oom Eisaya (อุ้ม อิษยา), in Thai and English. It links to every award vote she's nominated in, plus the collab vote projects with other fandoms.

- `index.html` is the whole site in one file, with all photos built in
- `vercel.json` holds the Vercel settings (clean URLs)

Deploy: import this repo at vercel.com. No build step is needed, and the framework preset is "Other".

## Workflow
- `main` is the public site (https://vote-for-oom-eisaya.vercel.app). Vercel deploys every push to it.
- Drafts go on their own branch, and Vercel gives each one a private preview link to review before merging.
