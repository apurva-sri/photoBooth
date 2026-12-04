# Faraway Photobooth
Static site, no server. Deploy: push these files to a GitHub repo root, then Settings → Pages → Deploy from branch `main` / root.
Files: index.html, config.js (TURN key), sw.js, manifest.webmanifest, icon-192.png, icon-512.png.
TURN (recommended for international pairs): get a free key at https://metered.ca/tools/openrelay/ and paste it into config.js.
After editing index.html, bump `V` in sw.js (e.g. pb-v2) so returning visitors get the update.
