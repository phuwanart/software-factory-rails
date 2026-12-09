# Software Factory for Ruby on Rails

A Rails edition of ZazenCodes' [Software Factory for Claude Code
(v2)](https://github.com/zazencodes/zazencodes-season-3/tree/main/src/software-factory-claude-code-v2),
with practices from Anthropic's [AI-native SDLC
playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
folded in. The pipeline, the scripts in `factory/bin/` and the dashboard are
the upstream ones, unchanged; the checks, the agents' checklists and the
install steps are rewritten for Rails. See [What's different for
Rails](#whats-different-for-rails).

A software factory that works through your GitHub issues. Label an issue
`factory`, run `/factory run`, and agents decide whether it's worth building,
write a spec, build it, test it with your own checks, review it, and open a
pull request that closes the issue. The approver merges what it's sure of and
hands you the rest.

## Install

Open Claude Code in your Rails project and paste:

```text
Install this software factory in this project from the reference folder:

<path or GitHub URL of this folder>
```

Your agent reads [`INSTALL.md`](INSTALL.md), copies the skill, agents, scripts
and dashboard, matches `factory/checks.sh` to your CI (RuboCop, Brakeman,
Minitest or RSpec, asset builds), sorts out per-worktree databases and
secrets, tailors the reviewers to your app, creates the GitHub labels, and
checks that `checks.sh` passes on `main` and in a fresh worktree.

You need a Rails 7.1+ app, Claude Code 2.1.257 or later, `python3` (the
factory's scripts and dashboard server; macOS ships it), and an authenticated
[`gh`](https://cli.github.com/) that can push to the repo. The `agent-browser`
CLI is optional but recommended: without it, agents check pages with `curl`
and the UI reviewer can't take screenshots.

## The loop

```
issues labeled `factory`
        │
        ▼
intake (fable) ── NEEDS-INFO → asks the author on the issue, waits for a reply
        │         REJECT     → says why on the issue, removes the label
        ▼ ACCEPT, maybe rescoped; rates risk + surfaces
route (script)    picks reviewers and models from config.json
        ▼
spec-writer (opus) → spec.md
        ▼
builder (opus) → commits, pushes, opens a draft PR "Closes #n"
        ▼            ▲
gate (script) ─FAIL──┤  factory/checks.sh; no reviewer runs on a failing build
        ▼ PASS       │
reviewers ─CHANGES───┘  code (haiku | sonnet), + ux & ui on UI changes, + security
        ▼ all PASS
approver (opus) ── APPROVE  → sync with main, gate again, gh pr merge
                └─ ESCALATE → PR ready for you, issue labeled factory:needs-human
```

One Claude Code session orchestrates every job, `concurrency` at a time
(default 3). Each job gets its own git worktree and branch. All state lives in
`factory/jobs/`, so if the session dies, `/factory run` picks every job back up.

## Commands

```
/factory run          drain the queue: every open `factory` issue, `concurrency` at a time; also resumes
/factory run <n>      one issue now
/factory <anything>   talk to the factory: ask about jobs, give feedback, file a feature
```

You approve by merging the PR on GitHub. To change an escalated PR, tell the
factory what you want with `/factory`. To drop a job that waits on you or on
its author, tell the factory to reject it.

## The guide

This folder is the companion to **A Developer's Guide to Software Factories**,
a short PDF on how factories like this one work and how to run yours. I'll send
you a copy when you [sign up to my newsletter](https://zazencodes.com/newsletter?utm_source=github&utm_medium=referral&utm_campaign=software-factory-claude-code-v2).

<p align="center">
  <a href="https://zazencodes.com/newsletter?utm_source=github&utm_medium=referral&utm_campaign=software-factory-claude-code-v2">
    <img
      src="docs/assets/software-factories-guide-promo.png"
      alt="Software Factories — a developer's guide to issue-driven pipelines for coding agents"
      width="100%"
    >
  </a>
  <br>
  <a href="https://zazencodes.com/newsletter?utm_source=github&utm_medium=referral&utm_campaign=software-factory-claude-code-v2">Get the free PDF</a>
</p>

## What's in here

```
.claude/
  skills/factory/SKILL.md     the orchestrator: queue, concurrency, the pipeline
  agents/
    intake.md                 fable    worth building? at what scope? risk + surfaces
    spec-writer.md            opus     spec.md
    builder.md                opus     code, commits, the PR, build.md
    reviewer-code.md          routed   correctness, simplicity, tests
    reviewer-security.md      opus     only when intake flags `security`
    reviewer-ux.md            sonnet   only when intake flags `ui`
    reviewer-ui.md            haiku    only when intake flags `ui`
    approver.md               opus     APPROVE or ESCALATE
factory/
  config.json                 concurrency, rounds, labels, routing, protected paths, prices
  checks.sh                   your repo's checks: RuboCop, Brakeman, db:prepare, tests
  bin/job                     the only writer of job.json; refuses illegal moves; merges
  bin/gate                    runs checks.sh in a job's worktree → round-N/checks.md
  bin/route                   risk + surfaces → the job's reviewers and models
  dashboard.html              the board
.claude/settings.json         stops the Read tool on master.key, credentials keys, .env
examples/jobs/                finished jobs from a real run (upstream, not Rails)
INSTALL.md                    instructions for the installing agent
DESIGN.md                     how it works and why
```

[`DESIGN.md`](DESIGN.md) explains each decision and lists what changed from
[v1](../software-factory-claude-code).

## Dashboard

```bash
cd factory && python3 -m http.server
```

Open <http://localhost:8000/dashboard.html>. Each job is a card with its issue
and PR, a row of gate and review chips per round, its risk, cost and
time. Click a card to read every file the job wrote; each one opens with a
short summary of what happened in that step. To see the example
jobs, copy `examples/jobs/` to `factory/jobs/` first.

Cost is the API-equivalent price of each job's agents, read from Claude Code's
transcripts. On a subscription plan it shows where the spend goes, not what
you're billed.

## The example jobs

They are upstream's, from a test run on a small private calculator repo (not
a Rails app), kept to show the dashboard. They ran with
`concurrency: 2` and every agent on Haiku to keep it cheap.

- **001-add-a-subtract-function**: low risk, no UI, so only the code reviewer
  ran. Approved and merged through its PR.
- **002-show-a-history-of**: a UI change, so the UX and UI reviewers ran too.
  Merged.
- **003-add-multiply-divide-power**: intake cut an oversized "scientific
  calculator" issue down to three functions. The gate failed round 1 because
  the builder edited a protected test file, and the job went to a human after
  three rounds.
- **005-add-a-crypto-miner**: rejected at intake.

## What's different for Rails

- **`factory/checks.sh`** runs the deterministic steps of Rails 8's
  `config/ci.rb`: `bundle install` when needed, `bin/rubocop`, `bin/brakeman`,
  `bin/rails db:prepare`, `bin/rails test`. Gem and importmap audits are left
  to CI, since a new advisory would fail every job regardless of its branch.
  Tested through `factory/bin/gate` on a `rails new` app (Rails 8.1) with a
  scaffold, seeds and a new migration, from fresh worktrees: PASS with tests
  run, seeds not loaded, the migration applied, the tree left clean; FAIL on a
  RuboCop offence and on an edited protected path.
- **Worktrees and Rails**: every worktree gets its own SQLite databases;
  INSTALL.md handles Postgres/MySQL (a database per worktree, or
  `concurrency: 1`) and missing `master.key`. Agents start dev servers with
  their own pid file (`-P tmp/pids/server-<port>.pid`), so the UX and UI
  reviewers can run servers side by side in one worktree.
- **Agents** know Rails: intake rates migrations and shared concerns as risk,
  the spec has a `## Plan`, the builder uses generators and migrations, writes
  a failing test first for bugs, and the reviewers check N+1s, strong
  parameters, scoping through `current_user`, `html_safe`, Turbo form flows
  and Tailwind/partials reuse. The approver escalates gem changes, destructive
  migrations, auth, deploy (Kamal, Dockerfile, CI) and credentials.
- **`protected_paths`** also covers encrypted credentials.
- **Language**: each agent writes its file in the issue's language, so the
  intake comment on the issue reads naturally to its author. Headers, `##`
  headings, code, commits and PR titles stay in English, whatever language a
  user's own `CLAUDE.md` asks for.
- **Prices** include `claude-fable-5-2` ($8 / $40 per Mtok input / output,
  from Anthropic's model page, December 2026), so intake's cost doesn't stop
  `factory/bin/job`.

[`DESIGN.md`](DESIGN.md#ai-native-sdlc-playbook) maps the playbook's
practices onto the factory.

## Cost and safety

- It opens and merges real PRs and runs on your Claude plan. Start with
  `concurrency: 1` and read every PR until you trust it.
- Intake runs on Fable once per issue. Depending on your plan, Fable can bill
  to usage credits rather than your plan's included usage.
- Only issues labeled `factory` run, and only people with triage or write
  access can add labels. Issue text reaches the agents as quoted data, never
  as their instructions.
- The factory pushes only `factory/*` branches, merges only through
  `gh pr merge`, and never deploys.

## More from ZazenCodes

- **Agentic Coding Fundamentals**, the full course:
  <https://zazencodes.com/courses/agentic-coding-fundamentals>
- **Newsletter**, one email a week: <https://zazencodes.com/newsletter>
- **YouTube**: <https://youtube.com/@ZazenCodes>

## License

[GPLv3](LICENSE), like upstream. This is a modified version of ZazenCodes'
Software Factory for Claude Code (v2), changed in December 2026 for Ruby on
Rails: `factory/checks.sh`, `factory/config.json`, the agents in
`.claude/agents/`, `.claude/settings.json`, `README.md`, `INSTALL.md` and
`DESIGN.md`. `factory/bin/*`, `factory/dashboard.html` and
`.claude/skills/factory/SKILL.md` are unchanged. You can use, modify and share
this code, and any version you distribute must also be released under GPLv3.

Want to use this in closed-source or commercial software? Get in touch for a commercial license.

<p align="center">
  <a href="https://zazencodes.com/?utm_source=github&utm_medium=referral&utm_campaign=software-factory-claude-code-v2">
    <img
      src="docs/assets/zazencodes-banner.png"
      alt="ZazenCodes — Engineering for the Agentic Era"
      width="100%"
    >
  </a>
  <br>
  Created by <a href="https://zazencodes.com/">ZazenCodes</a>
</p>
