# I. COHEN & PARTNERS – Onboarding (GitHub Pages)

## How to publish (3 steps)
1. Create a new GitHub repo (public is fine) – e.g. `onboarding`.
2. Upload *all files* from this folder (index.html, .nojekyll, README.md).
3. Open **Settings → Pages** → Source: `Deploy from a branch` → Branch: `main` / Folder: `/ (root)` → **Save**.

After ~1 minute your site will be live at:
`https://<your-username>.github.io/onboarding/`

> If you instead name the repo **<your-username>.github.io**,
> your site will be live at the root: `https://<your-username>.github.io/`

### Notes
- GitHub Pages sites are **public** (there is no built-in password). If you need private access, use Netlify with Basic-Auth or Cloudflare Access in front of Pages.
- To send data to your system, edit `WEBHOOK_URL` inside `index.html` to your real endpoint (Zapier/Make/server).