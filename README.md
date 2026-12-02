# StudySonic — GitHub Pages website

This repository contains the complete static website for StudySonic. Upload every file in this folder to the **root** of the GitHub repository. Then enable **Settings → Pages → Deploy from a branch → main → /(root)**.

## Releases
- `index.html` is the direct version hub (there is no intermediate launcher or universal-code gate).
- V0.1–V1 use `v1.html`–`v10.html`.
- V1.1–V1.9 use `v11.html`–`v19.html`.
- V2 uses `v20.html` and includes Toetsenwijzer.
- Older versions marked BUGGED remain launchable for archive/testing purposes.

## Access control
The public Supabase URL and publishable key are used by the browser. The service-role key must **never** be placed in this repository. Personal one-time codes unlock newer versions on the redeeming browser/device. The universal access-code system is removed.

## Supabase is separate
Database SQL, Edge Function source, and secrets are managed in Supabase and are deliberately not included in this website ZIP. See `SUPABASE_SETUP.md` for the backend checklist.

## Local storage and backups
Study sets use IndexedDB. Mindmaps, appearance preferences, and Toetsenwijzers use browser local storage. Use the complete study package export in Toetsenwijzer to back up Toetsenwijzers, mindmaps, and study sets together. Keep a separate backup before clearing Safari website data.

## Admin Hub
On V2, the Admin Hub sidebar link is injected only after the signed-in session is accepted by the protected `manage-version-settings` Edge Function. The `admin.html` page still performs its own authorization check; hiding the link is not the security boundary.

## Admin code manager backend update
To enable persistent code text and per-code activate/deactivate/delete, run `SUPABASE_CODE_MANAGER_SETUP.sql` in the Supabase SQL Editor, then replace the `manage-access-codes` Edge Function with `manage-access-codes.ts` and deploy it. Keep JWT verification ON. The function checks `ADMIN_USER_ID` on the server and uses the service-role secret only in the Edge Function environment. Never put that secret in GitHub.
