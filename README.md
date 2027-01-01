# CyberSecurity Lab — frontend-only awareness demo

## Files
- `admin.html`: creates visitor URLs and displays reports stored in the same browser profile.
- `visitor.html`: displays browser/device characteristics, offers an optional location prompt, and optional user-started camera capture/recording.

## Deploy
1. Upload both HTML files to the same folder on a static HTTPS host (GitHub Pages, Netlify, etc.).
2. Open `admin.html`.
3. Generate a visitor link and open it on your test phone.
4. Device facts are displayed on the visitor page. Camera and location are only accessed after the visitor presses the relevant button and grants browser permission.

## Critical limitation
There is no backend, database, or third-party data service. A report stored in the visitor's localStorage cannot be viewed by the admin on another device. The admin page only shows reports in its own browser profile. To receive remote reports, a backend or an explicitly configured data service is required.

## Privacy and safety
- No passwords or payment details are requested, read, stored, or transmitted.
- No camera or microphone starts automatically.
- Camera capture/recording is user-initiated and stays in the visitor's browser; the visitor can download their own media.
- Location is requested only after a button press.
- Device/browser fields are estimates, not reliable proof of device identity.
- Use only with informed participants and on devices you own or are authorized to test.
