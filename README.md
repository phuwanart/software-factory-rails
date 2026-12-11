# Software Factory for Rails

โรงงานซอฟต์แวร์ที่ทำงานจาก GitHub issues ของคุณ: ติด label `factory` ให้ issue
แล้วสั่ง `/factory run` จากนั้น agents จะตัดสินว่าควรทำไหม เขียน spec ลงมือ build
ทดสอบด้วย checks ของโปรเจกต์คุณเอง รีวิว แล้วเปิด pull request ที่ปิด issue นั้น
approver จะ merge งานที่มั่นใจ และส่งที่เหลือให้คุณตัดสิน

ปรับมาสำหรับแอป Ruby on Rails ที่ใช้ Hotwire (Turbo, Stimulus) และ Tailwind CSS
ต่อยอดจาก [Software Factory for Claude Code (v2)](https://github.com/zazencodes/zazencodes-season-3/tree/main/src/software-factory-claude-code-v2)
ของ ZazenCodes และนำแนวปฏิบัติจาก [AI-native SDLC
playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
ของ Anthropic มาใช้ ดูหัวข้อ "ส่วนที่ปรับสำหรับ Rails" ด้านล่าง

## ติดตั้ง

เปิด Claude Code ในโปรเจกต์ Rails ของคุณแล้ววางข้อความนี้:

```text
Install this software factory in this project from the reference folder:

https://github.com/phuwanart/software-factory-rails
```

ถ้า clone repo นี้ไว้ในเครื่องแล้ว จะใส่ path ของโฟลเดอร์แทน URL ก็ได้ agent จะอ่าน [`INSTALL.md`](INSTALL.md) (เขียนเป็นภาษาอังกฤษเพราะ agent เป็นคนอ่าน)
คัดลอก skill, agents, scripts และ dashboard ปรับ `factory/checks.sh` ให้ตรงกับ CI
ของคุณ (RuboCop, Brakeman, Minitest หรือ RSpec, การ build assets) จัดการฐานข้อมูล
และ secrets แยกตาม worktree ปรับ reviewers ให้เข้ากับแอป ร่างระบบ docs ใน `docs/`
จากโค้ดจริง สร้าง GitHub labels และตรวจว่า `checks.sh` ผ่านทั้งบน branch ปัจจุบัน
และใน worktree ใหม่ ก่อนเริ่ม agent จะถามสองข้อ: จะใช้ git flow ไหม และแอปมีไว้ทำอะไร

สิ่งที่ต้องมี: แอป Rails 7.1 ขึ้นไป, Claude Code 2.1.257 ขึ้นไป, `python3`
(ใช้รัน scripts และ dashboard; macOS มีให้แล้ว) และ
[`gh`](https://cli.github.com/) ที่ login แล้วและ push เข้า repo ได้
ส่วน `agent-browser` CLI ไม่บังคับแต่แนะนำ: ถ้าไม่มี agents จะเช็กหน้าเว็บด้วย
`curl` แทน และ UI reviewer จะถ่าย screenshot ไม่ได้

## วงจรการทำงาน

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

Claude Code session เดียวคุมทุก job ทำพร้อมกันได้ครั้งละ `concurrency` job
(ค่าเริ่มต้น 3) แต่ละ job มี git worktree และ branch ของตัวเอง state ทั้งหมดอยู่ใน
`factory/jobs/` ถ้า session ตาย สั่ง `/factory run` อีกครั้งก็จะทำต่อทุก job

## ระบบ docs

factory ติดตั้งระบบ docs-first มาด้วย ตามแบบที่ใช้ได้ผลในโปรเจกต์ที่ใช้ factory
มาก่อน: `docs/` เป็น source of truth
ไม่ใช่ประวัติการคุย

```
plan a milestone with a human  → docs/requirement.md, docs/design/, docs/tasks/M<n>.md
merge the plan                 → base branch
factory/bin/issues M<n>        → one issue per task: "M<n>-T<k>: <summary>", labeled `factory`
/factory run                   → one PR per task, built from its task entry; ticks docs/progress.md
close the milestone            → archive/, learnings.md
```

- **planning docs** (`docs/requirement.md`, `docs/design/`, `docs/adr/`,
  `docs/tasks/`) อยู่ใน `protected_paths` job แก้ไม่ได้ ถ้างานต้องแก้ builder จะหยุดเป็น
  `STATUS: BLOCKED` และส่งให้คน
- issue ที่ไม่มี task id ผ่าน intake ได้เฉพาะ bug หรือการแก้เล็ก ๆ ที่ไม่แตะ requirement
  หรือ design ส่วน feature ใหม่จะได้ NEEDS-INFO ให้วางแผนเป็น milestone ก่อน
- `factory/bin/issues` อ่าน task file จาก `origin/<base_branch>` จึงไม่เปิด issue ก่อนแผนจะ
  merge และรันซ้ำได้โดยไม่สร้าง issue ซ้ำ ใช้ `--dry-run` ดูก่อนได้
- git flow (`develop` เป็น base, `main` เก็บ release ที่ tag, `VERSION`,
  `CHANGELOG.md`) เป็นทางเลือกตอนติดตั้ง

## คำสั่ง

```
/factory run          drain the queue: every open `factory` issue, `concurrency` at a time; also resumes
/factory run <n>      one issue now
/factory issues M<n>  open one `factory` issue per task in docs/tasks/M<n>.md (dry run first, then asks)
/factory <anything>   talk to the factory: ask about jobs, give feedback, file a feature
factory/bin/issues M<n> [--dry-run]   the same, without Claude
```

การอนุมัติคือการ merge PR บน GitHub ถ้าอยากให้แก้ PR ที่ถูก escalate บอก factory
ด้วย `/factory` ว่าต้องการอะไร ถ้าจะทิ้ง job ที่รอคุณหรือรอผู้เขียน issue
ให้บอก factory ให้ reject

## มีอะไรอยู่ในนี้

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
  bin/issues                  docs/tasks/M<n>.md → one `factory` issue per task
  dashboard.html              the board
.claude/settings.json         stops the Read tool on master.key, credentials keys, .env
templates/docs/               the docs system the installer copies to docs/ and fills in
INSTALL.md                    instructions for the installing agent
DESIGN.md                     how it works and why
```

[`DESIGN.md`](DESIGN.md) อธิบายแต่ละการตัดสินใจและเหตุผล

## Dashboard

```bash
cd factory && python3 -m http.server
```

เปิด <http://localhost:8000/dashboard.html> แต่ละ job เป็นการ์ดหนึ่งใบ แสดง issue
และ PR, แถบผล gate และ review ของแต่ละรอบ, ระดับความเสี่ยง, ค่าใช้จ่ายและเวลา
คลิกการ์ดเพื่ออ่านทุกไฟล์ที่ job เขียน แต่ละไฟล์ขึ้นต้นด้วยสรุปสั้น ๆ ว่าขั้นนั้นเกิดอะไรขึ้น

ค่าใช้จ่ายคือราคาเทียบเท่า API ของ agents ในแต่ละ job อ่านจาก transcripts ของ
Claude Code ถ้าใช้แบบ subscription ตัวเลขนี้บอกว่าใช้ไปกับอะไร ไม่ใช่ยอดที่ถูกเรียกเก็บ

## ส่วนที่ปรับสำหรับ Rails

- **`factory/checks.sh`** รันขั้นตอนที่ผลไม่เปลี่ยนตามวันของ `config/ci.rb` ใน
  Rails 8: `bundle install` เมื่อจำเป็น, `bin/rubocop`, `bin/brakeman`,
  `bin/rails db:prepare`, `bin/rails test` ส่วน audit ของ gem และ importmap
  ปล่อยให้ CI ทำ เพราะ advisory ใหม่ตัวเดียวจะทำให้ทุก job fail โดยไม่เกี่ยวกับ branch
  ฉบับ Rails นี้ทดสอบผ่าน `factory/bin/gate` บนแอป `rails new` (Rails 8.1) ที่มี
  scaffold, seeds และ migration ใหม่ จาก worktree ใหม่: PASS โดยรัน tests,
  ไม่โหลด seeds, apply migration และไม่ทิ้งไฟล์ค้าง; FAIL เมื่อเจอ RuboCop offence
  และเมื่อแก้ protected path
- **Worktrees กับ Rails**: แต่ละ worktree มีฐานข้อมูล SQLite ของตัวเอง
  INSTALL.md จัดการกรณี Postgres/MySQL (แยกฐานข้อมูลต่อ worktree หรือใช้
  `concurrency: 1`) และกรณีไม่มี `master.key` agents เปิด dev server ด้วย pid
  file ของตัวเอง (`-P tmp/pids/server-<port>.pid`) ทำให้ UX และ UI reviewer
  เปิด server คู่กันใน worktree เดียวได้
- **Agents รู้จัก Rails**: intake ถือว่า migrations และ concerns ที่ใช้ร่วมกันมีความเสี่ยง,
  spec มีหัวข้อ `## Plan`, builder ใช้ generators และ migrations และเขียน test
  ที่ fail ก่อนแก้ bug, reviewers ตรวจ N+1, strong parameters, การ scope ผ่าน
  `current_user` และ `html_safe` ส่วน approver จะ escalate เรื่องเปลี่ยน gem,
  migration ที่ทำลายข้อมูล, auth, deploy (Kamal, Dockerfile, CI) และ credentials
- **Hotwire และ Tailwind**: builder และ reviewers ใช้ Turbo Frames/Streams ก่อน
  JavaScript เอง, สร้าง Stimulus ด้วย `bin/rails g stimulus`, ตรวจ
  status 422 และ `:see_other` ใน Turbo flow, ตรวจว่า
  Turbo Stream broadcast ไม่หลุดไปถึงผู้ใช้อื่น, ใช้ utility จาก theme ของ Tailwind
  แทน arbitrary values และไม่ต่อ class name ด้วย interpolation (Tailwind จะไม่
  generate class นั้น) และสั่ง `bin/rails tailwindcss:build` ก่อนดูหน้าเว็บใน
  worktree ใหม่
- **`protected_paths`** ครอบคลุม encrypted credentials ด้วย
- **ภาษา**: แต่ละ agent เขียนไฟล์ด้วยภาษาเดียวกับ issue ดังนั้น comment ของ intake
  บน issue จะอ่านเป็นธรรมชาติสำหรับผู้เขียน ส่วน header, หัวข้อ `##`, โค้ด, commit
  และชื่อ PR เป็นภาษาอังกฤษเสมอ ไม่ว่า `CLAUDE.md` ของผู้ใช้จะกำหนดภาษาอะไร
- **ราคา** มี `claude-fable-5-2` ($8 / $40 ต่อ Mtok input / output ตามหน้า model
  ของ Anthropic เดือนธันวาคม 2026) เพื่อให้ค่าใช้จ่ายของ intake ไม่ทำให้
  `factory/bin/job` หยุด

[`DESIGN.md`](DESIGN.md#ai-native-sdlc-playbook) แสดงว่าแนวปฏิบัติใน playbook
ไปอยู่ตรงไหนของ factory

## ค่าใช้จ่ายและความปลอดภัย

- factory เปิดและ merge PR จริง และใช้โควตา Claude ของคุณ เริ่มด้วย
  `concurrency: 1` และอ่านทุก PR จนกว่าจะไว้ใจ
- intake รันบน Fable ครั้งเดียวต่อ issue แต่ละแผนอาจคิด Fable จาก usage credits
  แทนโควตาที่รวมอยู่ในแผน
- รันเฉพาะ issue ที่มี label `factory` และติด label ได้เฉพาะคนที่มีสิทธิ์ triage
  หรือ write ข้อความใน issue ถึง agents ในรูปข้อมูลที่ถูกอ้างอิง ไม่ใช่คำสั่ง
- factory push เฉพาะ branch `factory/*`, merge ผ่าน `gh pr merge` เท่านั้น
  และไม่ deploy เด็ดขาด

## License

[GPLv3](LICENSE) เหมือน upstream นี่คือฉบับดัดแปลงจาก Software Factory for
Claude Code (v2) ของ [ZazenCodes](https://zazencodes.com/) แก้ไขเมื่อเดือนธันวาคม
2026 สำหรับ Ruby on Rails, Hotwire และ Tailwind ไฟล์ที่เปลี่ยน:
`factory/checks.sh`, `factory/config.json`, agents ใน `.claude/agents/`,
`factory/bin/gate` (ข้อความ sync ใช้ `base_branch`), `.claude/settings.json`,
`.claude/skills/factory/SKILL.md` (เพิ่ม `/factory issues M<n>`),
`README.md` (เขียนใหม่เป็นภาษาไทย), `INSTALL.md` และ `DESIGN.md` (แปลเป็นภาษาไทย)
ไฟล์ที่เพิ่ม: `factory/bin/issues`, `templates/docs/` และ `test/` ส่วน
`factory/bin/job`, `factory/bin/route` และ `factory/dashboard.html` ไม่ได้แก้ คุณใช้ แก้ไข และแจกจ่ายโค้ดนี้ได้
โดยฉบับที่แจกจ่ายต้องใช้ GPLv3 ด้วย
