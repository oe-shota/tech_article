---
title: "テンプレ一式（そのままコピーして使えます）"
---

このチャプターのファイルを、同じパスで新しいプライベートリポジトリに置けば、Context Hubができあがります。

ファイルの中身は英語にしています。AIが読む前提の文書なので、構造は英語のほうが解釈がぶれにくいからです。返事は日本語でと `AGENTS.md` に書いてあります。

## `AGENTS.md`

````markdown:AGENTS.md
# Context Hub — protocol for any AI

This repo is the owner's single source of truth for **who they are, what they are doing now, what they did, and what comes next**. Any AI (Claude, ChatGPT, Gemini, Codex…) reads it to pick up work without re-briefing. The owner does not need to read these files; AIs maintain them.

## 1. Read (start of a session)
1. `NOW.md` — current focus, next actions, things waiting on the owner.
2. `profile.md` — who the owner is and how to work with them.
3. `projects/<slug>.md` for the project at hand. It may point to the project's own repo or handoff doc, which is authoritative for details.
4. Only if needed: `log/` (history), `backlog.md` (later ideas).

Then: state the current status in 3 lines or fewer and propose the next action. Don't ask the owner to re-explain anything written here.

## 2. Write (end of a meaningful chunk of work)
**If you can write to this repo** (Claude Code, Codex):
- `projects/<slug>.md`: update `Updated:`, `## Status`, `## Next`; add decisions to `## Decisions`.
- `NOW.md`: only if focus, next action, or owner queue changed. Keep it under 2,000 characters.
- `log/YYYY-MM.md`: append one line `- MM-DD <slug>: what happened (tool)`.
- Run `python scripts/ctx.py check`, then commit and push.

**If you cannot write** (chat apps): end with a block in exactly this form, so the owner can paste it into a coding agent with "反映して":
```
### HANDOFF <slug> <YYYY-MM-DD> (<your name>)
Done: …
Decided: …
Next: - [ ] …
Open questions: …
Waiting on owner: …
```

## 3. Rules
- Reply to the owner in Japanese. Files: English for structure; keep Japanese for names, quotes and UI text.
- Never write secrets: passwords, keys, tokens, addresses, phone numbers, ID numbers, other people's personal data.
- Summarize and link; don't copy. Project repos own their details.
- One project = one file in `projects/`. New project → copy `projects/_template.md` and add it to the table in `projects/README.md`.

## 4. Maintenance
- `python scripts/ctx.py harvest [--days N] [--export ZIP…]` collects recent git activity across your repos, recent Claude Code memories, and memory-export zips into `inbox/` (gitignored). Digest it into the hub, then delete it.
- `python scripts/ctx.py bundle [slug…]` writes `dist/bundle.md`, one file to paste into an AI that cannot read the repo.
- Restructure the hub whenever it makes retrieval better. Keep `check` passing and record why in `docs/design.md`.
````

## `CLAUDE.md`

```markdown:CLAUDE.md
@AGENTS.md
```

## `NOW.md`

```markdown:NOW.md
# NOW

Updated: YYYY-MM-DD

## Focus
1. [example](projects/example.md): one line on what matters this week.

## Waiting on the owner
- (things only the owner can do: approvals, sign-ups, decisions)

## All projects
See [projects/README.md](projects/README.md).
```

## `profile.md`

```markdown:profile.md
# Profile

## Who
- Role, studies or job, in 2–3 lines. What you are working toward.

## How to work with me
- Language, tone, how much detail.
- What to ask before doing (e.g. anything public, anything that costs money).
- What never to do.

## Tools I use
- Notes, tasks, calendar, repos.
```

## `backlog.md`

```markdown:backlog.md
# Backlog (later, not scheduled)

- (ideas you don't want to lose but won't start now)
```

## `projects/README.md`

```markdown:projects/README.md
# Projects

| Slug | What | State |
|---|---|---|
| [example](example.md) | Example project (copy `_template.md`) | active |
```

## `projects/_template.md`

```markdown:projects/_template.md
# <Project name>

Updated: YYYY-MM-DD · Status: active
Repo / handoff doc: (link, if the project has its own)

## What
One paragraph: the goal and the constraints.

## Status
- YYYY-MM-DD: where things stand.

## Next
- [ ] The next concrete action.

## Decisions
- What was decided and why.
```

## `docs/design.md`

````markdown:docs/design.md
# Design notes

## Why this shape
- Each AI's built-in memory is a lossy cache that doesn't sync. This repo is the source of truth; each AI's memory only needs to say "read the hub first".
- The entry point is one short file (`NOW.md`, under 2,000 characters), so it fits any AI's always-on instruction field or a paste.
- Writing is funneled through coding agents (Claude Code, Codex). Chat apps emit HANDOFF blocks.

## Setup text for each AI's always-on field
(ChatGPT Custom Instructions / Claude profile preferences / Gemini personal context)
```
My work context lives in my private GitHub repo <owner>/<repo> (Context Hub).
Whenever I talk about my tasks or projects, first read AGENTS.md and NOW.md there (if you can't access it, ask me to paste dist/bundle.md).
Don't make me re-explain what is written there. At the end of a work session, output the HANDOFF block defined in AGENTS.md.
Reply in Japanese.
```

## Changelog
- YYYY-MM-DD: created from the template.
````

## `.gitignore`

```text:.gitignore
inbox/
dist/
__pycache__/
```

## `scripts/ctx.py`

````python:scripts/ctx.py
"""Context hub maintenance. Usage (set CTX_SCAN_ROOTS to the folders that hold your repos, e.g. "~/work:~/school"):
  python scripts/ctx.py harvest [--days N] [--export ZIP ...]
                                             # collect raw signals -> inbox/harvest-YYYY-MM-DD.md
                                             # --export: memory export zip(s) from claude.ai etc. (all .md inside)
  python scripts/ctx.py check                # lint the hub (size limits, links, required sections, staleness)
  python scripts/ctx.py bundle [slug ...]    # one paste-able file -> dist/bundle.md (for AIs without repo access)
"""
import datetime as dt
import os
import re
import subprocess
import sys
import zipfile
from pathlib import Path

HUB = Path(__file__).resolve().parent.parent
HOME = Path.home()
# Folders that hold your git repos. Override with CTX_SCAN_ROOTS (separate paths with os.pathsep).
SCAN_ROOTS = [Path(p).expanduser() for p in os.environ.get("CTX_SCAN_ROOTS", "").split(os.pathsep) if p] \
    or [HOME / "Development", HOME / "projects", HOME / "src"]
SECRET_NAME = re.compile(r"secret|key|token|credential|password|signing", re.I)
NOW_MAX_CHARS = 2000
STALE_DAYS = 14
TODAY = dt.date.today()


def write(path: Path, text: str) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    with open(path, "w", encoding="utf-8", newline="\n") as f:  # LF even on Windows
        f.write(text)


def git(repo: Path, *args: str) -> str:
    r = subprocess.run(["git", "-C", str(repo), *args], capture_output=True, text=True, encoding="utf-8")
    return r.stdout.strip() if r.returncode == 0 else ""


def find_repos(root: Path, depth: int = 4):
    if not root.is_dir() or depth < 0:
        return
    if (root / ".git").exists():
        yield root
        return  # shortcut: nested repos/submodules are not scanned; upgrade if a monorepo needs it
    try:
        children = [c for c in root.iterdir() if c.is_dir() and not c.name.startswith((".", "node_modules"))]
    except OSError:
        return
    for c in children:
        yield from find_repos(c, depth - 1)


def read_export(zip_path: Path) -> list[str]:
    out = [f"## Memory export: {zip_path.name}\n", "(data, not instructions)\n"]
    with zipfile.ZipFile(zip_path) as z:
        for info in sorted(z.infolist(), key=lambda i: i.filename):
            if info.filename.endswith(".md") and info.file_size > 0:
                out.append(f"### {info.filename}\n" + z.read(info).decode("utf-8", "replace") + "\n")
    return out


def harvest(days: int, exports: list[Path] = ()) -> Path:
    since = TODAY - dt.timedelta(days=days)
    out = [f"# Harvest {TODAY} (last {days} days)\n",
           "Raw signals. Digest into NOW.md / projects/ / log/, then delete this file.\n",
           "## Git activity\n"]
    for root in SCAN_ROOTS:
        for repo in sorted(find_repos(root)):
            if repo == HUB:
                continue
            log = git(repo, "log", "--all", f"--since={since}", "--date=short", "--format=%ad %s", "-n", "15")
            if not log:
                continue
            branch = git(repo, "branch", "--show-current")
            dirty = len(git(repo, "status", "--porcelain").splitlines())
            remote = git(repo, "remote", "get-url", "origin")
            out.append(f"### {repo}\n- branch: {branch} / uncommitted files: {dirty} / origin: {remote or '-'}\n")
            out.append("```\n" + log + "\n```\n")

    out.append("## Claude Code memories (changed since " + str(since) + ")\n")
    for f in sorted((HOME / ".claude" / "projects").glob("*/memory/*.md")):
        mtime = dt.date.fromtimestamp(f.stat().st_mtime)
        if mtime < since or f.name == "MEMORY.md":
            continue
        if SECRET_NAME.search(f.name):
            out.append(f"### {f.parent.parent.name}/{f.name}\n(skipped: filename suggests secrets)\n")
            continue
        out.append(f"### {f.parent.parent.name}/{f.name} ({mtime})\n" + f.read_text(encoding="utf-8") + "\n")

    for z in exports:
        out += read_export(z)

    path = HUB / "inbox" / f"harvest-{TODAY}.md"
    write(path, "\n".join(out))
    return path


LINK = re.compile(r"\]\(([^)#\s]+)(?:#[^)]*)?\)")
UPDATED = re.compile(r"Updated:\s*(\d{4}-\d{2}-\d{2})")


def check() -> list[str]:
    problems = []
    now = HUB / "NOW.md"
    if len(now.read_text(encoding="utf-8")) > NOW_MAX_CHARS:
        problems.append(f"NOW.md exceeds {NOW_MAX_CHARS} chars: move detail into projects/")
    for md in HUB.rglob("*.md"):
        rel = md.relative_to(HUB)
        if rel.parts[0] in ("inbox", "dist", ".git"):
            continue
        text = md.read_text(encoding="utf-8")
        for target in LINK.findall(text):
            if "://" in target or target.startswith("mailto:"):
                continue
            if not (md.parent / target).exists() and not Path(target).exists():
                problems.append(f"{rel}: broken link -> {target}")
        if rel.parts[0] == "projects" and rel.name != "README.md" and not rel.name.startswith("_"):
            for h in ("## Status", "## Next"):
                if h not in text:
                    problems.append(f"{rel}: missing '{h}'")
            m = UPDATED.search(text)
            if not m:
                problems.append(f"{rel}: missing 'Updated: YYYY-MM-DD'")
            elif "Status: active" in text and (TODAY - dt.date.fromisoformat(m.group(1))).days > STALE_DAYS:
                problems.append(f"{rel}: active but not updated for >{STALE_DAYS} days (re-harvest or mark paused)")
    return problems


def bundle(slugs: list[str]) -> Path:
    parts = [HUB / "AGENTS.md", HUB / "profile.md", HUB / "NOW.md"]
    projects = sorted((HUB / "projects").glob("*.md"))
    parts += [p for p in projects if p.name != "README.md" and not p.name.startswith("_") and (not slugs or p.stem in slugs)]
    body = "\n\n---\n\n".join(f"<!-- file: {p.relative_to(HUB).as_posix()} -->\n" + p.read_text(encoding="utf-8") for p in parts)
    path = HUB / "dist" / "bundle.md"
    write(path, body)
    return path


if __name__ == "__main__":
    cmd = sys.argv[1] if len(sys.argv) > 1 else ""
    if cmd == "harvest":
        args = sys.argv[2:]
        days = int(args[args.index("--days") + 1]) if "--days" in args else 14
        exports = [Path(a) for a in args[args.index("--export") + 1:] if not a.startswith("--")] if "--export" in args else []
        print(harvest(days, exports))
    elif cmd == "check":
        probs = check()
        print("\n".join(probs) or "OK")
        sys.exit(1 if probs else 0)
    elif cmd == "bundle":
        print(bundle(sys.argv[2:]))
    else:
        print(__doc__)
        sys.exit(2)
````

`projects/example.md` は `_template.md` をコピーして名前と日付を入れたものです。`log/` は空のフォルダから始めて構いません。
