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
- None of the files in step 1 already exist. If one does, show the user the
  clash and ask before overwriting. An existing `docs/` folder is fine: the
  docs files go in beside what's there. For each one whose name is already
  taken, ask whether to overwrite it or merge its content into the existing
  file. If the user won't let the factory use `docs/` at all, stop: the agents
  read their plan from there.

Warn the user, but go on, if this one fails:

- `agent-browser --version` works. The builder and the UX and UI reviewers
  use the `agent-browser` CLI to look at pages. Without it they fall back to
  `curl` and the rendered HTML: no screenshots, no phone-width check. Mention
  it again in your report.

Then ask the user, in one question dialog, before you copy anything:

- **Git flow?** Yes: `develop` becomes the factory's base and GitHub's default
  branch, `main` holds only tagged releases, and the repo gets `VERSION` and
  `CHANGELOG.md`. No: the factory keeps working on the default branch.
- **What is the app for?** One sentence on what it does and who uses it. It
  goes into `docs/requirement.md` and `intake.md`.

With git flow, move to `develop` now, before you copy anything: everything
that follows, the drafted docs and the install commit, happens there, and
`main` gets the install with the next release. If a `develop` branch already
exists (`git fetch origin`, then `git rev-parse --verify --quiet develop` or
`origin/develop`), the repo already uses it: `git switch develop`, and
`git pull` if `git rev-parse --abbrev-ref 'develop@{upstream}'` succeeds. If
`git merge-base --is-ancestor <default branch> develop` fails, the default
branch has commits `develop` lacks (a hotfix not merged back): tell the user
and ask before going on. Otherwise `git switch -c develop` from the default
branch; if the user is on another branch, ask first, since `develop` would
carry that branch's unmerged work. This is the one branch you create or check
out. On `develop`, run the test and file-clash checks above again.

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
factory/bin/issues
factory/dashboard.html
```

Copy the docs templates from `templates/docs/` in the source to `docs/` in the
project (`templates/docs/requirement.md` becomes `docs/requirement.md`, and so
on). Step 2 fills them in:

```
templates/docs/requirement.md
templates/docs/tech-stack.md
templates/docs/architecture.md
templates/docs/conventions.md
templates/docs/ui.md
templates/docs/milestones.md
templates/docs/progress.md
templates/docs/learnings.md
templates/docs/design/README.md
templates/docs/tasks/_template.md
templates/docs/adr/0000-template.md
templates/docs/adr/0001-docs-drive-the-factory.md
templates/docs/archive/.gitkeep
templates/docs/sessions/.gitkeep
```

```bash
SRC=<the source>
for f in <the paths above>; do
  mkdir -p "$(dirname "$f")"
  case "$SRC" in http*) curl -fsSL "$SRC/$f" -o "$f" ;; *) cp "$SRC/$f" "$f" ;; esac
done
for t in <the templates above>; do
  f="docs/${t#templates/docs/}"
  mkdir -p "$(dirname "$f")"
  case "$SRC" in http*) curl -fsSL "$SRC/$t" -o "$f" ;; *) cp "$SRC/$t" "$f" ;; esac
done
chmod +x factory/checks.sh factory/bin/job factory/bin/gate factory/bin/route factory/bin/issues
```

If the project already has `.claude/settings.json`, merge the `permissions.deny`
entries into it instead of overwriting it. They stop the Read tool from
opening `config/master.key`, `config/credentials/*.key` and `.env` files, in
the main checkout and in every worktree. They don't stop an agent with Bash
from running `cat`: a guardrail, not a sandbox.

Don't copy `README.md`, `DESIGN.md`, `INSTALL.md`, `LICENSE` or `test/`. They
describe the reference, not the user's project.

## 2. Adapt

**`factory/checks.sh`.** It ships with the deterministic steps of a stock
Rails 8 `config/ci.rb`: `bundle install` if needed, `bin/rubocop`,
`bin/brakeman`, `bin/rails db:prepare` and `bin/rails test`. Match it to what
the project's CI really runs: read `config/ci.rb`, `.github/workflows/*.yml`,
`CLAUDE.md`/`AGENTS.md` and `Procfile.dev`. Where `config/ci.rb` and the
workflow differ, follow what runs on pull requests (usually the workflow).
Leave out seeding steps such as `db:seed:replant` unless the tests depend on
seeds. Typical changes:

- tailwindcss-rails (`app/assets/tailwind/` exists): the built CSS in
  `app/assets/builds/` is gitignored, so a fresh worktree has none. Recent
  versions build it as part of `bin/rails test` (look for a Tailwind `Done in`
  line in its output); if the project's version doesn't, add
  `bin/rails tailwindcss:build` before the tests.

- RSpec instead of Minitest: replace `bin/rails test` with
  `bundle exec rspec`.
- System tests that CI runs: add `bin/rails test:system` (needs Chrome).
- jsbundling or cssbundling (`package.json` with `build`/`build:css`): add
  `yarn install --frozen-lockfile` (or `npm ci`) and the build commands, so
  tests see compiled assets.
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

- `base_branch`: the default branch, or `develop` with git flow.
- `merge_method`: `merge`, `squash` or `rebase`, one the repo allows
  (`gh api repos/{owner}/{repo} --jq '{allow_merge_commit, allow_squash_merge, allow_rebase_merge}'`).
- `protected_paths`: keep the factory, credentials and planning-doc entries
  (`docs/requirement.md`, `docs/design/*`, `docs/adr/*`, `docs/tasks/*`: a job
  that needs one changed stops BLOCKED for a human) and don't add the project's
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
  line that says INSTALL.md adds it: the project's own irreversible or
  sensitive areas beyond the generic list, such as money (payments, billing,
  plans), data other users can see (sharing, permissions, public pages),
  bulk deletes or exports, emails to real users, or the first sign-in. Name
  the paths when they exist (`app/models/subscription.rb`). If the app has
  none yet, write the ones its first features would add, as the user's
  answer from step 0 suggests.
- `intake.md`: the paragraph at the end of **Decide** that says INSTALL.md
  replaces it, replaced whole with what the project is for (the
  user's answer from step 0), so intake can tell what belongs.
- Minitest or RSpec: the agents mention both. If the project uses one, you may
  drop the other from the checklists.

**Docs.** Fill in the templates you copied to `docs/` from what the code and
tests really do. Never write down behaviour you didn't see in the code or a
test; what you're unsure of goes under `Open:` in `docs/requirement.md`.
Replace every `<fill: ...>` with what it asks for; other `<...>` (such as
`<slug>`, `<job-id>`, `M<n>`) are part of the rules and stay.

- `requirement.md`: the Vision is the user's answer from step 0. Add one
  `R-<n>` per behaviour a user can see that the code or tests show (routes,
  controllers, views, model validations, system tests), grouped under `###`
  headings by feature area, each tagged `(milestone: M0)`: it existed before
  the factory.
- `tech-stack.md`: from `Gemfile`, `Gemfile.lock`, `.ruby-version`,
  `config/importmap.rb` or `package.json`, `config/deploy.yml`.
- `architecture.md`: from `config/routes.rb`, the controllers' response
  formats and statuses, `db/schema.rb`, and how auth scopes queries.
- `ui.md`: the real styles, palette, buttons, layout and forms, from the
  views, layouts and stylesheets or Tailwind classes.
- `design/<area>.md`: one file per feature area (usually a main resource):
  its table, its screens, its rules with their `R-<n>`, and the DOM ids and
  classes the tests depend on. List each file in `design/README.md`.
- `conventions.md`: the real linter and test framework. Keep the
  `<!-- git flow -->` block or the `<!-- trunk -->` block to match the user's
  answer and delete the other, then delete all four marker lines (the
  opening `<!-- ... -->` and closing `<!-- /... -->` of both). Do the same in
  `adr/0001-docs-drive-the-factory.md`, and set its date to today.
- `milestones.md`, `progress.md`, `learnings.md`, `tasks/_template.md`,
  `adr/0000-template.md`: leave as they are; the first milestone fills them.
- A freshly generated app with no features yet: `requirement.md` has only the
  Vision and `design/README.md` an empty table.

**Git flow.** Only if the user said yes in step 0:

- set `base_branch` to `develop` in `factory/config.json` (above);
- create `VERSION` containing the latest `vX.Y.Z` tag's number
  (`git tag --list 'v*' --merged HEAD --sort=-v:refname | head -1`), or
  `0.1.0` if there is
  none, and a `CHANGELOG.md` that starts with `# Changelog` and
  `## [Unreleased]`; keep either file if it already exists;
- add `develop` to the `push: branches:` list of each
  `.github/workflows/*.yml` that has one, so CI runs on it;
- step 4 makes `develop` GitHub's default branch, so a merged factory PR
  closes its issue.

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
- when the app has sign-in, a **Dev sign-in** command: it creates, or finds, a
  local review account in the checkout's development database and prints its
  email and password, so the builder and the UX and UI reviewers can see pages
  behind sign-in. Pin it to development and make it idempotent, for example
  with the Rails 8 authentication generator:
  `bin/rails runner -e development 'User.find_or_create_by!(email_address: "factory-review@example.com") { |u| u.password = "factory-review-1" }; puts "factory-review@example.com factory-review-1"'`.
  Leave it out if the app has no sign-in yet; add it with the milestone that
  adds sign-in;
- a **Verification** section: each command from `factory/checks.sh`, what its
  healthy output looks like (nothing from `bin/rubocop --format quiet`,
  `0 failures, 0 errors`,
  `No warnings found`), and the rule "Run them before you report a task done.
  If a test fails, fix the code, not the test."
- the project's conventions agents keep getting wrong. Keep these short;
  when an agent makes the same mistake twice, add the correction here.

Add a **Docs** section and a **Workflow rules** section:

```markdown
## Docs

Docs in `docs/` are the source of truth, not chat history.

| Doc | Read it when |
|---|---|
| `docs/requirement.md` | You need to know what the product does, or whether a feature fits (undecided items under `Open:`) |
| `docs/tech-stack.md` | You pick a library or touch versions |
| `docs/architecture.md` | You add a route, a table, a controller or a concern |
| `docs/conventions.md` | You write code, tests or a commit |
| `docs/ui.md` | You change anything visual |
| `docs/design/` (index in `README.md`) | You build in a feature area: the design file and section your task names |
| `docs/tasks/<milestone>.md` | You start a task |
| `docs/learnings.md` | You start a task |
| `docs/adr/` | You make or question a significant decision |
| `docs/milestones.md`, `docs/progress.md` | You plan, or tick a finished task |
| `docs/sessions/` | You resume a task stopped mid-way |
| `docs/archive/` | Never for a task: closed milestones, history only |

## Workflow rules

- An ambiguous requirement gets options and a question, never a guess; record undecided items under `Open:`. In the factory, intake asks through NEEDS-INFO and later steps record their calls under Assumptions.
- One task per session or factory job. Read only CLAUDE.md, the docs the table names for the work, the task entry, the design file and section it names, and `docs/learnings.md`.
- Planning docs (`docs/requirement.md`, `docs/design/`, `docs/adr/`, `docs/tasks/`) change only while planning, with a human. While implementing, a task that needs one changed, or an architecture change, stops:
  BLOCKED — Task: <id> | Problem | Affects: design/<file>.md -> <section> | Options | No architecture changes have been made.
  A factory builder writes that as `STATUS: BLOCKED` with a `## Blocked` section in `build.md`.
- When something breaks, name the wrong layer (requirement / design / task / code) before fixing.
- Follow `docs/conventions.md`; its hard rules, in short:
  - Every requirement and acceptance criterion gets a test; browser-only checks are done by hand and written down. Never weaken an assertion to pass.
  - <fill: the branch rule: with git flow "Commit only on `feature/`, `factory/`, `release/` or `hotfix/` branches; branch from up-to-date `origin/develop`, merge `--no-ff`, never merge red."; without it "Commit only on `feature/` or `factory/` branches; branch from up-to-date `origin/<the default branch's name>`, never merge red.">
  - Ask before pushing, merging into a shared branch, tagging, deleting a branch, or any force push or rebase of a shared branch. `/factory run` is that permission for its own job branches and merges into the base branch.
- Done = completion condition met, its tests added, all of `factory/checks.sh` passing, no file on the task's no-change list touched.
  Report each check with the command and its output as passed / failed / not run — never "passed" for "not run".
- At Done: tick the task in `docs/progress.md` in the same branch, and update `docs/architecture.md` or `docs/ui.md` where the change made them wrong.
- Write a `docs/sessions/` hand-off only when stopping mid-task.
```

Write the branch rule out for the user's answer in place of its `<fill: ...>`.

Then add a short section:

```markdown
## Software factory

`/factory run` builds every open GitHub issue labeled `factory` through
intake → spec → build → gate → review → approve, one PR per issue, based on
and merged into the base branch (`base_branch` in `factory/config.json`). Run
it from a checkout of that branch: the factory reads its agents, config and
checks from the main checkout. An issue for a planned task is titled
`M<n>-T<k>: <summary>`; the spec builds from that task entry in `docs/tasks/`.
`factory/bin/issues M<n>` opens those issues once the milestone's task file
is merged. State is in
`factory/jobs/` (gitignored); `factory/bin/job` is its only writer. Checks:
`factory/checks.sh`. Dashboard: `cd factory && python3 -m http.server`, then
open http://localhost:8000/dashboard.html.

Each job works in its own git worktree, a full checkout of the repo at
`.worktrees/<job-id>` (gitignored). A tool run from the repo root that doesn't
read `.gitignore` sees those copies too; exclude `.worktrees/` in its config.
```

**`.gitignore`.** Add these two lines, unless they're already there:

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
   Then commit the install locally (step 4's commit, nothing pushed), so a
   fresh worktree sees every file you changed, and run it once more from one,
   the way the gate does:

   ```bash
   root=$(git rev-parse --show-toplevel) dir=$(mktemp -d)
   git worktree add "$dir/check" HEAD
   (cd "$dir/check" && bash "$root/factory/checks.sh"); echo "checks exit $?"
   git -C "$dir/check" status --porcelain
   git worktree remove --force "$dir/check"
   ```

   It must print `checks exit 0` and nothing from `status --porcelain` (a
   re-dumped `db/schema.rb` or built assets left tracked would block every
   job).
2. `factory/bin/job queue` runs without an error. It calls `gh issue list`,
   so it needs the GitHub `origin` and `gh auth` from step 0.
3. Each file in `.claude/agents/` has only these frontmatter keys: `name`,
   `description`, `tools`, `model`, and `hooks` on the builder. Claude Code
   ignores unknown keys without a warning, so a typo silently changes behaviour.
4. `python3 -m json.tool factory/config.json` and
   `python3 -m json.tool .claude/settings.json` succeed, and
   `grep -rn "INSTALL.md" .claude/agents factory/checks.sh` prints nothing:
   you replaced every line that says INSTALL.md fills it in.
5. `git check-ignore factory/jobs/x .worktrees/x` prints both paths, and the
   install commit from check 1 holds every file from step 1 (the skill, the
   agents, `factory/` and `docs/`): `git show --stat --format= HEAD`.
6. Every template from step 1 exists under `docs/`, and
   `grep -rn '<fill' docs CLAUDE.md AGENTS.md 2>/dev/null` and `grep -rn 'git flow -->\|trunk -->' docs`
   print nothing (go by the output, not the exit code): no placeholder or
   branch marker is left.
7. `factory/bin/issues` with no arguments prints its usage line and exits 1.

## 4. Hand over

Stay on the branch the user is on (`develop` with git flow): don't create or
check out another branch. The install is committed there (step 3 had you
commit it; amend that commit with anything Verify made you change); show the
user the diff.
This commit is the one exception to the branch rule it adds to CLAUDE.md.
Ask before pushing: the factory branches every job from `origin/<base_branch>`,
so the install must be on that branch there before the first run.

With git flow, once `develop` is pushed, `gh repo edit --default-branch
develop`, and check that `gh repo view --json defaultBranchRef` shows
`develop`. The user runs the factory from a checkout of `develop`.

Then tell the user, in a few lines:

- Read the drafted docs in `docs/` and correct them: they are the plan every
  job builds from.
- Plan the first milestone as `docs/milestones.md` describes, merge it, run
  `/factory issues M1` in Claude Code (or `factory/bin/issues M1` in a shell),
  then `/factory run`, both from the project root (on `develop` with git flow).
- Bugs and small changes can still be filed straight as `factory` issues, or
  with `/factory <anything>`. A new feature filed that way gets NEEDS-INFO
  asking for it to be planned as a milestone task first.
- Every job ends as a PR. The approver merges what it approves; the rest wait
  labeled `factory:needs-human`. Approve one by merging it on GitHub, or tell
  the factory what to change with `/factory <anything>`.
- Intake runs on Fable, once per issue. Depending on their plan, Fable can
  bill to usage credits rather than the plan's included usage.
- Which database choice you made (per-worktree database or `concurrency: 1`)
  and how secrets reach the worktrees, if they need to.
- To start carefully, set `concurrency` to 1 in `factory/config.json` and read
  every PR until they trust it.
