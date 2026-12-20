# DocVault — Personal Document Wallet

A privacy-first, offline-capable document wallet PWA. Store your important documents (IDs, licenses, certificates, cards) securely on your own device — no servers, no accounts, no sync.

**Live demo:** https://shankar2006458.github.io/DocVault/

---

## Features

- 🔒 **100% local** — all data stays in your browser's IndexedDB. No backend, no tracking.
- 📴 **Works offline** — full PWA support with service worker caching.
- 🔐 **PIN lock** with optional **biometric unlock** (WebAuthn).
- 📂 **Categories** — Identity, Driving, Education, Banking, Travel, Other.
- 🖼️ **Front & back sides** — store both sides of ID cards, licenses, etc.
- ⏰ **Expiry tracking** — get "Needs Attention" alerts for documents expiring within 30 days.
- ⭐ **Favourites** — pin documents for quick access.
- 🔍 **Search, filter, sort** — by name, number, category, or expiry.
- 💾 **Export / Import** — full JSON backup including images.
- 🚀 **Installable** — add to home screen on Android, iOS, and desktop.
- 🛡️ **Privacy features** — auto-lock, hide previews, watermark, anti-capture deterrents.

---

## Tech Stack

- **Vanilla JavaScript** — no framework, no build step
- **Tailwind CSS** (CDN) — styling
- **Lucide** — icons
- **IndexedDB** — document storage
- **localStorage** — settings and PIN hash
- **Service Worker** — offline caching
- **WebAuthn** — biometric authentication
- **Web App Manifest** — PWA installability

---

## Usage

### Adding a document

1. Tap the **+** button (bottom right).
2. Enter a name, pick a category, upload the front image (and optionally the back).
3. Fill in optional fields — document number, expiry date, notes.
4. Tap **Save Document**.

### Setting a PIN

1. Go to **Settings → Privacy & Security → PIN Lock**.
2. Choose a 4–6 digit PIN.
3. Optionally enable **Biometric Unlock** (if your device supports it).

### Backup & restore

- **Export:** Settings → Backup → Export. Downloads a `.json` file with all documents and images (base64-encoded).
- **Import:** Settings → Backup → Import. Choose to **merge** or **replace** existing data.

---

## Security & Privacy

### What's protected

- All data is stored **locally in your browser** — nothing is sent anywhere.
- PIN is hashed with **SHA-256** (3,000 iterations + random salt) before storage.
- Biometric unlock uses **WebAuthn** with the device's platform authenticator.
- Auto-lock can lock the app when you switch tabs.
- "Hide Previews" blurs content in task-switcher previews.

### What's **not** protected

- **PIN is an interface lock, not encryption.** Documents are stored unencrypted in IndexedDB. Anyone with access to your device or browser profile can read them.
- **No cloud backup.** If you clear your browser data, your documents are gone. Export regularly.
- **Screenshots cannot be fully prevented.** Web apps have no API to block OS-level screenshots. The app shows a warning on common shortcuts and watermarks thumbnails, but cannot truly block a determined user.

This is a **convenience tool** for personal use — not a secure vault for highly sensitive data. Use a real password manager or encrypted storage for critical documents.

---

## Known Limitations

- **Biometric auto-trigger** doesn't work on iOS Safari — Apple requires a user gesture. Tap the button manually.
- **PrintScreen key** cannot be intercepted on most modern browsers (OS takes the screenshot before the page knows).
- **iOS screenshots** via Cmd+Shift+3/4/5 cannot be blocked.
- **PIN lockout** is session-based (30s after 5 wrong attempts). A page refresh shows the countdown but resets if you close the tab and reopen after expiry.

---

## Credits

Developed by **Shankar Prasad Pyke**

Built with ❤️ using vanilla web technologies — no frameworks, no dependencies to break, no servers to pay for.

---
