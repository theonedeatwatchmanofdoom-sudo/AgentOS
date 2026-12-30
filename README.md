# AgentOS

AgentOS v0.3 source is bundled in [AgentOS-v0.3.zip.base64](./AgentOS-v0.3.zip.base64). The GitHub Actions workflow decodes this archive, builds the Capacitor Android project, and publishes an installable debug APK on a version tag.

## Build a release

Open **Actions → Android APK release → Run workflow**, or push a tag such as `v0.3.0`. On a tag push, the workflow builds an APK and attaches it to a GitHub Release. The APK is a debug/testing build, not a Play Store production-signed build.

See the source archive README for setup, model connection, deployment and security limitations. Never commit API keys or signing credentials.
