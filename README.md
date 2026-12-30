# AgentOS v0.7.0

AgentOS is a mobile-first multi-agent AI workspace. The v0.7.0 update combines context recovery and bounded CEO loops with collaborative multi-agent coding and an offline simulated browser preview.

## What is new

- **Context-window recovery:** when a provider reports a context limit, AgentOS creates a concise handoff retaining the task objective, constraints, decisions, completed work, pending work, risks and next action, then retries once with that handoff.
- **Bounded looping:** optional CEO loop mode re-evaluates remaining success criteria after each cycle, carries forward a compact handoff and stops when complete. It is off by default and limited to 2–5 cycles.
- **Collaborative Code Studio:** a CEO architect plans the project and splits work across specialist agents. Specialists contribute code in parallel; the CEO reconciles conflicts and integrates the result. Generated files can be browsed and exported as a ZIP bundle.
- **Simulated Browser Preview:** preview the generated HTML app or website inside AgentOS. Local CSS and JavaScript are resolved from the project and the preview runs in a restricted iframe. It is an offline preview, not full Chromium or a deployment environment; network requests and external resources are blocked.
- **Hugging Face Model Hub and Colab handoff:** search models, select repository revisions and files, and generate setup cells for Ollama (default), llama.cpp or vLLM.

## Architecture and boundaries

The CEO and specialist agents use the configured OpenAI-compatible provider. Up to 12 specialists can be configured and up to 6 can execute concurrently. Code Studio uses the same provider connection and context recovery as missions.

The coding agents return project files; they do not receive shell access, filesystem access, GitHub credentials or unrestricted browser automation. The in-app preview is sandboxed and cannot read AgentOS settings or provider credentials. The Colab feature generates copyable notebook cells; Google sign-in and runtime selection happen on Google's Colab site, not inside AgentOS.

## Run locally

Requirements: Node.js 24 or newer.

```bash
npm install
cp .env.example .env
npm start
```

Open `http://127.0.0.1:3000` and configure your model endpoint and model name in Settings. For a remote deployment, use HTTPS, set a strong `AGENTOS_ACCESS_TOKEN`, and configure exact allowed origins and model hosts. Never commit `.env` files, provider tokens, Google credentials, Hugging Face tokens or signing keys.

## Android build and release

The repository's GitHub Actions workflow validates the source archive, installs dependencies on Node.js 24, runs syntax checks and tests, then builds an Android debug APK with Capacitor and Java 21 when a `release/*` branch is pushed. The workflow publishes the APK and source archive to GitHub Releases after the build passes.

The APK is a **debug/testing build**, not a Play Store production-signed release. Production signing requires a protected keystore and secure GitHub Actions secrets.

## Honest scope

AgentOS is a multi-agent workspace, not an unrestricted autonomous operating system. It does not provide arbitrary terminal commands, general filesystem execution, full browser automation, user accounts, a cloud database, a scheduler or cross-device mission memory. The simulated browser is limited to locally generated project files and does not make the project publicly accessible.
