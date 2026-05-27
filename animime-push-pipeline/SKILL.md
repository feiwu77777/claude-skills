---
name: animime-push-pipeline
description: Use when pushing changes from the animime_model project to GitHub and/or Hugging Face. Covers the three-repo layout (GitHub code, HF Space, HF Model), which changes go where, the two clones on disk, and the gotchas (training-in-progress, divergent histories, write token scope).
---

# animime Push Pipeline

## Three remotes, three purposes

| Remote | What it holds | How it's updated |
|---|---|---|
| **GitHub** (`github.com/feiwu77777/animime_model`) | Canonical source of truth for code — all subfolders (`src/`, `configs/`, `docs/`, `tests/`, `hf_handler/`, `data/` gitignored, etc.) | `git push origin main` from `animime_model/` |
| **HF Space** (`huggingface.co/spaces/feiwu77777/animime-training`) | Subset of code needed to run training on HF's T4 GPU: `src/`, `configs/`, `requirements.txt`, plus Space-only files `app.py` (Gradio entry), `.gitattributes`, Space `README.md` | Push to the Space's own git repo (see below) |
| **HF Model** (user-provided, e.g. `feiwu77777/animime-model`) | Trained checkpoints (`best_model.pth`) | **Auto-pushed** from `src/train.py` at end of training when `push_to_hub=true`. No manual push needed. |

## Two clones on disk

```
~/Documents/projects/animime/
└── animime_model/              # GitHub clone  → remote: origin (GitHub)
    └── animime-training/       # HF Space clone (nested, gitignored by outer repo)
                                #                → remote: origin (HF Space)
```

- `animime_model/` is the primary dev repo. Do all editing here.
- `animime-training/` lives **inside** `animime_model/` but is its own independent git repo (its `.git/` is separate). The outer repo has `/animime-training/` in `.gitignore` so it's never tracked there.
- Both clones' remotes are named `origin` — which `origin` you're talking to depends on which directory you're in.
- Histories are unrelated — `git log` in one won't show commits from the other.
- Full project layout documented in `docs/REPO_LAYOUT.md`.

## Normal push flow (preferred — uses the nested clone)

After editing files in `animime_model/`:

```bash
# 1. Commit and push to GitHub (canonical)
cd ~/Documents/projects/animime/animime_model
git add -- <specific files>
git commit -m "..."
git push origin main

# 2. Mirror the changed files into the Space clone
cd animime-training
git pull                         # make sure we're current with the Space
cp ../src/train.py src/train.py
cp ../src/config.py src/config.py
cp ../configs/base.yaml configs/base.yaml
cp ../requirements.txt requirements.txt
# …only copy files that actually changed AND that the Space needs

# 3. Commit + push to the Space
git add -- <files>
git commit -m "..."
git push origin main             # origin here = HF Space
```

Files the Space needs: `src/**`, `configs/**`, `requirements.txt`. Files the Space does **not** need and must not be copied: `data/`, `docs/`, `hf_handler/`, `tests/`, `.env.example`, or the GitHub `README.md` (the Space has its own).

Files only the Space has (never delete): `app.py`, `.gitattributes`, the Space's `README.md`.

## Alternate push flow (from within animime_model/ as a second remote)

Only use this if the nested clone is unavailable. Histories are unrelated, so plain `git push hf main` fails — go through a temp branch:

```bash
cd ~/Documents/projects/animime/animime_model
git remote add hf https://huggingface.co/spaces/feiwu77777/animime-training  # one-time
git fetch hf
git checkout -b hf-sync hf/main
git checkout main -- <only the files the Space should get>
git commit -m "..."
git push hf hf-sync:main
git checkout main
git branch -D hf-sync
```

This preserves the Space's existing files (`app.py` etc.) because we branched from `hf/main` and only layered on the touched files.

## Authentication

- GitHub: whatever credential helper is already working for `origin`.
- HF: `huggingface-cli login` once writes a token to `~/.cache/huggingface/token`. Same token is used by git over HTTPS for `huggingface.co/...` URLs. Verify with `huggingface-cli whoami`. Token must have **write** scope to push. `cat ~/.cache/huggingface/token` reveals the value if needed for a Space secret.

## Critical gotchas

1. **Pushing to the Space kills any running training.** The Space rebuilds on every push. `best_model.pth` only reaches the HF Model repo at end-of-training via `push_to_hub`. If training is in progress, **wait for it to finish** (or accept losing the run) before pushing. Check via the Space's **Logs** tab or the "Running on T4/CPU/…" badge.

2. **Space secrets are not in git.** `WANDB_API_KEY`, `HF_TOKEN`, etc. must be set in Settings → Variables and secrets on the Space web UI before any run that needs them. A missing secret causes `wandb.init()` (or similar) to crash at startup, not at push time.

3. **Never force-push to the Space** unless you truly know what you're deleting. Force-push from `animime_model/` would wipe `app.py` and break the Gradio entry point.

4. **Don't push `data/` or large artifacts to the Space.** It's gitignored in `animime_model/` for a reason; the Space uses HF datasets over the network, not local files.

5. **`.env.example` is safe to commit** (placeholder values only). Actual `.env` files are gitignored. HF tokens and W&B keys must never land in git — verify with `grep -rE 'hf_[A-Za-z0-9]{20,}|wandb\.ai/authorize' .` before committing if unsure.

6. **Divergent histories between the two clones are expected** — same change will have different commit SHAs on GitHub vs HF. That's fine. Track logical changes, not SHAs.

## Quick reference

| Task | Command |
|---|---|
| Check HF login | `huggingface-cli whoami` |
| See Space's latest commit | `cd animime-training && git log --oneline -5` |
| Refresh Space clone | `cd animime-training && git pull` |
| Push code to GitHub | `git push origin main` (from `animime_model/`) |
| Push code to HF Space | mirror into `animime-training/`, commit, `git push origin main` there |
| Push checkpoint to HF Model | nothing — `src/train.py` handles it when `cfg.push_to_hub=true` |
