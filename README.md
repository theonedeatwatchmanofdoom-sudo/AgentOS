# AgentOS v0.8.0 — Code Studio

AgentOS is a coding-first multi-agent workspace. Its home screen is a chat-style Code Studio: describe a project, let the CEO plan and coordinate specialist coding agents, then inspect generated files and preview the result alongside the conversation.

## Coding workspace

- **Left sidebar:** start a project, switch between Code Studio, Projects, Agent missions and Model Hub, open files, preview, AI team and activity, and revisit recent projects.
- **Main conversation:** describe a change in plain language, follow CEO and specialist progress, and keep the composer at the bottom. Use Ctrl/Command + Enter to start a build.
- **Right inspector:** open Files, Preview, Agents or Activity without leaving the coding conversation. Collapse it for more chat space.
- **Projects:** completed coding projects are stored locally in this browser profile (up to eight recent projects, subject to available browser storage) and can be reopened on the same device.
- **Mobile:** navigation opens as a drawer and the right inspector slides in as a tool panel.

## Multi-agent coding

The CEO plans the architecture, divides work into specialist tasks, runs code contributors in parallel, and integrates their project files. Context-window handoff and bounded CEO loop features remain available. The team uses the OpenAI-compatible model connection configured in Settings.

## Preview and project safety

The simulated browser previews locally generated project files in an isolated iframe. Network access is blocked; it is not a full internet browser or hosted deployment. Coding agents return project files and do not receive arbitrary shell access, general filesystem access, GitHub credentials or unrestricted browser automation. Generated code can be exported as a ZIP.

## Other tools

Agent missions, team configuration, Hugging Face model search and revision/file selection, Colab setup-cell handoff, runtime settings and activity history remain accessible from the sidebar or inspector. Google sign-in and Colab runtime activation still happen manually on Google's Colab site.

## Run locally

Requirements: Node.js 24 or newer.

```bash
npm install
cp .env.example .env
npm start
```

Open `http://127.0.0.1:3000` and configure a model endpoint and model name in Settings. For remote use, enable HTTPS, configure an access token and restrict allowed origins and model hosts. Keep provider tokens, Colab credentials and Hugging Face tokens out of source control.

## Android build

GitHub Actions validates the source, runs syntax checks and tests on Node.js 24, then generates the Capacitor Android project and builds an Android debug APK with Java 21. Releases include the APK and matching source archive.

The APK is a debug/testing build, not a production-signed Play Store release. Production signing requires a protected keystore and secure GitHub Actions secrets.
