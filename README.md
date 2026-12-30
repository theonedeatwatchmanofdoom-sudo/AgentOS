# AgentOS v0.5.0

AgentOS is a mobile-first multi-agent AI command center with a Hugging Face model hub and a user-controlled Google Colab notebook handoff.

## v0.5.0 features

- CEO planning and final synthesis with specialist agents.
- Hugging Face model search, repository revision selection and model file/quantization selection.
- Setup-cell generation for Ollama by default, with llama.cpp and vLLM alternatives.
- Copyable setup commands and a bundled Colab notebook starter.
- Mobile-first PWA and Capacitor Android wrapper.
- Server-side validation, model endpoint allowlisting, rate limits, request limits and optional access-token protection.

## Google Colab safety and usage

AgentOS does not sign in to Google or remotely control a Colab terminal. Open the included `colab/AgentOS-Colab-Connector.ipynb` in your own Colab session, sign in with Google there, select a runtime, then copy a model-specific setup cell from AgentOS and run it yourself. Gated Hugging Face repositories may require a token; enter it only into the notebook's secure prompt and never commit or share it. The notebook does not create a public tunnel or remote-control bridge.

Model availability, GPU access, session limits and licensing depend on Hugging Face, the model author and Google Colab. Review model requirements and licences before running a model.

## Build and test

Requirements: Node.js 24 or newer, Java 21 for Android builds.

```bash
npm install
npm run check
npm test
npm start
```

The GitHub Actions workflow validates the source archive, runs tests and builds an Android debug APK. Pushes to `release/v0.5.0` or the `v0.5.0` tag trigger the APK build and publish a GitHub Release with the APK and source archive after checks pass.

## Android build status

The automated artifact is a debug APK for testing. It is not signed with a private production keystore and is not a Play Store production release. Production signing requires a protected keystore and dedicated GitHub secrets. Never commit API keys, access tokens, `.env` files, keystores or passwords.

## Quick start

Copy `.env.example` to `.env`, configure the server and model endpoint, then run `npm start`. Open `http://127.0.0.1:3000`.

AgentOS is a multi-agent application, not an unrestricted autonomous operating system. The Colab workflow is intentionally a user-run notebook handoff, not an unattended remote shell.
