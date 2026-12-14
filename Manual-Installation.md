# Manual Installation

Build ALR from source and start the local Playground. Check current repository docs before running commands.

## Requirements

Git, current stable Rust/Cargo, supported OS, enough free disk/RAM for a Rust build, and a modern browser. Docker/Qdrant are needed only for vector-backed features.

## 1. Clone and check Rust

~~~sh
git clone https://github.com/dilneiss/alr.git
cd alr
rustc --version
cargo --version
~~~

Install current stable Rust using official instructions if Cargo is missing. Do not infer a minimum version unless the repository declares one.

## 2. Build the CLI

~~~sh
cargo build --release -p alr-cli --no-default-features --bin alr
~~~

The binary is normally under target/release/ (alr.exe on Windows). Preserve errors and check feature requirements; do not delete lockfiles or reset the checkout as generic fixes.

## 3. Configure local access

If credentials are needed, create root .env with unique values for ALR_PLAYGROUND_PASSWORD and ALR_API_KEY. Never commit it; verify it is ignored and restrict permissions. Follow [the current installation guide](https://github.com/dilneiss/alr/blob/main/docs/installation.md) for exact variables and routes.

![English ALR sign-in screen](https://raw.githubusercontent.com/dilneiss/alr/main/static/playground-login-en.png)

## 4. Start locally

~~~sh
cargo run --release -p alr-cli -- playground --port 3000
~~~

Open http://127.0.0.1:3000/login. Keep the listener local unless network exposure, TLS, proxy, firewall and data handling were reviewed.

## Optional Qdrant

Use the repository's current Compose configuration and verify health before connecting. Preserve its persistent volume; deleting it can remove data.

## Troubleshooting

Check process/port first. Redact secrets/customer data from public issues. See [[Updating ALR]] and [[Maintenance]].
