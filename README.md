# AgentOS v0.4.0

AgentOS is a self-hosted, mobile-first multi-agent AI command center. The complete application source is in [`AgentOS-v0.4.0-source.zip`](./AgentOS-v0.4.0-source.zip). Extract the archive to run or modify the app; the repository-level Actions workflow uses the same archive to test and build the Android APK.

## Included features

- CEO planning with a tailored assignment for each specialist.
- Up to 12 specialists, with up to 6 working concurrently.
- Optional per-agent model-name overrides.
- Live streamed progress and cancellation.
- CEO synthesis with an optional independent quality-review pass.
- Mission templates, Markdown report export, and local history on the current browser/device.
- OpenAI-compatible provider support with server-side hostname allowlisting.
- Optional shared access token, CORS allowlist, request limits, rate limits, concurrency limits and security headers.
- PWA app shell and Capacitor Android wrapper.

## Build and release

The GitHub Actions workflow runs syntax checks and tests on pushes and pull requests. Run it manually from the **Actions** tab to build an APK artifact, or push a tag such as `v0.4.0` to build the APK and publish a GitHub Release with the debug APK attached.

```bash
git tag v0.4.0
git push origin v0.4.0
```

The resulting APK is for testing, not a Play Store production-signed release. A production release requires a protected signing keystore, GitHub secrets, and signing configuration. Never commit API keys, `.env` files, keystores, or passwords.

## Quick start

Requirements: Node.js 24 or newer. Extract the source ZIP, then:

```bash
npm install
cp .env.example .env
# Set AGENTOS_ALLOW_LOCAL_MODELS=true if using Ollama on this same machine.
npm start
```

Open `http://127.0.0.1:3000` and configure the model endpoint and model name under Settings. See the bundled README for detailed deployment, network and security settings.

## Honest scope

This is a capable multi-agent prototype, not an autonomous operating system. Agents share a provider endpoint and API key; they have no web-search, filesystem, terminal, GitHub, scheduler, cloud database, user-account or cross-device memory tools. No APK is considered published until the GitHub Actions run completes and the release is visible.
