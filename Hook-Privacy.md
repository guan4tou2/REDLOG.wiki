# Hook Privacy

The Claude Code PostToolUse hook this page used to describe no longer records Bash calls. AI conversations are recorded by the Claude Code and Codex transcript tailers:

- A tailer reads only sessions whose working directory you added for the project in **Settings ▸ AI agent capture**, after you enable recording for that project.
- A `.redlog-app-root` marker and the shared `excludedPaths` list stay exclusions; they never grant access.
- While recording is paused or the source is disabled, nothing is stored, and nothing is filled in afterwards.

The optional Claude Code cause bridge (off by default, not on Windows) adds hooks to Claude Code's settings that only export the tool call's id into the Bash command's shell; they record nothing themselves.

Details: [docs/agent-integration.md](https://github.com/guan4tou2/REDLOG/blob/main/docs/agent-integration.md) and [docs/USER-GUIDE.md](https://github.com/guan4tou2/REDLOG/blob/main/docs/USER-GUIDE.md).

The repository's `docs/` folder is the single source of truth; this wiki only points to it. See [Home](Home).
