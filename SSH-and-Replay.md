# SSH and Session Replay

- **Recording a remote session.** `redlog-session -- ssh user@host` records one interactive session: [docs/external-session-recording.md](https://github.com/guan4tou2/REDLOG/blob/main/docs/external-session-recording.md).
- **Tunnels.** RedLog no longer writes `pivot` events, and the pivot detector this page used to describe was deleted. The Timeline reads tunnels (`ssh -L/-R/-D`, `chisel`, `ligolo-ng`, `socat`, `sshuttle`) from the recorded command lines and draws them as intervals. It says what the operator ran, not whether the tunnel carried traffic. See [docs/ARCHITECTURE.md](https://github.com/guan4tou2/REDLOG/blob/main/docs/ARCHITECTURE.md) and the tunnel section of [docs/UIUX-STANDARD.md](https://github.com/guan4tou2/REDLOG/blob/main/docs/UIUX-STANDARD.md).
- **Replay.** The built-in terminal records asciinema `.cast` files; replay is described in [docs/USER-GUIDE.md](https://github.com/guan4tou2/REDLOG/blob/main/docs/USER-GUIDE.md).

The repository's `docs/` folder is the single source of truth; this wiki only points to it. See [Home](Home).
