# VPS Deployment

`hooks/vps-deploy.sh` was disabled and then removed in v0.19.0 ([release notes](https://github.com/guan4tou2/REDLOG/blob/main/docs/RELEASE-v0.19.0.md)).

To record a shell on another host, use one of these:

- `redlog-session -- ssh user@host` records one interactive session from your own terminal: [docs/external-session-recording.md](https://github.com/guan4tou2/REDLOG/blob/main/docs/external-session-recording.md).
- A shell inside a container (Exegol, Kali Docker) records through a shared spool folder: [docs/container-capture.md](https://github.com/guan4tou2/REDLOG/blob/main/docs/container-capture.md).

The repository's `docs/` folder is the single source of truth; this wiki only points to it. See [Home](Home).
