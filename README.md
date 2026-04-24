# AI Agent Preinstalled Tools

This repository records a small baseline of command line tools preinstalled on my development machines so AI coding agents such as OpenAI Codex, Claude Code, GitHub Copilot, and similar assistants can inspect, edit, test, and debug projects more efficiently.

The goal is not to define a universal environment. It is a practical checklist for tools that make agent workflows smoother: fast search, readable diffs, structured data parsing, build/test helpers, shell linting, containers, and low-level debugging utilities.

## Baseline Tools

### File Search and Code Reading

- `rg` / `ripgrep` for fast text search
- `fd` for fast file discovery
- `bat` for syntax-highlighted file viewing
- `tree` for quick project structure inspection

### Git and Review

- `git`
- `gh` for GitHub operations
- `delta` for readable diffs
- `diffstat` for concise patch summaries

### Structured Data and Text Processing

- `jq` for JSON
- `yq` for YAML
- `sed`, `awk`, `grep`, `find`, `xargs`
- `sponge` and other `moreutils` helpers

### Build and Runtime Tooling

- `make`
- `cmake`
- `ninja`
- `gcc` / `g++`
- `clang` / `clang++`
- `pkg-config`
- Python with `pip`, `uv`, and Conda
- Node.js with `npm` / `npx`
- Go
- Rust with `cargo` / `rustc`

### Shell and Automation

- `shellcheck`
- `shfmt`
- `just`
- `entr`
- `tmux`

### Containers and Debugging

- Docker and Docker Compose
- `strace`
- `ltrace`
- `gdb`
- `valgrind`
- `perf`
- `lsof`
- `ss`
- `nc`
- `nmap`

### Download and Archive Utilities

- `curl`
- `wget`
- `aria2c`
- `tar`
- `zip` / `unzip`
- `gzip`
- `xz`
- `zstd`

## Notes

On Ubuntu, some package names expose different command names by default:

- `fd-find` installs `fdfind`; this environment provides a `fd` symlink.
- `bat` installs `batcat`; this environment provides a `bat` symlink.

Keeping these common command names available reduces friction for AI agents and shell snippets that assume the upstream tool names.

## Quick Setup

For Debian-based systems, install the baseline tools with:

```bash
sudo apt install -y ripgrep fd-find bat git gh git-delta diffstat jq yq moreutils make cmake ninja-build gcc g++ clang pkg-config python3 python3-pip python3-venv pipx nodejs npm golang-go cargo rustc shellcheck shfmt just entr tmux docker.io docker-compose-v2 strace ltrace gdb valgrind linux-tools-common lsof iproute2 netcat-openbsd nmap curl wget aria2 unzip zip tar gzip xz-utils zstd sqlite3
```
