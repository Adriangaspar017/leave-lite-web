
# Leave Lite — Netlify-ready PWA (Free Leave Filing App)

A lightweight, **no-backend** leave filing web app you can deploy on Netlify in minutes. Works offline with a Service Worker and is installable as a PWA.

## Features
- Employee filing; PIN-protected Manager approvals
- Policy checks: entitlement, carry-over, weekends, blackout dates
- Requests table: search, filter, CSV export
- Calendar view and .ICS export for approved leaves
- Backup/Restore (JSON)
- Offline-capable and installable (PWA)

## Deploy to Netlify (2 minutes)
1. Go to **https://app.netlify.com** → **Add new site → Deploy manually**.
2. Drag-and-drop the entire **`leave-lite-web/` folder**.
3. Wait for deploy → you’ll get a URL like `https://leave-lite-xyz.netlify.app`.
4. Open the site, set your Manager PIN in **Settings → Roles**, and you’re ready.

### Optional: Custom domain
- In Netlify, open your site → **Domain settings** → Add domain (e.g., `leave.yourcompany.com`).
- Follow DNS instructions (typically create a `CNAME` pointing to Netlify).

## Local testing
Open `index.html` directly, or use a simple local server (PWA works better with HTTP/HTTPS):
- Python: `python -m http.server` (then browse to `http://localhost:8000`).

## Notes
- Data is stored in browser **LocalStorage** (per device). Use **Backup** to move across devices.
- Attachments are stored base64; keep them small and non-confidential.
- For multi-user shared data, add a backend (Firebase, Supabase, or Google Apps Script).

## License
MIT — use, modify, and distribute freely.
