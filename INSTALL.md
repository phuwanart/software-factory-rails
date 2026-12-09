# Install the software factory (Ruby on Rails)

You are a coding agent installing this factory into the user's Rails project.
Copy what's generic, adapt what's repo-specific, verify it, and report. Work in
the project's root. Don't clone this repository.

The source is the folder or repository the user pointed you at. Call it `SRC`:
a local path, or for a GitHub repository its raw URL,
`https://raw.githubusercontent.com/<owner>/<repo>/<branch>/<folder>`. For
`https://github.com/phuwanart/software-factory-rails` that is
`https://raw.githubusercontent.com/phuwanart/software-factory-rails/main`.

## 0. Check the project

Stop and tell the user if any of these fail:

- It's a git repo with an `origin` on GitHub, and `gh auth status` shows a user
  who can push to it and manage its labels.
- Its default branch (`gh repo view --json defaultBranchRef`) exists on
  `origin`.
- `claude --version` is 2.1.257 or later (the intake agent runs on Fable).
- `python3 --version` is 3.10 or later. The scripts use only the standard
  library. (macOS ships it; the scripts and the dashboard server need nothing
  else.)
- It's a Rails app: `Gemfile` lists `rails`, and `bin/rails` exists.
  `bundle exec rails --version` prints 7.1 or later. `rails new` has generated
  `bin/rubocop` and `bin/brakeman` since 7.2; `checks.sh` skips a step whose
  binstub is missing, so on an older app add the project's own equivalents.
- `bin/rails test` (or `bundle exec rspec`) passes on the default branch.

Warn the user, but go on, if this one fails:

- `agent-browser --version` works. The builder and the UX and UI reviewers
  use the `agent-browser` CLI to look at pages. Without it they fall back to
  `curl` and the rendered HTML: no screenshots, no phone-width check. Mention
  it again in your report.
- None of the files in step 1 already exist. If one does, show the user the
  clash and ask before overwriting.

## 1. Copy

Copy these files to the same paths in the project, unchanged:

```
.claude/skills/factory/SKILL.md
.claude/agents/intake.md
.claude/agents/spec-writer.md
.claude/agents/builder.md
.claude/agents/reviewer-code.md
.claude/agents/reviewer-security.md
.claude/agents/reviewer-ux.md
.claude/agents/reviewer-ui.md
.claude/agents/approver.md
.claude/settings.json
factory/config.json
factory/checks.sh
factory/bin/job
factory/bin/gate
factory/bin/route
factory/dashboard.html
```

```bash
SRC=<the source>
for f in <the paths above>; do
  mkdir -p "$(dirname "$f")"
  case "$SRC" in http*) curl -fsSL "$SRC/$f" -o "$f" ;; *) cp "$SRC/$f" "$f" ;; esac
done
chmod +x factory/checks.sh factory/bin/job factory/bin/gate factory/bin/route
```

If the project already has `.claude/settings.json`, merge the `permissions.deny`
entries into it instead of overwriting it. They stop the Read tool from
opening `config/master.key`, `config/credentials/*.key` and `.env` files, in
the main checkout and in every worktree. They don't stop an agent with Bash
from running `cat`: a guardrail, not a sandbox.

Don't copy `README.md`, `DESIGN.md`, `INSTALL.md` or `LICENSE`. They describe
the reference, not the user's project.

## 2. Adapt

**`factory/checks.sh`.** It ships with the deterministic steps of a stock
Rails 8 `config/ci.rb`: `bundle install` if needed, `bin/rubocop`,
`bin/brakeman`, `bin/rails db:prepare` and `bin/rails test`. Match it to what
the project's CI really runs: read `config/ci.rb`, `.github/workflows/*.yml`,
`CLAUDE.md`/`AGENTS.md` and `Procfile.dev`. Typical changes:

- RSpec instead of Minitest: replace `bin/rails test` with
  `bundle exec rspec`.
- System tests that CI runs: add `bin/rails test:system` (needs Chrome).
- jsbundling or cssbundling (`package.json` with `build`/`build:css`): add
  `yarn install --frozen-lockfile` (or `npm ci`) and the build commands, so
  tests see compiled assets. tailwindcss-rails: add
  `bin/rails tailwindcss:build`.
- Other linters the project uses (`erb_lint`, `standardrb`, `herb`): add them
  without their autocorrect flags.

Keep `bin/bundler-audit` and `bin/importmap audit` out: their result depends
on that day's advisory feed, not the branch, so one new CVE fails every job.

The script runs with a job's worktree as its working directory. It must be
non-interactive, must not rewrite tracked files (no `rubocop -a`, no
`--fix`), and must exit non-zero on any failure. Keep `set -euo pipefail`.

**The database.** Each job runs in its own worktree, `concurrency` at a time.
With SQLite (the Rails default), each worktree gets its own
`storage/test.sqlite3` and nothing else is needed. With PostgreSQL or MySQL,
every worktree points at the same `myapp_test` database and parallel jobs
corrupt each other's runs. Pick one, and say which in your report:

- give each worktree its own database in `config/database.yml`, e.g.
  `database: myapp_test<%= "_#{File.basename(Rails.root)}" if Rails.root.to_s.include?("/.worktrees/") %>`
  for `test` and the same for `development`; or
- set `concurrency` to 1.

**Secrets.** A fresh worktree has no `config/master.key` and no `.env`: they're
gitignored. Most apps' tests don't need them. If `bin/rails test` fails in a
fresh worktree for want of a key, ask the user how to provide it. Prefer a
test-only key (`config/credentials/test.key`, created with
`bin/rails credentials:edit --environment test`) that `checks.sh` copies from
the main checkout over handing agents the production master key, and never
commit a key.

**`factory/config.json`.**

- `base_branch`: the default branch.
- `merge_method`: `merge`, `squash` or `rebase`, one the repo allows
  (`gh api repos/{owner}/{repo} --jq '{allow_merge_commit, allow_squash_merge, allow_rebase_merge}'`).
- `protected_paths`: keep the two factory entries and don't add the project's
  tests. Features legitimately change existing tests (a new required field
  changes every fixture), and a protected test blocks the job with no way
  through. The code reviewer catches weakened or special-cased tests instead.
  Add a path only when no job should ever change it. They are fnmatch
  patterns, so `*` also matches `/`.
- `ports`: move `base` if the project already uses ports 5100–5199. (Rails'
  own `bin/dev` on 3000 doesn't clash.)
- Leave `concurrency`, `max_rounds`, `routing`, `surface_reviewers` and
  `prices_usd_per_mtok` as they are unless the user asks.

**Agents.** The checklists are general on purpose. Tailor them to the stack
without changing their structure, file names, first-line formats or one-line
replies:

- `reviewer-security.md`: this project's hot spots, in place of the line that
  says INSTALL.md adds them: its authentication (Rails 8 `Authentication`
  concern, Devise, OmniAuth), its authorization (Pundit policies, CanCanCan
  abilities, `current_user.<things>` scoping), its payment and webhook
  controllers, where user input meets queries or HTML.
- `reviewer-ui.md`: where the design tokens, theme and shared components live
  (Tailwind config, stylesheets, layouts, shared partials, ViewComponents), in
  place of the generic list.
- `reviewer-ux.md`: the kinds of users the app has (roles, signed in or out,
  admin).
- `approver.md`: what a human must always see in this project, in place of the
  line that says INSTALL.md adds it.
- `intake.md`: the line under **Decide** saying what the project is for, so
  intake can tell what belongs.
- Minitest or RSpec: the agents mention both. If the project uses one, you may
  drop the other from the checklists.

**`CLAUDE.md`**. Claude Code loads it into every session and agent; it doesn't
load `AGENTS.md`. Create `CLAUDE.md` if it doesn't exist. If the project keeps
its instructions in `AGENTS.md`, leave that file where it is and make
`CLAUDE.md` import it with a line reading `@AGENTS.md`, then add what follows
to whichever of the two holds the rest. Make sure it says:

- how to set up a fresh checkout: `bin/setup --skip-server` (or `bundle
  install` and `bin/rails db:prepare`), plus any env files or keys to copy;
- how to start the dev server on a given port without clashing with another
  server in the same checkout:
  `bin/rails server -p <port> -P tmp/pids/server-<port>.pid -d`, and how to
  stop it (`kill $(lsof -tiTCP:<port> -sTCP:LISTEN)`). If the app needs
  `bin/dev` for assets (Tailwind or JS watchers in `Procfile.dev`), build them
  once first (`bin/rails tailwindcss:build`, `yarn build`) instead of running
  the watchers;
- a **Verification** section: each command from `factory/checks.sh`, what its
  healthy output looks like (`no offenses detected`, `0 failures, 0 errors`,
  `No warnings found`), and the rule "Run them before you report a task done.
  If a test fails, fix the code, not the test."
- the project's conventions agents keep getting wrong. Keep the whole file
  under a page; when an agent makes the same mistake twice, add the correction
  here.

Then add a short section:

```markdown
## Software factory

`/factory run` builds every open GitHub issue labeled `factory` through
intake → spec → build → gate → review → approve, one PR per issue. State is in
`factory/jobs/` (gitignored); `factory/bin/job` is its only writer. Checks:
`factory/checks.sh`. Dashboard: `cd factory && python3 -m http.server`, then
open http://localhost:8000/dashboard.html.

Each job works in its own git worktree, a full checkout of the repo at
`.worktrees/<job-id>` (gitignored). A tool run from the repo root that doesn't
read `.gitignore` sees those copies too; exclude `.worktrees/` in its config.
```

**`.gitignore`.** Append these two lines:

```gitignore
/factory/jobs/
/.worktrees/
```

`factory/jobs/` is runtime state (job metadata, specs, reviews, check logs)
local to the machine running the factory. Each job's worktree is a full
checkout in `.worktrees/<job-id>`. Neither belongs in the repo. Everything you
copied in step 1 does: the skill in `.claude/skills/factory/`, the agents in
`.claude/agents/` and the rest of `factory/` are part of the project and get
committed, so ignore only these two paths, never `.claude/` or `factory/`.

**Labels.** Create them on GitHub:

```bash
gh label create factory --color 5319E7 --description "Build this with the software factory"
gh label create factory:needs-info --color FBCA04 --description "The factory asked the author a question"
gh label create factory:needs-human --color D93F0B --description "The factory needs a human decision on the PR"
```

## 3. Verify

1. In the project root, on the current branch, `bash factory/checks.sh` exits 0.
   If it fails there, the factory can never pass a job: fix the
   script (not the project) or tell the user what's broken.
   Then run it once more from a fresh worktree, the way the gate does:
   `git worktree add /tmp/factory-check origin/<base> && (cd /tmp/factory-check && bash <repo>/factory/checks.sh); git -C /tmp/factory-check status --porcelain; git worktree remove --force /tmp/factory-check`.
   It must exit 0 and leave `status --porcelain` empty (a re-dumped
   `db/schema.rb` or built assets left tracked would block every job).
2. `factory/bin/job queue` runs without an error.
3. Each file in `.claude/agents/` has only these frontmatter keys: `name`,
   `description`, `tools`, `model`, and `hooks` on the builder. Claude Code
   ignores unknown keys without a warning, so a typo silently changes behaviour.
4. `python3 -m json.tool factory/config.json` and
   `python3 -m json.tool .claude/settings.json` succeed, and
   `grep -rn "INSTALL.md" .claude/agents` prints nothing: you replaced every
   line that says INSTALL.md fills it in.
5. `git check-ignore factory/jobs/x .worktrees/x` prints both paths, and
   `git status --porcelain --untracked-files=all` lists every file from step 1
   (the skill, the agents and `factory/`) as committable.

## 4. Hand over

Stay on the branch the user is on: don't create or check out another branch.
Commit the install there with a one-line message and show the user the diff.
Ask before pushing: the factory branches every job from `origin/<base_branch>`,
so the install must be on that branch there before the first run.

Then tell the user, in a few lines:

- Label one or two small issues `factory`, then run `/factory run` in Claude
  Code from the project root.
- Every job ends as a PR. The approver merges what it approves; the rest wait
  labeled `factory:needs-human`. Approve one by merging it on GitHub, or tell
  the factory what to change with `/factory <anything>`.
- Intake runs on Fable, once per issue. Depending on their plan, Fable can
  bill to usage credits rather than the plan's included usage.
- Which database choice you made (per-worktree database or `concurrency: 1`)
  and how secrets reach the worktrees, if they need to.
- To start carefully, set `concurrency` to 1 in `factory/config.json` and read
  every PR until they trust it.
