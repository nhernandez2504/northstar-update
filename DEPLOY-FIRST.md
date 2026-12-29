# Deploy Northstar on Vercel — read this first

This zip is flattened on purpose: `package.json` is at the top level.
That is the level Vercel needs to see. Do not put these files inside
another `northstar/` folder in the repo, unless you also set Vercel's
Root Directory to that folder.

## Easiest path (fresh repo)
1. Unzip this file.
2. In GitHub, create a new empty repo (no README).
3. Upload the *contents* of the unzipped folder — so the repo's top
   level shows `package.json`, `index.html`, `src/`, `public/`.
   Uploading via GitHub's web page can drop nested folders; if `src/`
   does not appear in the repo with `App.tsx` inside it, stop — that
   upload is incomplete and the build will fail.
4. In Vercel: Add New → Project → import that repo.
   Framework Preset: Vite. Root Directory: leave as `./`.
   Build Command: `npm run build`. Output Directory: `dist`.
   (vercel.json in this zip already sets those.)
5. Deploy. No environment variables are needed for the first deploy —
   without Supabase keys it runs in local demo mode, which proves the
   deploy works. Add VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY later,
   then redeploy.

## Two things not to do
- Do not delete `src/App.tsx` — right now that one file is most of
  the app. Deleting it guarantees a failed build.
- Do not upload the zip itself to GitHub; upload the unzipped contents.

Verified Dec 23, 2026: `npm run build` passes cleanly on this exact
code (TypeScript + Vite + PWA service worker all build). So if Vercel
fails again, it is the upload shape or a missing file, not the app —
send Alex the build log's first red line and he can pinpoint it.
