# Moltbot Unraid Template

This repository provides an Unraid dockerMan v2 template for running the Moltbot Gateway.
** Don't use me, I'm really not ready yet **

## Prerequisites

The template uses the prebuilt image `ghcr.io/moltbot/moltbot:main`.

### Optional: Local build

If you prefer a local build, clone the Moltbot repo and run:

```bash
./docker-setup.sh
```

Then change the template repository to `moltbot:local`.

## Install on Unraid

1. In Unraid, add a new container from template XML.
2. Use this template URL:

```
https://raw.githubusercontent.com/thesammykins/moltbot_unraid/refs/heads/template/unraid-prebuilt/moltbot.xml
```

3. Generate a token, then set `CLAWDBOT_GATEWAY_TOKEN` (required).

```bash
openssl rand -hex 32
```

4. Start the container and open the WebUI at `http://<unraid-ip>:18789/`.

## Notes

- Only port `18789` is exposed by default.
- Legacy bridge port `18790` is not exposed; add it manually if needed.
