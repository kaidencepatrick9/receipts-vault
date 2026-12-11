# RECEIPTS // Encrypted Timeline Vault

Kaykay's encrypted incident/evidence timeline app. Single-file web app
(`app/src/main/assets/receipts.html`, her code verbatim) in a thin Android
WebView wrapper.

- PIN unlock, PBKDF2 + AES-GCM 256-bit encryption, everything stored
  locally on the phone (IndexedDB). No server, no account.
- Entries: category, date/time, headline, details, photo, voice memo.
- Free vault: 10 entries. Pro: unlimited, court-ready PDF export,
  encrypted JSON backup.
- The wrapper serves the page over a local https origin
  (WebViewAssetLoader) so WebCrypto and the microphone get a secure
  context, and bridges print-to-PDF, backup downloads, the photo
  picker, and mic permission.

Build: push to GitHub, Actions builds a debug APK
(artifact: receipts-vault-debug-apk). Fixed debug keystore (base64 in
repo) so updates install over the old app without wiping the vault.
