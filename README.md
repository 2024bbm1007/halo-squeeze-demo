# Halo squeeze page (demo)

A one-page email signup ("squeeze") page. Single file (`index.html`), no frameworks, no external scripts, so it loads fast and works on any static host.

## What's in it
- Product image, one headline, one short paragraph, one email field, one button
- Email box and button visible without scrolling on desktop and on a standard phone screen (375×812)
- Friendly error messages for an empty or mistyped email
- Bot protection, two layers:
  - **Honeypot:** a hidden field that people never see; bots fill it in, and those signups are quietly dropped
  - **Time check:** a form sent in under 3 seconds after the page loads is treated as a bot
- "Check your inbox" screen after signup, ready for double opt-in
- Demo mode: with `FORM_ACTION` empty, nothing is sent anywhere and a banner says it's a demo

## 1. Put the demo online (about 2 minutes)
Easiest: **Netlify Drop**
1. Go to https://app.netlify.com/drop and sign up or sign in (free).
2. Drag the whole `squeeze-demo` folder onto the page.
3. Netlify gives you a link like `https://something.netlify.app`. Rename it under Site settings, e.g. `halo-squeeze-demo`.

Alternative: **Firebase Hosting** (you already use Firebase)
```
npm install -g firebase-tools
firebase login
firebase init hosting      # public directory: squeeze-demo, single-page app: No
firebase deploy
```

## 2. For a real client: connect MailerLite (free plan)
1. MailerLite > Subscribers > Groups: create a group, e.g. "Launch list".
2. Forms > Embedded forms > Create: assign the group, and turn on **double opt-in** so every signup must confirm by email. This is the main defence against fake and bot signups.
3. Open the form's HTML code and copy the URL in the form's `action="..."`.
4. In `index.html`, set `FORM_ACTION` to that URL. Check that `EMAIL_FIELD` matches the email input's `name` in MailerLite's code (usually `fields[email]`).
5. Optional: turn on MailerLite's reCAPTCHA for the form as a third layer.
6. Replace `product.jpg` with the client's product photo (compressed JPG or WebP, under 200 KB) and update the `alt` text. The demo photo is "A modern lamp with a wooden base glows softly" by Bhautik Patel, free under the Unsplash License (https://unsplash.com/photos/VdrwI_63-Po).
7. **Test with a real email address**: sign up, confirm the email, and check the subscriber appears in the group. (The MailerLite connection hasn't been tested live yet; do this before handing over.)
