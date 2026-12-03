# Do Task & Earn — Android-ready PWA prototype

This is a responsive Progressive Web App (PWA). On Android, open the deployed HTTPS website in Chrome and choose **Install app** or **Add to Home screen**.

## Publish with GitHub + Cloudflare Pages

1. Create a GitHub repository named `do-task-and-earn`.
2. Upload all files in this folder to the repository root (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`).
3. In Cloudflare Dashboard, open **Workers & Pages → Create → Pages → Connect to Git**.
4. Connect the GitHub repository.
5. Choose **Production branch: main**. Set **Framework preset: None**. Leave **Build command** blank. Set **Build output directory** to `/` (or `.` if Cloudflare's UI requests a relative directory).
6. Deploy. Cloudflare provides an HTTPS `*.pages.dev` address.
7. Open that address on Android Chrome → browser menu → **Install app** / **Add to Home screen**.

## Demo limitations — read before launch

- This is a front-end prototype. It does not provide real email/phone/Google authentication, company accounts, secure admin roles, task database, file storage, identity checks, or UPI/bank payouts.
- The demo admin review controls are visible to everyone and are not secure. Do not use them to approve real work or handle real funds.
- Demo data is saved only in the visitor's browser local storage and is not shared across devices.
- Before accepting real users or paying rewards, build a secure backend, server-side task ownership and five-task enforcement, audit logs, abuse prevention, privacy/terms pages, and a compliant payout provider. Never collect UPI PINs, OTPs or bank passwords.
