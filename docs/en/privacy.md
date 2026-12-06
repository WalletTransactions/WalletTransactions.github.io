# Security and privacy

!!! warning "Draft"
    This page describes principles; it is not a legal privacy policy. The
    policy required by Google Play has to be a separate page.

- **The server is yours, at home.** No clouds: the database and the AI run
  on your computer. What still goes to the internet (Google sign-in, rates,
  Telegram) is listed honestly on [Your own server at home](self-hosting.md#internet).
- **Your data on your device.** The app works with a local database; the
  server is for sync and for the features that need it.
- **Sign in with Google or a password.** A password is only accepted over HTTPS, the server keeps
  only its hash, and sign-in attempts are rate-limited. Tokens on the phone are kept
  in encrypted Android storage.
- **App lock** — PIN code or fingerprint.
- **Active sessions** are listed in the settings; any of them can be ended.
- **AI never writes to your wallet** and never receives your passes. A local
  model is used by default; a cloud one only with explicit consent.
- **Service logs never contain** your texts or money data.
- **MCP is read-only**, and the token can be revoked at any time.
- **Account deletion** removes all wallet data and the account itself.
