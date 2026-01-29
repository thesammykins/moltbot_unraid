# Moltbot Unraid Template

This repository provides an Unraid dockerMan v2 template for running the Moltbot Gateway.

## Prerequisites

1. Build the Moltbot image locally from the Moltbot repo:

```bash
./docker-setup.sh
```

This creates a local image named `moltbot:local`.

## Install on Unraid

1. In Unraid, add a new container from template XML.
2. Use this template URL:

```
https://raw.githubusercontent.com/thesammykins/moltbot_unraid/main/moltbot.xml
```

3. Generate a token, then set `CLAWDBOT_GATEWAY_TOKEN` (required).

```bash
openssl rand -hex 32
```

4. Start the container and open the WebUI at `http://<unraid-ip>:18789/`.

## Notes

- Only port `18789` is exposed by default.
- Legacy bridge port `18790` is not exposed; add it manually if needed.
