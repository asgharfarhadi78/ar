# Hosein Test Project
This project contains a web-based showcase featuring 3D models, videos, and interactive targets.

## Project Structure
- `index.html`: Main entrance page (AR viewer).
- `admin.html`: Admin control panel — add/edit targets, images, videos, and 3D models.
- `models/`: 3D models in GLB format.
- `videos/`: Product demonstration videos.
- `targets/`: Image targets and the compiled `targets.mind` recognition file.
- `server/`: Node.js/Express backend — serves the app and handles uploads + server-side image-target compilation.
- `serve.ps1` / `serve-https.ps1`: legacy PowerShell static server, kept for reference — superseded by `server/`.

## Running locally
Requires [Node.js](https://nodejs.org/) (LTS).

```bash
cd server
npm install
node server.js
```

The server starts on both HTTP and HTTPS:
- Viewer: http://localhost:8080/
- Admin panel: http://localhost:8080/admin.html
- HTTPS (for phone access): https://localhost:8443/

Adding or editing a target in the admin panel now recompiles `targets.mind` **on the server** (via a headless
Chromium instance, since MindAR's compiler is browser-only) instead of in the admin's own browser tab — this
keeps the admin panel responsive as the number of targets grows into the hundreds.

## Opening it on a phone
Mobile browsers only allow camera access (`getUserMedia`) over HTTPS or `localhost` — a plain `http://<LAN-IP>`
won't work. On startup the server prints a `Phone:` line with a `https://<your-LAN-IP>:8443/` URL — connect your
phone to the **same Wi-Fi network** as this computer and open that URL. The certificate is self-signed, so the
browser will show a warning ("connection not private" / "your connection isn't private") — tap through it
(usually "Advanced" → "Proceed") the first time; this is expected for a local self-hosted server.

