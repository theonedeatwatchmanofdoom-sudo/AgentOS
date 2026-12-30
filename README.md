# AgentOS

AgentOS is a mobile-first multi-agent AI command center.

## Repository status

**No APK release has been published yet.** The repository's Android workflow previously passed its source validation and tests, but the Android job stopped at `npx cap add android` because the source archive did not install TypeScript for its `capacitor.config.ts` file. The workflow now installs TypeScript explicitly before generating the Android project, and a separate build-validation run is being used before publishing any release.

The Hugging Face Model Hub and Colab notebook-handoff v0.5.0 source bundle is available as a separate project artifact, but it has **not yet been committed to this GitHub repository**. Therefore, the repository's current app source should not be described as containing those v0.5 features, and no v0.5 APK is available here.

## Current v0.4 baseline features

- CEO planning with a tailored assignment for each specialist.
- Up to 12 specialists, with up to 6 working concurrently.
- Optional per-agent model-name overrides.
- Live progress streaming and cancellation.
- CEO synthesis with an optional independent quality-review pass.
- Mission templates, Markdown report export, and local browser/device history.
- OpenAI-compatible provider support with server-side hostname allowlisting.
- Optional shared access token, CORS allowlist, request limits, rate limits, concurrency limits and security headers.
- PWA shell and Capacitor Android wrapper.

## Build validation

GitHub Actions runs source validation, dependency installation, syntax checks and tests. The Android job additionally generates the Capacitor project and assembles a debug APK. A release is only considered published when the build succeeds and an entry with its APK asset appears in [GitHub Releases](https://github.com/theonedeatwatchmanofdoom-sudo/AgentOS/releases).

The debug APK is for testing only, not a Play Store production-signed build. Production release signing requires a protected private keystore and dedicated GitHub secrets. Never commit API keys, `.env` files, keystores or passwords.

## Quick start

Requirements: Node.js 24 or newer.

```bash
npm install
cp .env.example .env
npm start
```

Open `http://127.0.0.1:3000` and configure the model endpoint and model name under Settings.

## Scope

AgentOS is a multi-agent app, not an unrestricted autonomous operating system. Specialists use a shared provider API key and endpoint unless a specialist specifies a model-name override. This baseline does not include built-in browser search, filesystem or terminal execution, GitHub write tools, user accounts, a cloud database, scheduled runs or cross-device memory.
