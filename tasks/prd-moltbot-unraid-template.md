# PRD: Moltbot Gateway Unraid Docker Template

## Introduction

Create a dockerMan v2 template that runs the Moltbot Gateway on Unraid in bridge mode using the prebuilt image `ghcr.io/moltbot/moltbot:main`. The template should expose only the gateway port (18789), persist config + workspace under `/mnt/user/appdata/moltbot`, and be published to GitHub for reuse (no Community Applications submission).

## Goals

- Provide a minimal, reliable Unraid template that starts the Moltbot gateway with sensible defaults.
- Persist gateway state and workspace across container updates.
- Require only one secret at install time (`CLAWDBOT_GATEWAY_TOKEN`).
- Document the prebuilt image source in the template overview.

## User Stories

### US-001: Install gateway via Unraid template
**Description:** As an Unraid admin, I want a template I can install in minutes so I can run Moltbot on my server without crafting a docker run command.

**Acceptance Criteria:**
- [ ] Template uses dockerMan v2 `<Config>` entries for paths, ports, and env vars.
- [ ] Default network mode is `bridge`.
- [ ] Host port `18789` maps to container port `18789`.
- [ ] Only port `18789` is exposed by default.
- [ ] `WebUI` is set to `http://[IP]:[PORT:18789]`.

### US-002: Persist gateway state + workspace
**Description:** As an Unraid admin, I want Moltbot config and workspace to persist across restarts.

**Acceptance Criteria:**
- [ ] `/mnt/user/appdata/moltbot` maps to `/home/node/.clawdbot`.
- [ ] `/mnt/user/appdata/moltbot/workspace` maps to `/home/node/clawd`.
- [ ] Both mappings default to read/write.

### US-003: Configure gateway auth token
**Description:** As an Unraid admin, I need to set the gateway token so only authorized clients can connect.

**Acceptance Criteria:**
- [ ] `CLAWDBOT_GATEWAY_TOKEN` is a required environment variable and masked in the UI.
- [ ] Template overview explains how to generate/set the token and the Unraid-specific flow.

### US-004: Prebuilt image usage
**Description:** As a template user, I want clear guidance that a prebuilt image is used by default.

**Acceptance Criteria:**
- [ ] Template overview states that the image is `ghcr.io/moltbot/moltbot:main`.
- [ ] Overview notes that local builds are optional and require switching the repository to `moltbot:local`.

## Functional Requirements

1. **FR-1:** XML root uses `<?xml version="1.0"?>` and `<Container version="2">`.
2. **FR-2:** `Name` is non-empty (set to `moltbot`).
3. **FR-3:** `Network` is set to `bridge`.
4. **FR-4:** Template repository/image defaults to `ghcr.io/moltbot/moltbot:main`.
5. **FR-5:** Command is set to start the gateway with fixed values (Unraid does not expand `${...}`): `node dist/index.js gateway --bind lan --port 18789`.
6. **FR-6:** Expose a single port mapping: host `18789` -> container `18789` (TCP).
7. **FR-7:** Provide path mappings:
   - Host `/mnt/user/appdata/moltbot` -> container `/home/node/.clawdbot`
   - Host `/mnt/user/appdata/moltbot/workspace` -> container `/home/node/clawd`
8. **FR-8:** Provide environment variables via `<Config>` entries with display rules:
   - Required (masked, `Display=always`): `CLAWDBOT_GATEWAY_TOKEN`
   - Optional (`Display=advanced-hide`): `HOME=/home/node`, `TERM=xterm-256color`
   - Optional (masked, `Display=advanced-hide`): `CLAUDE_AI_SESSION_KEY`, `CLAUDE_WEB_SESSION_KEY`, `CLAUDE_WEB_COOKIE`
9. **FR-9:** Set `ExtraParams` to include `--restart unless-stopped --init`.
10. **FR-10:** Template includes a **non-empty** `Overview` (preferred) or `Description` and avoids unescaped `&` characters.
11. **FR-11:** `Overview` must mention that legacy bridge port `18790` is optional and can be added manually if needed.
12. **FR-12:** Template metadata includes:
   - `Project`: `https://docs.molt.bot/`
   - `Support`: `https://github.com/thesammykins/moltbot_unraid/issues`
   - `TemplateURL`: raw GitHub XML URL (e.g., `https://raw.githubusercontent.com/thesammykins/moltbot_unraid/main/moltbot.xml`)
   - `Icon`: placeholder `/plugins/dynamix.docker.manager/images/question.png`

## Non-Goals (Out of Scope)

- Community Applications submission workflow (support thread, CA policies).
- Exposing the legacy bridge port `18790` by default.
- Multi-agent or channel configuration inside `moltbot.json`.
- Sandbox or extra mounts beyond the two required paths.

## Design Considerations

- Keep the template UI minimal: one port, two paths, one required secret, a short overview.
- Use bridge networking to avoid conflicts and keep install safe by default.

## Technical Considerations

- dockerMan-generated XML formatting is required for CA compatibility; avoid manual spacing differences in `<Config>` attributes.
- v2 `<Config>` entries must be used (v1 legacy is optional but not required for current Unraid versions).
- `CLAWDBOT_GATEWAY_TOKEN` is enforced when set, so the template must communicate this clearly.
- If bridge port `18790` is needed later, users can add a port mapping manually; document this in the overview as optional/legacy.
- If users prefer local builds, they can change the repository to `moltbot:local` and build from source.
- `TemplateURL` must be a raw GitHub link and `WebUI` should use the `[IP]`/`[PORT:<container-port>]` pattern.

## Success Metrics

- Gateway container starts successfully in Unraid with no manual docker run command.
- `http://<unraid-ip>:18789/` loads after startup.
- Config and workspace persist across container restarts.

## Open Questions

- None.
