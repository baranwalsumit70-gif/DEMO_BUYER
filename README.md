# Zedoit — complete buyer prototype

A static HTML, CSS and JavaScript prototype based on the supplied Section 6 Figma board. All repeated screen variations are connected as interactive states.

## Run locally

Open `index.html` in Chrome or Edge. Alternatively, from this folder:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. No packages, build step, credentials or external APIs are required.

## Put on GitHub

1. Create a new repository (public or private as appropriate).
2. Extract this ZIP and upload this folder's contents, with `index.html` at the repository root.
3. Serve as a static site wherever desired. For GitHub Pages, configure publishing from the repository's root branch in the repository Pages settings if the repository plan supports it.

## Demo paths

- Login with email: use `aman@example.com`. Login with mobile: use `9876543210`.
- Register with any valid-looking test email or 10-digit Indian mobile number. The OTP on all simulated channels is **123456**.
- All three social buttons open a distinct Zedoit demo sign-in modal with a dimmed background, close control and Escape-key support. Google: select one of three sample accounts, review the demo data-sharing permission, then continue. Apple: continue with the read-only sample account or simulate trusted device approval, then choose Share my email or Hide my email (simulated relay). These are Zedoit-owned dummy journeys, not actual provider sign-in pages, and no credentials are collected.
- WhatsApp: enter a test mobile number or use the demo number, preview the simulated verification message, then use the demo OTP automatically or enter it manually. No real WhatsApp message is sent.
- OTP errors: enter fewer than six digits; enter `111111`; click **Simulate expired code**; then resend. Resending is available after 30 seconds (or immediately for an expired code).
- Buyer registration: choose a preferred contact method (continue without OTP if already verified, verify only a new contact), edit personal details, optionally verify the second contact, search for a car, save preferences and questions, add more cars, review, and save.
- Buyer dashboard: edit cars, view demo owners, or request a simulated video call, then sign out.

Sample owner profiles and call request confirmation are demonstration additions for actionable navigation. The app uses browser local storage for demo profile and car preferences. There is no backend or production authentication, no real OTP delivery, no real social sign-in, no video calling, and no real appointment booking. Use sample values, not real personal information.

## Source structure

- `index.html` — document shell
- `styles.css` — responsive UI, compact desktop density at normal zoom, and supplied design styling
- `app.js` — routing, forms, verification simulation, local data, buyer flows
- `assets/` — extracted illustrations and sign-in icons, bundled Inter font
- `tests/smoke.js` — dependency-free state-machine smoke tests

Run tests with `npm test` (or `node tests/smoke.js`). These are scripted logic tests with DOM stubs, not visual end-to-end browser tests.

The reference board contained external sign-in screenshots. For security and clarity, this prototype uses its own distinct, clearly labeled demonstration chooser and consent rather than reproducing actual Google or Apple credential interfaces.
