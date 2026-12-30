# AgentOS v0.4.0

AgentOS is a mobile-first multi-agent AI command center. The complete source archive is published as a GitHub Release asset after the Android workflow succeeds.

## Features

- CEO planning with a tailored assignment for each specialist.
- Up to 12 specialists, with up to 6 working concurrently.
- Optional per-agent model-name overrides.
- Live progress streaming and cancellation.
- CEO synthesis with an optional independent quality-review pass.
- Mission templates, Markdown report export, and local browser/device history.
- OpenAI-compatible provider support with server-side hostname allowlisting.
- Optional shared access token, CORS allowlist, request limits, rate limits, concurrency limits and security headers.
- PWA shell and Capacitor Android wrapper.

## Get the source and APK

Open [GitHub Releases](https://github.com/theonedeatwatchmanofdoom-sudo/AgentOS/releases). The `v0.4.0` release includes the complete source ZIP and an installable Android debug APK after the release workflow succeeds.

To publish the release from this repository, the workflow is triggered by the `release/v0.4.0` branch. It reconstructs the source ZIP from the checked-in archive segments, validates the ZIP, installs dependencies, runs syntax checks/tests, builds the Android debug APK and attaches both assets to the release.

The APK is for testing only, not a Play Store production-signed build. Production release signing needs a protected private keystore and dedicated GitHub secrets. Never commit API keys, `.env` files, keystores or passwords.

## Quick start

Requirements: Node.js 24 or newer. Download the source ZIP from Releases, extract it, then:

```bash
npm install
cp .env.example .env
# Set AGENTOS_ALLOW_LOCAL_MODELS=true only when using a local model endpoint.
npm start
```

Open `http://127.0.0.1:3000` and configure the model endpoint and model name under Settings. See the bundled README for deployment and security settings.

## Honest scope

AgentOS is a multi-agent app, not an unrestricted autonomous operating system. Specialists use a shared provider API key and endpoint unless a model name is overridden. This version does not include built-in browser search, filesystem or terminal execution, GitHub write tools, user accounts, a cloud database, scheduled runs, or cross-device memory. API access remains under server configuration and allowlisting.
