# Security Permissions and Certificates

## Offline-First Security Guarantees
- **Zero Cloud AI APIs:** Verified statically on every commit by `core/tests/stage9_acceptance_suite.rs` (scans all `.rs`, `.py`, and `.dart` source files for banned external AI endpoints).
- **Local Loopback Only:** `llama-server` binds strictly to `127.0.0.1` on an ephemeral local port.
- **Secret Redaction:** `RainaDatabase.add_memory()` blocks storing passwords, API keys, tokens (`sk-`, `ghp_`, `AIza`, `AKIA`), and PEM private keys.
- **Granular Desktop Permissions:** Toggle App Launching, File Management, Terminal Commands, Screen Vision/OCR, and Mouse & Keyboard control independently in Settings.
- **Code Signing:** Windows builds are signed with `CN=Arinde Maurice` (`scripts/certs/sign-artifacts.ps1`) and Android APKs are signed with v2+v3 APK Signature Schemes (`apksigner`).
