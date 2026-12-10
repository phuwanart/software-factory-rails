# Docs System Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Installing the factory also installs taskido's docs-first system (docs templates, docs-aware agents, protected planning docs, optional git flow) plus `factory/bin/issues` to open one issue per planned task.

**Architecture:** Generic templates live in `templates/docs/`; `INSTALL.md` copies them, drafts their content from the target app's code, and asks about git flow. Four agents get taskido's docs edits verbatim. One new stdlib Python script talks to `git` and `gh`.

**Tech Stack:** Markdown prompts, Python 3.10 stdlib (`unittest`), `gh`, `git`.

**Spec:** `docs/superpowers/specs/2026-12-10-docs-system-design.md`

**Reference implementation:** `/Users/phuwanart/Projects/taskido` — `docs/`, `CLAUDE.md`, `.claude/agents/`, commits `8da0b14`, `c1d1156`, `f76828e`. Use `/usr/bin/diff` (a shell function shadows `diff`).

## Global Constraints

- `INSTALL.md` in English; `README.md`, `DESIGN.md` in Thai with technical terms verbatim.
- Scripts: Python 3.10 stdlib only, style of `factory/bin/route` (`FACTORY`, `CONFIG`, `die()`, `main(argv)`).
- Agents: don't change structure, file names, first-line formats, one-line replies, or frontmatter.
- Don't change `SKILL.md`, `factory/bin/job`, `factory/bin/route`, `factory/dashboard.html`.
- Planning docs = `docs/requirement.md`, `docs/design/*`, `docs/adr/*`, `docs/tasks/*`.
- Task issue title: `M<n>-T<k>: <summary>`. Task heading in a task file: `## M<n>-T<k> — <summary>` (em dash).
- No issue number is written back into docs; templates have no `- Issue:` line and no `(issue #n)`.
- Commits: one short sentence starting with a verb, ending with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Review Focus

1. `gh issue list --search` is fuzzy: `M1-T1` also matches `M1-T10`/`M11-T1` → filter `title.startswith(f"{id}:")` (test in Task 1).
2. Task file exists locally but not on `origin/<base>` → refuse, create nothing (test in Task 1).
3. Running `issues` twice creates no duplicates (test in Task 1).
4. Task file with no matching headings, or wrong milestone arg (`m4`, `4`) → clear error, exit 1 (test in Task 1).
5. Installer leaves `<...>` placeholders in drafted docs → Verify step greps for them (Task 4).

---

### Task 1: `factory/bin/issues`

**Files:**
- Create: `factory/bin/issues` (executable, `#!/usr/bin/env python3`, module docstring = usage like `route`)
- Test: `test/test_issues.py`

**Interfaces:**
- Produces: CLI `issues <milestone> [--dry-run]`; output lines `created #<n> <id>`, `exists #<n> <id>`, `would create <id>`.
- Module functions (tests import the script via `importlib.machinery.SourceFileLoader("issues", "factory/bin/issues")`):
  - `parse_tasks(text: str, milestone: str) -> list[tuple[str, str, str]]` — `(task_id, summary, entry)`; entry = heading through the line before the next `## ` heading (or EOF), stripped.
  - `run(cmd: list[str]) -> str` — `subprocess.run(check=True, capture_output=True, text=True).stdout`; tests patch this.
  - `main(argv: list[str]) -> None`

Behaviour of `main`:
1. Milestone must match `^M\d+$`, else `die("usage: issues M<n> [--dry-run]")`.
2. `run(["git", "fetch", "origin", base])`, then `run(["git", "show", f"origin/{base}:docs/tasks/{m}.md"])`; on `CalledProcessError` → `die(f"docs/tasks/{m}.md isn't on origin/{base}: merge the plan first")`. Parse **that** text, not the local file.
3. No tasks parsed → `die(f"no '## {m}-T<k> — <summary>' headings in docs/tasks/{m}.md")`.
4. Per task: `run(["gh","issue","list","--state","all","--search",f"{id} in:title","--json","number,title"])`, JSON-parse, first item whose title starts with `f"{id}:"` → print `exists`. Else dry-run → `would create`; else `gh issue create --title f"{id}: {summary}" --label CONFIG["labels"]["queue"] --body body`, number = last `/`-segment of the returned URL → `created`.
5. Body: ``f"Planned task. Spec source: `docs/tasks/{m}.md` → {id}. The task file wins over this text.\n\n{entry}"``

- [ ] **Step 1: Write failing tests** in `test/test_issues.py` (`unittest`, a fake `run` that records calls and returns canned output keyed on `cmd[:3]`):
  - `test_parse_tasks`: text with `## M4-T1 — Add due dates`, a body line, `## M4-T2 — Sort by due date` → `[("M4-T1","Add due dates", <entry starting "## M4-T1">), ("M4-T2","Sort by due date",...)]`; first entry does not contain `M4-T2`; a `## M5-T1 — x` heading is ignored for `"M4"`.
  - `test_refuses_when_not_on_origin`: `git show` raises `CalledProcessError` → `SystemExit` code 1, no `gh` call recorded.
  - `test_skips_existing_exact_title_only`: list returns `[{"number":7,"title":"M4-T10: other"},{"number":3,"title":"M4-T1: Add due dates"}]` → prints `exists #3 M4-T1`, no create for M4-T1.
  - `test_creates_missing`: list returns `[]`, create returns `https://github.com/o/r/issues/12` → prints `created #12 M4-T1`; create cmd contains `--label factory` and title `M4-T1: Add due dates`.
  - `test_dry_run_creates_nothing`: `--dry-run` → `would create M4-T1`, no `gh issue create`.
  - `test_bad_milestone`: `main(["4"])` → `SystemExit` 1.
- [ ] **Step 2:** `python3 -m unittest test/test_issues.py` → FAIL (file missing).
- [ ] **Step 3:** Implement `factory/bin/issues`; `chmod +x`.
- [ ] **Step 4:** `python3 -m unittest test/test_issues.py` → `OK`; `factory/bin/issues --help` exits non-zero with the usage line.
- [ ] **Step 5:** Commit `Add factory/bin/issues to open one issue per planned task`.

### Task 2: `templates/docs/`

**Files (create):** `templates/docs/{requirement,tech-stack,architecture,conventions,ui,milestones,progress,learnings}.md`, `design/README.md`, `tasks/_template.md`, `adr/0000-template.md`, `adr/0001-docs-drive-the-factory.md`, `archive/.gitkeep`, `sessions/.gitkeep`

Source each from the same-named taskido file. Keep the rule text; strip Taskido-specific content; leave `<...>` where the installer fills in. Specifics:
- `requirement.md`: Vision `<one line: what the app is for and who uses it>`, the `R-<n>` format comment, empty Requirements, `## Open:` with nothing.
- `tech-stack.md`, `architecture.md`, `ui.md`: keep the "Read it when" line and headings/bullet labels; values become `<...>`. Keep generic Rails/Hotwire/Tailwind rules from taskido `ui.md` (Hotwire first, Tailwind only/no interpolation, accessibility, check by eye at 375px and 1280px) and `tech-stack.md` (new gem or pin → ADR, factory escalates).
- `conventions.md`: Code (`<lint>`), Tests (taskido text, `<test runner>`), then two marked blocks the installer keeps one of: `<!-- git flow -->` = taskido's Git flow section verbatim; `<!-- trunk -->` = branches `<base>` + `feature/<slug>` + `factory/<job-id>`, same Rules minus `release/`/`hotfix/`/tags.
- `tasks/_template.md`: taskido template without the `- Issue:` line.
- `milestones.md`: taskido steps paragraph (issue step reads "open them with `factory/bin/issues M<n>`"), At close paragraph, `## Open` None, `## Closed` with an empty table header.
- `progress.md`: rule line plus "Leave a blank line between task lines: parallel jobs ticking neighbouring lines then merge without a conflict." and an example `## M<n> — <name>` with two `- [ ] M<n>-T<k> <summary>` lines separated by a blank line.
- `learnings.md`: intro paragraph, the two headings, no bullets.
- `adr/0001`: taskido ADR made generic; Decision has `<!-- git flow -->` / `<!-- trunk -->` variants of the branch bullet; drop the progress.md-conflict consequence (blank lines fix it); add "issue numbers are not written back: the task id in the title is the link".
- `design/README.md`: taskido text with an empty index table.

- [ ] **Step 1:** Write the files.
- [ ] **Step 2:** `grep -rni 'taskido\|task-list\|R-11\|indigo' templates/docs` → no output.
- [ ] **Step 3:** Commit `Add docs templates the installer copies`.

### Task 3: Agents, gate, config

**Files (modify):** `.claude/agents/{intake,spec-writer,builder,reviewer-code}.md`, `factory/bin/gate`, `factory/config.json`

- [ ] **Step 1:** Apply taskido commits `8da0b14` and `c1d1156` (agents only, not `docs/milestones.md`) and the `factory/bin/gate` hunk of `f76828e`: `cd ../taskido && git show 8da0b14 c1d1156 -- .claude/agents f76828e -- factory/bin/gate` then `git apply` in this repo (resolve by hand if a hunk fails).
- [ ] **Step 2:** Add the four planning-doc patterns to `protected_paths` in `factory/config.json` (leave `base_branch` as `main`).
- [ ] **Step 3:** Verify: `for a in intake spec-writer builder reviewer-code; do /usr/bin/diff .claude/agents/$a.md ../taskido/.claude/agents/$a.md; done` → only the `INSTALL.md replaces this line` lines differ (taskido's tailoring); `/usr/bin/diff factory/bin/gate ../taskido/factory/bin/gate` → no output; `python3 -m json.tool factory/config.json` succeeds; `head -5 .claude/agents/*.md` frontmatter unchanged.
- [ ] **Step 4:** Commit `Have factory agents build from docs and task entries`.

### Task 4: `INSTALL.md`

**Files (modify):** `INSTALL.md`

- [ ] **Step 1: step 0** — add "Ask the user, in one question dialog, before copying": (a) git flow yes/no, with one line on what it changes (`develop` becomes base and GitHub default, `main` only tagged releases, `VERSION`/`CHANGELOG.md`); (b) one line on what the app is for. Extend the clash rule: an existing `docs/` → add ours beside it, ask per same-named file (overwrite or merge in); user refuses `docs/` entirely → stop.
- [ ] **Step 2: step 1** — add `factory/bin/issues` to the copy list and chmod; add `cp -R "$SRC/templates/docs" docs` (local) / per-file curl list for URLs (list every template path); note `templates/` itself is not copied.
- [ ] **Step 3: step 2 new "Docs" subsection** — drafting rules from spec §2 (requirement R-<n> per user-visible behaviour the code or tests show, `(milestone: M0)`, unsure → `Open:`; never invent behaviour; tech-stack/architecture/ui/design sources; empty app case; keep one branch block in conventions and ADR-0001 and delete the markers).
- [ ] **Step 4: step 2 CLAUDE.md** — add the Docs table and Workflow rules from taskido `CLAUDE.md` (generic wording; branch hard-rule line per git flow answer); extend the Software factory snippet with task-issue titles and `factory/bin/issues M<n>`; with git flow add "Run it from a checkout of `develop`".
- [ ] **Step 5: step 2 config + git flow** — protected paths already shipped (say so, keep them); git flow: `base_branch: develop`, `VERSION` `0.1.0`, `CHANGELOG.md` with `## [Unreleased]`, add `develop` to `push.branches` in `.github/workflows/*.yml` if present.
- [ ] **Step 6: step 3 Verify** — fresh-worktree check uses `git worktree add /tmp/factory-check HEAD`; add: every template path exists under `docs/`; `grep -rn '<[a-z]' docs --include=*.md | grep -v -e tasks/_template.md -e adr/0000-template.md -e 'R-<n>' -e 'M<n>'` prints nothing; `grep -rn '<!-- git flow\|<!-- trunk' docs` prints nothing; `factory/bin/issues --help` prints usage.
- [ ] **Step 7: step 4 Hand over** — git flow: after the install commit `git branch develop` (no checkout; exception to the stay-on-branch rule), ask once to push both branches, then `gh repo edit --default-branch develop` and check `gh repo view --json defaultBranchRef`. Tell the user: plan a milestone per `docs/milestones.md`, merge it, run `factory/bin/issues M1`, then `/factory run`; `/factory <new feature>` gets NEEDS-INFO asking to plan it first, bugs and small changes go through; review the drafted docs.
- [ ] **Step 8:** Read INSTALL.md top to bottom once as the installing agent; `grep -n 'templates/docs\|factory/bin/issues\|git flow' INSTALL.md` hits steps 0–4.
- [ ] **Step 9:** Commit `Install the docs system with the factory`.

### Task 5: README and DESIGN

**Files (modify):** `README.md`, `DESIGN.md`

- [ ] **Step 1: README** — new `## ระบบ docs` section (milestone → task file → `factory/bin/issues` → `/factory run`; planning docs protected; BLOCKED); install paragraph mentions git flow question and drafted docs; add `factory/bin/issues` and `templates/docs/` to "มีอะไรอยู่ในนี้"; command block adds `factory/bin/issues M<n>`; License note: `factory/bin/gate` now modified, `factory/bin/issues` and `templates/docs/` added.
- [ ] **Step 2: DESIGN** — new `## Docs` section before `## Rails`: docs as source of truth, why planning docs are protected and BLOCKED, why git flow is optional, why issue numbers aren't written back, blank lines in progress.md, credit taskido's workflow. Update the "scripts สามตัว" count in the intro.
- [ ] **Step 3:** `grep -n 'issues' README.md DESIGN.md` hits the new sections.
- [ ] **Step 4:** Commit `Document the docs system`.

### Task 6: Install dry run (verification, no commit)

- [ ] **Step 1:** In the scratchpad, if `rails new` works: `rails new demo --skip-git && cd demo && git init && git add -A && git commit -m init`; else copy taskido at `v0.1.0` (`git worktree add <scratch>/demo v0.1.0` then delete its `docs/`, `.claude/`, `factory/`).
- [ ] **Step 2:** Follow INSTALL.md steps 1–3 against it with `SRC=/Users/phuwanart/Projects/software-factory-rails` (skip GitHub label/push/default-branch steps; trunk mode). All Verify checks pass; `bash factory/checks.sh` exits 0.
- [ ] **Step 3:** Fix any INSTALL.md gap found; commit `Fix install gaps found in a dry run` if anything changed.
