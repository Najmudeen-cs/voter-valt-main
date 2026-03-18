# Deploy VoterVault to Vercel (Manual Static Deploy)

## 1) Required files
- `index.html` (your app)
- `vercel.json` (static config)

## 2) Vercel project setup (one-time)
1. Install Vercel CLI (optional):
   - `npm i -g vercel`
2. In your project folder:
   - `cd "c:\Users\HP\Downloads\vote folder"`
3. Initialize deploy:
   - `vercel` (follow prompts)
4. For quick redeploy:
   - `vercel --prod`

## 3) Why 404 happens and fix
- 404 often happens if Vercel doesn’t detect a static root or if your project’s root is wrong.
- With this `vercel.json`, Vercel forces static build and fallback to `index.html`.

## 4) Confirm working
- After deploy, open the Vercel URL.
- If you still see 404, confirm you deployed the folder containing `index.html` and `vercel.json`.

## 5) Optional: Deploy from GitHub
1. Push this repo to GitHub.
2. In Vercel dashboard, import project.
3. Set root directory to the folder containing `index.html` (if not repo root).
4. Redeploy.
