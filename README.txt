# OV3RAPP

A personal, dark-mode Android-friendly diary and photo gallery.

## What's included
- PIN-gated vault
- AES-GCM encryption with a PIN-derived key (PBKDF2-SHA-256)
- Diary entries: create, edit, delete
- Photo gallery: import, caption, search, delete
- Encrypted backup export/import
- Installable PWA shell

## Free Android installation (recommended: GitHub Pages)
1. Create or sign in to a GitHub account.
2. Create a new **public** repository, for example `ov3rapp`.
3. Upload the files in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the published `https://...github.io/ov3rapp/` address in Chrome on your Android phone.
7. In Chrome, tap **⋮ → Add to Home screen** or **Install app**.
8. Open OV3RAPP and create your PIN.

You can also test it on a computer using a local HTTPS development server. A plain `file://` open may not support installation or service workers.

## Important privacy and backup notes
- The diary and photos are encrypted before being saved in this browser's IndexedDB.
- The PIN is not stored. The encryption key is derived from it.
- If you forget the PIN, the vault cannot be recovered. Export encrypted backups regularly and remember the PIN.
- Keep the backup file private. Anyone who has both the backup and PIN can unlock it.
- Browser storage can be cleared by Android/browser cleanup or if site data is deleted. Back up your vault.
- This is a personal project, not a professionally audited security product. Protect your phone and keep its OS/browser updated.
- The public GitHub Pages repository contains only the app code, not your diary or photos. Do not commit personal backup files.
