---
name: claude-sandbox
description: Use when Fei asks to set up, reinstall, troubleshoot, or extend the `claude-sandbox` Docker launcher that runs Claude Code with `--dangerously-skip-permissions` inside a container. Covers: why the flag is blocked on host, the UID-1000 `node`-user requirement, how to reuse the launcher across projects, how `claude -c` session resume works via path-preserving mounts, how multi-folder VS Code `.code-workspace` files extend the mount set, how to add extra tools to the image, and the known macOS gotchas.
---

# Claude Sandbox (Docker) Launcher

Fei runs Claude Code in a Docker sandbox so she can use `--dangerously-skip-permissions` (no permission prompts) without exposing her host. The launcher is installed once at `~/.local/bin/claude-sandbox` and works from any project directory.

## Why the sandbox exists

- `claude --dangerously-skip-permissions` refuses to run as root on an unsandboxed host (intended behavior — confirmed in Anthropic's GitHub issue #3490).
- It also refuses to run as root *inside* a container. The fix is a non-root user with UID 1000.
- The `node:22-bookworm` base image already ships a `node` user at UID 1000 — reuse it, don't `useradd` a new one (UID collision).

## Quick usage (from any directory)

```bash
claude-sandbox           # fresh session in current dir
claude-sandbox -c        # resume last session in current dir
claude-sandbox --rebuild # force a Docker image rebuild (e.g. after CLI update)
claude-sandbox ~/some/other/project    # run in a specific dir
claude-sandbox -c --model opus         # extra flags pass through to claude
```

Any arg that isn't a recognized launcher flag or a directory path is forwarded to `claude`.

## Installation (from scratch on a new Mac)

1. Docker Desktop installed and running.
2. Drop the launcher at `~/.local/bin/claude-sandbox` (Fei's `~/.local/bin` is already in PATH). The full script is reproduced below under "Launcher source".
3. `chmod +x ~/.local/bin/claude-sandbox`.
4. First run builds the image (~2 min): `claude-sandbox`.

## How session resume works

Claude Code stores session transcripts in `~/.claude/projects/<escaped-absolute-path>/`. The escape converts `/Users/feiwu/Documents/…/MyProject` to `-Users-feiwu-Documents-…-MyProject`.

**For `claude -c` to find prior sessions, the container must see the project at the same absolute path the host uses.** The launcher therefore mounts `$PWD:$PWD` (path-preserving) — not `$PWD:/workspace`.

This also means `~/.claude/` must be mounted (so the transcript file is accessible to both host and container), and `~/.claude.json` must be mounted as a separate file (login + top-level config lives there, not inside `~/.claude/`).

## Mounts summary

| Host path | Container path | Mode | Purpose |
|---|---|---|---|
| `~/.claude/` | `/home/node/.claude/` | rw | memory, settings, session transcripts, project state |
| `~/.claude/` | `$HOME/.claude/` (host-absolute, e.g. `/Users/feiwu/.claude/`) | rw | **second mount of the same dir** so the absolute paths stored in `plugins/installed_plugins.json` and `plugins/known_marketplaces.json` resolve inside the container — without this, plugin-namespaced skills (`superpowers:*`, `frontend-design:*`, `expo:*`) silently fail to load |
| `~/.claude.json` | `/home/node/.claude.json` | rw | login token + top-level config (**must be a file**, not a dir — the launcher `touch`es it first) |
| `$PROJECT_PATH` | `$PROJECT_PATH` (same) | rw | workspace; same path so `claude -c` works |
| each folder in `*.code-workspace` | same absolute path | rw | sibling repos when a VS Code multi-folder workspace file lives in the project dir or its parent (conditional) |
| `~/Desktop/` | `~/Desktop/` (host-absolute, e.g. `/Users/feiwu/Desktop/`) | ro | macOS Desktop, so screenshots saved there can be read inside the sandbox — reference them by their full `/Users/...` path (drag-and-drop into the terminal inserts exactly that) (conditional) |
| `~/.gitconfig` | `/home/node/.gitconfig` | ro | git user.name / user.email (conditional: only if file exists on host) |
| `~/.ssh/` | `/home/node/.ssh/` | ro | SSH key + known_hosts for `git push` over SSH (conditional) |
| `~/.cache/huggingface/` | `/home/node/.cache/huggingface/` | rw | HF CLI token (`token`, `stored_tokens`) + hub cache; rw so `hf login` and uploads work (conditional) |
| env `HF_TOKEN` | env `HF_TOKEN` | — | forwarded only if set on host (conditional) |
| env `HUGGING_FACE_HUB_TOKEN` | env `HUGGING_FACE_HUB_TOKEN` | — | forwarded only if set on host (conditional) |

Credential mounts are gated by `[[ -f ... ]]` / `[[ -d ... ]]` checks so a fresh Mac without git or HF set up won't fail to launch — those mounts just won't appear.

## Multi-folder VS Code workspaces

If a `*.code-workspace` file lives in the project directory or one level up (the typical layout: workspace at the parent dir, repos as siblings), the launcher parses its `folders` array with `python3` and adds an extra `-v <abs>:<abs>` mount for every folder it lists. Paths can be relative (resolved against the workspace file's directory) or absolute. The project itself is skipped (already mounted), and any folder that doesn't exist on disk is silently skipped.

Example: `inventaire_workspace.code-workspace` at `/Users/feiwu/Documents/projects/inventaire/` listing `inventaire_frontend`, `data_analysis`, `nextjs-dashboard`, `inventaire_backend` → running `claude-sandbox` from any of those four repos mounts the other three at the same absolute paths inside the container, so you can `cd ../data_analysis` and have it just work.

The parser uses Python's strict `json` module — JSONC comments will cause parsing to silently fail (no extra mounts). Detection prefers the project dir, then its parent; first `*.code-workspace` match wins.

## Adding extra tools to the image

The Dockerfile is embedded in the launcher as a heredoc. To add a tool (e.g. `jq`, `pandoc`, `ffmpeg`), edit `~/.local/bin/claude-sandbox`, append to the `apt-get install` line, and run:

```bash
claude-sandbox --rebuild
```

If a tool isn't in Debian's apt, install it via `npm install -g` (for node CLIs) or `pip install --user` (for Python — but the image isn't configured with a non-root Python env; prefer apt or a second stage). For Python data-science work, consider basing on `python:3.12-slim` and adding Node separately, or run Python inside the workspace via `python3 -m venv`.

## Known gotchas

- **Docker daemon not running** → Launcher checks `docker info` first and exits with a clear message.
- **First run asks for login** → `claude login` inside the container; token saves to the mounted `~/.claude.json`, persists across containers.
- **`claude -c` can't find the session** → Check the launch directory matches the directory where the session was originally created (path-preserving mount is the key).
- **Image stale after CLI release** → `claude-sandbox --rebuild`.
- **Plugin skills don't load** (`/superpowers:*`, `/frontend-design:*`, `/expo:*` missing inside the sandbox) → Claude stores the plugin install location as a host-absolute path (e.g. `/Users/feiwu/.claude/plugins/cache/...`) in `~/.claude/plugins/installed_plugins.json` and `known_marketplaces.json`. The fix is the second `~/.claude` mount at the host-absolute path (already in the launcher source below). Project-local skills under `~/.claude/skills/` still load without it because they're discovered by directory scan, not by absolute path lookup.
- **"Auto-update failed · Native installation exists but ~/.local/bin is not in your PATH"** banner on launch → harmless: Claude's in-container auto-updater is trying to write to ephemeral container storage (`/home/node/.local/bin`) that vanishes on exit. The launcher sets `DISABLE_AUTOUPDATER=1` to silence it; CLI updates happen via `claude-sandbox --rebuild`, which rebuilds the image with the latest npm version.
- **UID mismatch warnings on Linux** (not macOS) — Docker Desktop on macOS virtualises the mount FS so permissions just work. On Linux, map `--user $(id -u):$(id -g)` instead of relying on UID 1000.
- **Don't push the image to a registry** — the auth token is mounted, not baked in, but the image build pulls Claude Code from npm which may include telemetry defaults; safer to keep it local.

## Launcher source

Full content of `~/.local/bin/claude-sandbox` — reproduce verbatim if recreating on a new machine:

```bash
#!/usr/bin/env bash
# claude-sandbox — launch Claude Code in a Docker container with permissions
# bypassed, mounted on the current (or given) project directory.

set -euo pipefail

IMAGE="claude-sandbox"
REBUILD=0
PROJECT_PATH=""

CLAUDE_ARGS=()
for arg in "$@"; do
  case "$arg" in
    --rebuild) REBUILD=1 ;;
    /*|~/*|./*|../*)
      if [[ -z "$PROJECT_PATH" && -d "${arg/#~/$HOME}" ]]; then
        PROJECT_PATH="${arg/#~/$HOME}"
      else
        CLAUDE_ARGS+=("$arg")
      fi
      ;;
    *) CLAUDE_ARGS+=("$arg") ;;
  esac
done

PROJECT_PATH="${PROJECT_PATH:-$PWD}"
PROJECT_PATH="$(cd "$PROJECT_PATH" && pwd -P)"

if ! docker info >/dev/null 2>&1; then
  echo "Docker daemon is not running. Start Docker Desktop and retry." >&2
  exit 1
fi

if [[ "$REBUILD" -eq 1 ]] || ! docker image inspect "$IMAGE" >/dev/null 2>&1; then
  echo ">> building $IMAGE ..."
  docker build -t "$IMAGE" - <<'DOCKERFILE'
FROM node:22-bookworm
RUN apt-get update && apt-get install -y --no-install-recommends \
    ripgrep poppler-utils git ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*
RUN npm install -g @anthropic-ai/claude-code
USER node
WORKDIR /home/node
ENTRYPOINT ["claude", "--dangerously-skip-permissions"]
DOCKERFILE
fi

touch "$HOME/.claude.json"

CRED_ARGS=()
[[ -f "$HOME/.gitconfig" ]] && CRED_ARGS+=(-v "$HOME/.gitconfig:/home/node/.gitconfig:ro")
[[ -d "$HOME/.ssh" ]] && CRED_ARGS+=(-v "$HOME/.ssh:/home/node/.ssh:ro")
[[ -d "$HOME/.cache/huggingface" ]] && CRED_ARGS+=(-v "$HOME/.cache/huggingface:/home/node/.cache/huggingface")
[[ -n "${HF_TOKEN:-}" ]] && CRED_ARGS+=(-e "HF_TOKEN=$HF_TOKEN")
[[ -n "${HUGGING_FACE_HUB_TOKEN:-}" ]] && CRED_ARGS+=(-e "HUGGING_FACE_HUB_TOKEN=$HUGGING_FACE_HUB_TOKEN")
[[ -d "$HOME/Desktop" ]] && CRED_ARGS+=(-v "$HOME/Desktop:$HOME/Desktop:ro")

WORKSPACE_FILE=""
for cand_dir in "$PROJECT_PATH" "$(dirname "$PROJECT_PATH")"; do
  for f in "$cand_dir"/*.code-workspace; do
    if [[ -f "$f" ]]; then
      WORKSPACE_FILE="$f"
      break 2
    fi
  done
done

WORKSPACE_MOUNTS=()
if [[ -n "$WORKSPACE_FILE" ]]; then
  WS_DIR="$(dirname "$WORKSPACE_FILE")"
  while IFS= read -r folder_rel; do
    [[ -z "$folder_rel" ]] && continue
    if [[ "$folder_rel" = /* ]]; then
      folder_abs="$folder_rel"
    else
      folder_abs="$WS_DIR/$folder_rel"
    fi
    folder_abs="$(cd "$folder_abs" 2>/dev/null && pwd -P)" || continue
    [[ "$folder_abs" == "$PROJECT_PATH" ]] && continue
    WORKSPACE_MOUNTS+=(-v "$folder_abs:$folder_abs")
  done < <(python3 - "$WORKSPACE_FILE" <<'PYEOF'
import json, sys
try:
    with open(sys.argv[1]) as f:
        data = json.load(f)
    for folder in data.get("folders", []):
        p = folder.get("path", "")
        if p:
            print(p)
except Exception:
    pass
PYEOF
)
  if (( ${#WORKSPACE_MOUNTS[@]} > 0 )); then
    echo ">> mounting $(( ${#WORKSPACE_MOUNTS[@]} / 2 )) extra folder(s) from $(basename "$WORKSPACE_FILE")"
  fi
fi

exec docker run -it --rm \
  -e DISABLE_AUTOUPDATER=1 \
  -v "$HOME/.claude:/home/node/.claude" \
  -v "$HOME/.claude:$HOME/.claude" \
  -v "$HOME/.claude.json:/home/node/.claude.json" \
  -v "$PROJECT_PATH:$PROJECT_PATH" \
  ${CRED_ARGS[@]+"${CRED_ARGS[@]}"} \
  ${WORKSPACE_MOUNTS[@]+"${WORKSPACE_MOUNTS[@]}"} \
  -w "$PROJECT_PATH" \
  "$IMAGE" ${CLAUDE_ARGS[@]+"${CLAUDE_ARGS[@]}"}
```

## Uninstall

```bash
rm ~/.local/bin/claude-sandbox
docker rmi claude-sandbox
```

The `~/.claude/` config is untouched by uninstall — only the launcher and image go away.
