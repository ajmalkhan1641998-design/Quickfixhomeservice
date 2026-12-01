# QuickFix Home Services — starter project

A bilingual (English/Tamil), mobile-first website prototype for:
- Customer service booking
- Technician registration
- Admin dashboard (booking status, technician approval, commission entry)
- CSV export
- Installable Progressive Web App (PWA) shell

## Important limitation — demo, not production
This version stores data in the browser's `localStorage` on the current device only. Customer bookings submitted on one phone will NOT automatically appear on the admin's phone or another technician's device. The admin PIN is visible in browser JavaScript and is NOT secure. Do not publish this as a live commercial booking system or collect sensitive identity/bank details yet.

For a real multi-user service, connect a backend such as Firebase (Authentication + Firestore + security rules) or Supabase. Admin access must be server-authenticated; technician/customer records must be protected by role-based access rules. Add consent/privacy notice, secure phone verification, payment reconciliation, cancellation/refund policy, technician agreement, and customer support process before launch.

## Run on a computer
1. Unzip the project.
2. Open a terminal in this folder.
3. Run a local web server (Python 3):
   `python -m http.server 8000`
4. Open `http://localhost:8000` in your browser.

Service worker/PWA installation requires HTTPS or localhost.

## Test on iPhone
1. Put the project on a hosting service that provides HTTPS (for example, a static site host).
2. Open the HTTPS website in Safari on iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Launch QuickFix from the Home Screen.

You can also test a local preview using a development server on your computer and open the computer's local network address from the iPhone, provided both are on the same Wi-Fi. PWA installation/service worker behavior is best tested on HTTPS.

## Install on Android
1. Open the hosted HTTPS site in Chrome.
2. Tap the browser menu → Install app / Add to Home screen.
3. Confirm installation.

This creates an installable PWA, not a Play Store APK. For a Play Store Android app, package the web app with Capacitor or build a native app after backend integration.

## Demo admin
- Open Admin.
- Demo PIN: `1234`.
- Change `ADMIN_PIN` in `app.js` for private local testing only. This does not make it secure.

## Files
- `index.html` — page structure and forms
- `styles.css` — responsive styling
- `app.js` — demo booking, registration, dashboard, bilingual labels, local storage
- `manifest.webmanifest` — PWA metadata
- `sw.js` — offline app-shell cache
- `icon.svg` — app icon

## Before taking real bookings
- Replace localStorage with a shared database.
- Add customer and technician login (OTP or secure auth).
- Add admin-only authentication and role permissions.
- Validate all inputs on the server.
- Add technician approval, booking assignment, job completion proof, commission ledger and refunds.
- Do not store Aadhaar or bank details unless strictly necessary and protected appropriately.
- Display final visit charges to the customer and obtain approval before extra work.
