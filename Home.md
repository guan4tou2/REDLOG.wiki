# RedLog Wiki

**Red Team Operation Log** — an Electron desktop app that passively records everything during a pentest engagement into a tamper-evident, per-project timeline. Current release: **v0.6.77** · [Download](https://github.com/guan4tou2/REDLOG/releases/latest) · [Source](https://github.com/guan4tou2/REDLOG) · [Changelog](https://github.com/guan4tou2/REDLOG/blob/main/CHANGELOG.md)

<table>
<tr>
<td width="50%"><img src="assets/dashboard.jpg" alt="Dashboard" /><br/><b>Dashboard</b></td>
<td width="50%"><img src="assets/timeline.jpg" alt="Timeline" /><br/><b>Attack Timeline</b></td>
</tr>
<tr>
<td width="50%"><img src="assets/marketplace.jpg" alt="Marketplace" /><br/><b>Plugin Marketplace</b></td>
<td width="50%"><img src="assets/cloud-share.jpg" alt="Cloud share" /><br/><b>Cloud share bundle</b></td>
</tr>
</table>

## The two-plane model

RedLog captures on two planes — keep them straight and nothing gets missed:

- **Hooks = data plane (they record).** Passive, automatic, fire on every command. This is where *logging* happens. Install them first and rely on them. See [Hook Privacy](Hook-Privacy) for the exclusion list / recording gate.
- **MCP = control plane (it operates the app).** Create markers, check scope, anchor the chain, read history. Use MCP only for what a hook can't do — never re-log over MCP what a hook already captured.

## Start here

- **[Agent Integration](Agent-Integration)** — the full surface: terminal hooks, the app-hosted MCP server (18 tools, HTTP + stdio), REST API, shell helpers, Codex schema, the proxied browser, config profiles.
- **[Plugin Development](Plugin-Development)** — write your own 🟢 declarative plugin or 🔴 privileged code plugin. Includes a full guide on wrapping a new AI agent.

## Integrations

- **[MCP server](Agent-Integration#2-mcp-server-operate-the-app)** — RedLog hosts its own MCP endpoint over HTTP, live the moment the app opens (`http://127.0.0.1:<port>/mcp`); stdio bridge as a fallback. Set up in Settings ▸ Team & Integrations.
- **[Proxied browser](Agent-Integration#proxied-browser)** — one-click Chromium through your mitmproxy, CDP enabled, project-local profile.
- **[Deconfliction webhook](Deconfliction)** — real-time signed feed to the blue team.

## Operator identity

- **[Operators & tokens](Operators)** — per-operator attribution, secondary operators for teammates/agents (the MCP setup mints a dedicated non-rotating `mcp-agent` token), rotate/revoke lifecycle, threat model.

## Evidence & tamper-evidence

- **[Audit Trail](Audit-Trail)** — SHA-256 event chain + hourly OpenTimestamps anchoring + full re-walk verify (with wall-vs-monotonic clock-anomaly detection) + `.ots` bundle export.
- **[Event Schema](Event-Schema)** — standard `agent_type` values and data keys (Ghostwriter-compatible).

## SSH / VPS engagement

- **[SSH & Session Replay](SSH-and-Replay)** — how RedLog handles jumping to a remote host: interactive-ssh pivot detection, full-session replay from the `.cast` file, per-command replay drawer.
- **[VPS Deployment](VPS-Deployment)** — deploy the shell hook to a remote box via `hooks/vps-deploy.sh` + reverse-tunnel so remote commands land in the local chain.

## Privacy

- **[Hook Privacy](Hook-Privacy)** — the two gates the Claude Code hook checks before logging (recording state + cwd exclusion list), managed from Settings ▸ 整合.

## Agent skills

- **[redlog-pentest skill](Skill-redlog-pentest)** — drop-in Claude Code skill. Copy to `~/.claude/skills/`.

## Project ops

- **[Releasing](Releasing)** — two-phase cross-platform release via GitHub Actions.
- **[Release Checklist](Release-Checklist)** — the QA passes every tag must run through before push.
- **[FAQ](FAQ)** — common issues: hook not logging, chain verify BROKEN, drift alerts.
- **[codex-tools.json](https://github.com/guan4tou2/REDLOG/blob/main/docs/codex-tools.json)** — OpenAI function-calling schema.

---

*This wiki mirrors [`docs/`](https://github.com/guan4tou2/REDLOG/tree/main/docs) in the repo.*
