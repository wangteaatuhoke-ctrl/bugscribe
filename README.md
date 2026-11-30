# BugScribe

Turn rough bug notes into a structured, report-ready draft — with on-device AI when possible, cloud AI when needed.

Built for **#BuildHybridAI 2026** (Google Firebase × Devpost).

## What it does

Paste a rough bug note — the kind you jot down mid-test — and BugScribe turns it into a structured draft:

- Title
- Summary
- Reproduction steps
- Expected vs actual behaviour
- Suggested severity (Low / Medium / High / Critical)
- Environment

Every result carries a visible badge showing where it was generated:

- **On-device (Gemini Nano)** — short, private notes stay on the machine
- **Cloud (Gemini)** — long or complex notes fall back to the cloud

All inference goes through **Firebase AI Logic** only — no direct calls to any other model API.

## How the hybrid inference works

- `getGenerativeModel(ai, { mode: InferenceMode.ONLY_ON_DEVICE })` is tried first. If it succeeds, the draft really ran on-device.
- If on-device inference throws (Gemini Nano unavailable, or the input exceeds the on-device context), the app falls back to `InferenceMode.ONLY_IN_CLOUD`.
- On-device inference uses the Chrome Prompt API (Gemini Nano, Chrome 139+ with the Prompt API flags enabled). `initializeDeviceModel()` is called on the Generate click, before any request, as required.
- Structured output: the model returns JSON (`responseMimeType: "application/json"`), rendered into editable fields.

## Tech

- Static web app — one HTML file, no build step, no framework
- Firebase AI Logic (Gemini Developer API backend)
- Firebase App Check (reCAPTCHA v3 in production, debug provider on localhost)
- Drafts saved locally in the browser (localStorage); Firestore save is on the roadmap

## Run locally

1. Copy `index.html` into a folder.
2. Open `index.html` and fill in your own Firebase web config at the top of the file (`firebaseConfig` — from Firebase console → Project settings → Your apps). Never commit real keys or tokens that are meant to stay private; the Firebase web config is designed to be embedded in client code.
3. Serve the folder over HTTP (ES modules do not work from `file://`):
   ```bash
   python -m http.server 8000
   ```
   Then open http://localhost:8000
4. Enable on-device inference in Chrome (desktop, v139+):
   - `chrome://flags/#prompt-api` → Enabled
   - `chrome://flags/#prompt-api-for-gemini-nano-multimodal-input` → Enabled
   - Relaunch Chrome, then check `await LanguageModel.availability()` in DevTools Console. If it returns `'downloadable'`, run `await LanguageModel.create({ expectedOutputLanguages: ['en'] })` to download the model.
5. App Check (local development): the app sets `self.FIREBASE_APPCHECK_DEBUG_TOKEN = true` on localhost. Open the app once, copy the debug token printed in the DevTools Console, and register it in Firebase console → Security → App Check → Apps → Manage debug tokens.
6. For the hosted app, create a reCAPTCHA v3 site key at https://www.google.com/recaptcha/admin and paste it into `RECAPTCHA_V3_SITE_KEY` in `index.html`.

## Deploy

```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # select the BugScribe project, public directory: .
firebase deploy --only hosting
```

## Project status

Built by a bug hunter, for bug hunters. Work in progress for the #BuildHybridAI 2026 hackathon (submission deadline 30 Nov 2026).

## License

Apache License 2.0 — see [LICENSE](LICENSE).
