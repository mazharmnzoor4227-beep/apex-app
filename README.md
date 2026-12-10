# APEX — Android app

Mobile Hermes agent app. WebView wrapper around the bundled single-file
app (`app/src/main/assets/index.html`): chat, login/intro, settings (API
providers with free/paid sections + Get Key), CLI setup (Antigravity /
Claude Code / Codex), voice/call, MCP servers, skills, background tasks.

- Package: `com.mazharansari.apex`
- Version: 1.0 (versionCode 1) — TEST BUILD until confirmed on the phone.
- All flows in v1.0 are demo/mock (localStorage only); no real API, MCP,
  CLI or background work yet. That is the next milestone.

## Build

Release APK is built by GitHub Actions (`.github/workflows/build.yml`)
on every push to `main`. Signing uses the release keystore whose base64
and passwords live in Actions secrets (`KEYSTORE_BASE64`,
`KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`). The keystore itself
is never committed.
