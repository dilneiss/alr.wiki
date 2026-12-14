# AI-Agent Installation Prompt

Use this prompt with an agent on a machine where installation is authorized. It automates checkout, build, local configuration and requested checks while stopping for privileged, destructive, or external actions.

![English Playground sign-in](https://raw.githubusercontent.com/dilneiss/alr/main/static/playground-login-en.png)

*English-language repository screenshot; illustrative only, not proof a service is running.*

## Copy the prompt

~~~text
Install ALR (Autonomous Learning Runtime) for the user. Reuse an existing repository or clone https://github.com/dilneiss/alr.git.

1. Detect OS, CPU architecture, free disk, and installed Rust/Git/Docker.
2. Read the current README, docs/installation.md and docs/playground.md. Do not assume old commands still apply.
3. Preserve user files and uncommitted work. Never reset, clean, overwrite, or delete anything outside artifacts created by this task.
4. Build only requested CLI/features using the current documented stable Rust toolchain. Do not run full benchmarks or download optional models unless requested.
5. Ask before admin/root actions, OS package installs, firewall/network exposure, persistent services/tasks, shell startup edits, or scheduled updates.
6. Bind the Playground to localhost. If credentials are needed and absent, generate unique ALR_PLAYGROUND_PASSWORD and ALR_API_KEY values in ignored .env with restrictive permissions. Never print, screenshot, commit, or return secrets.
7. Start Playground only as requested. Check local /login and documented unauthenticated API behavior. Send an authenticated decision request only if a smoke test is requested; use synthetic input.
8. Treat Qdrant, semantic models, Chromium, geocoding, microphone, external accounts and app deployment as optional. Explain prerequisites; never invent connectivity.
9. Do not configure autostart or auto-update unless the user explicitly approves each persistent behavior.
10. Report exact commands, versions, build result, local URLs, unconfigured integrations and pending approvals. Redact credentials and personal data.

Stop before destructive actions or unexpected service conflicts. A successful build/test does not prove accuracy or production readiness.
~~~

See [[Manual Installation]], [[Updating ALR]], [[Maintenance]] and [[Security and Safety]].
