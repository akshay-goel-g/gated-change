---
name: install
description: Install the gated-change kit into the current git repository as .pipeline/, then walk through the five setup questions. Use when the user wants to set up gated-change in a project.
---

# Install gated-change into this repository

You are installing the kit into the user's **current git repository**. This plugin contains only
skills and no kit files: the kit is downloaded from a tagged release of the public repository,
`https://github.com/akshay-goel-g/gated-change`, with `git fetch`, and copied to `.pipeline/` in the
project, which is what step 1 of the project README describes. The download is the only network
request, and nothing from the user's project is sent anywhere.

Work through these in order and stop at the first failure.

## 1. Check the preconditions

Run, from the project root:

```bash
git rev-parse --show-toplevel
test -e .pipeline && echo "EXISTS" || echo "absent"
```

- If this is not a git repository, stop and tell the user: the kit reads git history.
- If `.pipeline` already exists, stop. Tell the user to run `/gated-change:update` instead.

## 2. Say what will be written, then ask

This skill may be started from a plain request such as "install the pipeline kit". Whatever started it,
**do not copy or write anything until the user has said yes to this step.** Tell them plainly what the next
steps do, then wait:

- Downloads the kit with `git fetch` at the pinned commit `fca0b4a6df423047a130caea2f93ada3690692ab` (release v1.0.3) of github.com/akshay-goel-g/gated-change (needs network access) and copies it to `.pipeline/` (about 70 files). It then runs bash scripts from that download, so say which repository and commit it is.
- Creates `.pipeline/project/` from the templates and an empty `.pipeline/ledger.jsonl`.

Two later steps change files **outside** `.pipeline/`. Ask separately for each, and only run it on a yes:

- `bash .pipeline/tools/install-hook.sh` writes `.git/hooks/pre-push`.
- `bash .pipeline/tools/install-claude-hook.sh` merges a reminder hook and a Stop hook (blocks "done" while a T3/T4 change fails compliance; `PIPELINE_STOP_HOOK=off` disables it) into `.claude/settings.json`.

## 3. Copy the kit

```bash
KIT_SRC="$(mktemp -d)"
PIN=fca0b4a6df423047a130caea2f93ada3690692ab  # release v1.0.3, full commit hash
git init --quiet "$KIT_SRC/kit" && git -C "$KIT_SRC/kit" fetch --quiet --depth 1 https://github.com/akshay-goel-g/gated-change "$PIN" && git -C "$KIT_SRC/kit" -c advice.detachedHead=false -c core.autocrlf=false checkout --quiet FETCH_HEAD && [ "$(git -C "$KIT_SRC/kit" rev-parse HEAD)" = "$PIN" ] || { rm -rf "$KIT_SRC"; echo "could not download the pinned kit" >&2; false; }
mkdir .pipeline
for d in core tools templates examples; do cp -R "$KIT_SRC/kit/$d" ".pipeline/$d"; done
for f in README.md VERSION LICENSE NOTICE CHANGELOG.md; do cp "$KIT_SRC/kit/$f" ".pipeline/$f"; done
rm -rf "$KIT_SRC"
find .pipeline -type f \( -name '*.sh' -o -name 'pre-push' -o -name '*.lock' -o -name 'models.conf' -o -path '*/templates/agents/*.md' \) | while read -r f; do tr -d '\r' < "$f" > "$f.lf" && cat "$f.lf" > "$f" && rm -f "$f.lf"; done
mkdir -p .pipeline/project && cp -R .pipeline/templates/project/. .pipeline/project/
touch .pipeline/ledger.jsonl
```

The download is pinned to one exact commit and checked after fetching; there is no override.
The `find` line strips carriage returns from the scripts, the gate-agent definitions and `models.conf`, so a download made on a machine whose Git
converts line endings does not leave bash scripts that fail with `$'\r': command not found`. It changes nothing where they are already LF.

## 4. Answer the five questions

The shipped `.pipeline/project/surfaces.conf` describes a browser extension. **Until it describes the
user's project, every change routes T0 and no gate is ever required.** Ask the user these, then edit the
file with their answers (one line per answer, format `T4::(^|/)auth/::Authentication, silent when wrong`):

1. What here, if it broke, would fail **silently**? (trust surfaces, T4)
2. What platforms must every change work on? (targets)
3. What can a user do that they can never undo? (the T4 boundary)
4. Where do secrets and credentials live? (continuous security checks)
5. What accumulates without a documented limit? (scale ceilings)

`.pipeline/examples/surfaces/` has ready-made files for a web app, a REST API, a Chrome extension, a
library or CLI, and a data pipeline. Offer the closest one as a starting point.

## 5. Check it is on

```bash
bash .pipeline/tools/status.sh
```

Read the output to the user. Then, with their yes, run the two enforcement installers from step 2.

## 6. Commit the kit on its own

Suggest `git add .pipeline && git commit -m "Add gated-change"` **before** any real work, so `status.sh`
counts unrouted work from that commit. Do not commit for the user unless they ask.
