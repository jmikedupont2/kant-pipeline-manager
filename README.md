# Kant Pipeline Manager

A single-file web UI for the Kant chat room (public Cloudflare relay +
IPFS loader). It connects to the public relay, shows pipeline health
checkpoints, live room chat, the invite link, and an API-call log / bug
report section.

## Files

- `pipeline-manager.html` — single-file UI, no build step, no server.

## Local usage

Open the file in a browser, paste an invite link or pick the default
relay (`https://kant-zk-relay-wasm.jmikedupont2.workers.dev`) and room
code, then click **Connect**.

## Deploy

Pushed to GitHub Pages by the workflow in `.github/workflows/deploy.yml`.
