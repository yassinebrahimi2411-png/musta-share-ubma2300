# Musta-SHARE on Vercel (public site + live AI)

## Deploy (GitHub + Vercel)
1. Create an EMPTY GitHub repository, or clear the old one (delete the old `server.js` and every old file).
2. Unzip this archive and upload everything so that `vercel.json`, `public/` and `api/` are at the TOP of the repository (not inside another folder).
3. In Vercel: Add New -> Project -> import the repository.
   Framework Preset: **Other**. Leave Build Command, Output Directory and Install Command empty (they come from `vercel.json`). Click Deploy.
4. Project -> Settings -> Environment Variables: add `ANTHROPIC_API_KEY` (see `.env.example`), then Deployments -> Redeploy.

## Check it works
- `https://YOUR-APP.vercel.app/`  -> the "Login as" screen
- `https://YOUR-APP.vercel.app/#/menu`  -> share THIS link to skip the first screen
- `https://YOUR-APP.vercel.app/api/chat`  -> `{"ok":true}` when the key is set (then the chat shows LIVE AI)

## Good to know
- The admin dashboard (CMS) does not run on Vercel; it needs the Node server with a disk. The ADMIN button explains this. Use the full project (`cms-server.js`) on your computer or a VPS for admin work.
- Visitors' progress in "Know your Project" is stored in their own browser.
- Set a monthly spend limit on your Anthropic key.

## Troubleshooting
- `500 FUNCTION_INVOCATION_FAILED` on `/`: an old `server.js` is still in the repository. Delete it, make sure `vercel.json` is committed, redeploy.
- `404` on `/`: `public/index.html` is not at the top level. Move the files up one folder.
- No LIVE AI badge: the key is missing or you did not redeploy after adding it. Open `/api/chat`; it must show `"ok":true`.
