# Care Air – staff attendance

Static front end for staff check-in/out. Data is stored by a Google Apps Script web app (Google Sheet backend).

## Files
- `index.html` – employee check-in page and admin panel (`#admin`)
- `config.js` – `window.API_URL`, the Apps Script web app URL (ends with `/exec`)
- `qrcode.js` – QR code generator library
- `robots.txt` – asks search engines not to index this site (the page also has `noindex`)

## How it works
- Office staff scan a QR code that rotates every minute; on-site staff use a daily link.
- Each employee ID is bound to one phone. Admins can reset it from the admin panel.
- The admin panel is protected by a PIN checked by the Apps Script, so keep the PIN long and private.

## Deploy
Static hosting, e.g. GitHub Pages. After redeploying the Apps Script, update `API_URL` in `config.js`.

The public website is a separate repository: Care-Air.
