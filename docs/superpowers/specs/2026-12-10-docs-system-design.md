# ระบบ docs ที่ติดตั้งมากับ factory — Design

วันที่: 2026-12-10

## เจตนาและเหตุผล

ระบบ docs ที่ใช้ใน taskido (`/Users/phuwanart/Projects/taskido`) ได้ผลแล้ว: วางแผน
milestone กับคน → requirement, design, task file → หนึ่ง task หนึ่ง issue → factory
build ทีละ task แต่ตอนนี้ต้องเพิ่มเองหลังติดตั้ง factory เป้าหมายคือให้ `INSTALL.md`
ติดตั้งระบบ docs มาด้วยทุกครั้ง โดย factory กับ docs ทำงานร่วมกันตั้งแต่วันแรก และมี
script สร้าง GitHub issue จาก task file

## Goals

- ติดตั้ง factory แล้วได้ `docs/` ครบโครงแบบ taskido พร้อมเนื้อหาที่ร่างจากโค้ดจริง
- agents อ่าน docs และ build จาก task entry แบบที่ taskido ทำ (ชุด prompt เดียว)
- planning docs ถูกป้องกันจาก job ด้วย `protected_paths`; job ที่ต้องแก้หยุดเป็น BLOCKED
- git flow (base `develop`, `main` เก็บ release ที่ tag, `VERSION`, `CHANGELOG.md`)
  เป็นทางเลือกที่ installer ถามผู้ใช้
- `factory/bin/issues M<n>` เปิด issue ต่อ task จาก `docs/tasks/M<n>.md`

## Non-goals

- skill วางแผน milestone (ยังทำด้วยมือตาม `docs/milestones.md`)
- docs แบบไม่บังคับ / agents ที่เช็กว่ามี `docs/` ไหม
- เปลี่ยน `SKILL.md`, `factory/bin/job`, `factory/bin/route`, `dashboard.html`
- upgrade โปรเจกต์ที่ติดตั้ง factory ไปแล้ว: INSTALL.md รองรับเฉพาะการติดตั้งใหม่ (ผู้ใช้ตัดสิน)

## Anti-goals

- installer เปลี่ยนวิธีทำงานของ repo (default branch, release flow) โดยไม่ถาม
- docs ที่ร่างแล้วแต่งเรื่องที่โค้ดไม่ได้ทำ: ทุก requirement ที่ร่างต้องมาจากพฤติกรรมที่เห็นในโค้ดหรือ tests
- issue `factory` ที่ถูกเปิดก่อน task file อยู่บน base branch (factory จะหยิบไปแล้วหา task ไม่เจอ)

## Constraints

- `INSTALL.md` เป็นภาษาอังกฤษ (agent อ่าน); `README.md`, `DESIGN.md` เป็นภาษาไทย
- scripts ใช้ Python 3.10 stdlib เท่านั้น, สไตล์เดียวกับ `factory/bin/route`
- agents ห้ามเปลี่ยนโครงสร้าง ชื่อไฟล์ first-line formats และคำตอบบรรทัดเดียว
- frontmatter ของ agents คงเดิม

## Approaches

- **A. docs ติดตั้งทุกครั้ง, git flow เป็นทางเลือก (เลือก)** agents ชุดเดียวแบบ taskido;
  git flow เปลี่ยนแค่ config, conventions, CLAUDE.md, default branch บน GitHub และ
  ไฟล์ VERSION/CHANGELOG — agents อ่าน `base_branch` จาก config อยู่แล้วจึงไม่ต้องรู้
- B. docs เป็นทางเลือกด้วย: ขัดกับเจตนา และทุก prompt ต้องมีเงื่อนไขซ้อน
- C. add-on แยก (`INSTALL-docs.md`): ต้องติดตั้งสองรอบ ซึ่งคือปัญหาที่มีอยู่

ผู้ใช้เลือก A พร้อมเพิ่ม script สร้าง issue จาก task

## สิ่งที่ตัดสินแล้ว

### 1. Templates ใน repo นี้

`templates/docs/` สะท้อนโครง `docs/` ของ taskido แต่เป็นแบบกลาง (ไม่มีเนื้อหา Taskido):

```
templates/docs/
  requirement.md        Vision, Requirements (R-<n> format comment), Open:
  tech-stack.md         หัวข้อ + "A new gem or importmap pin is a decision: write an ADR"
  architecture.md       หัวข้อ Routes/Controllers/Turbo Stream targets/Tables
  conventions.md        Code, Tests, Branches — สองบล็อก: git flow และ trunk; installer เก็บอันเดียว
  ui.md                 กฎ Hotwire first / Tailwind only / Accessibility / Check by eye
  design/README.md      คำอธิบาย + ตาราง index ว่าง
  tasks/_template.md    ตาม taskido
  milestones.md         ขั้นตอน milestone + Open: None + Closed table ว่าง
  progress.md           บรรทัดกฎ tick + กฎ "เว้นบรรทัดว่างคั่นทุกบรรทัด task" — ทดสอบแล้วว่า
                        job ขนานที่ tick บรรทัดติดกัน merge ได้ไม่ conflict เมื่อมีบรรทัดว่างคั่น
  learnings.md          หัวข้อว่าง พร้อมกฎการเพิ่ม
  adr/0000-template.md
  adr/0001-docs-drive-the-factory.md   สองบล็อก git flow / trunk ใน Decision
  archive/.gitkeep
  sessions/.gitkeep
```

ข้อความกฎ (conventions Tests, ui rules, milestones steps, design/README) ยกจาก taskido
ตัดส่วนที่เฉพาะ Taskido ออก ส่วนที่ installer ต้องเติมใช้ `<...>` placeholder

### 2. INSTALL.md

- **step 0**: เพิ่มคำถามผู้ใช้หนึ่งข้อ: ใช้ git flow ไหม (อธิบายผลสั้น ๆ) และหนึ่งบรรทัดว่าแอปมีไว้ทำอะไร
  (ใช้ทั้งใน `docs/requirement.md` Vision และบรรทัด Decide ของ `intake.md`)
  — ถ้ามี `docs/` อยู่แล้ว: เพิ่มไฟล์ของเราข้างไฟล์เดิม; ไฟล์ที่ชื่อชนแสดงให้ผู้ใช้ดูและถามทีละไฟล์
  (ทับ / merge เนื้อหาเข้าไฟล์เดิม); ถ้าผู้ใช้ไม่ยอมให้ใช้ `docs/` เลย หยุดติดตั้ง *(การตัดสินใจของผม)*
- **step 1**: คัดลอก `templates/docs/**` ไปเป็น `docs/` และ `factory/bin/issues`
- **step 2 Adapt / Docs**: ร่างจากโค้ด:
  - `requirement.md`: Vision จากคำตอบผู้ใช้; R-<n> หนึ่งข้อต่อพฤติกรรมที่ผู้ใช้เห็นได้
    ซึ่งโค้ด/tests แสดง, ติด `(milestone: M0)` = มีอยู่ก่อนติดตั้ง; สิ่งที่ไม่แน่ใจไว้ใต้ `Open:`
  - `tech-stack.md`: จาก `Gemfile`, `.ruby-version`, `config/importmap.rb`/`package.json`
  - `architecture.md`: routes, controller patterns, tables จาก `config/routes.rb`, `db/schema.rb`
  - `ui.md`: palette/components จริงจาก views และ Tailwind/stylesheets
  - `design/<area>.md`: หนึ่งไฟล์ต่อ feature area (ตาม resource หลัก) พร้อม ids/hooks ที่ tests พึ่ง; index ใน README
  - `conventions.md`: lint/test runner จริง; เก็บบล็อก branch ที่ตรงกับคำตอบ
  - แอปเปล่า (`rails new`): requirement มีแค่ Vision, design index ว่าง
  - `milestones.md` Closed table: ว่าง; ถ้ามีประวัติก่อนหน้า ไม่ต้องย้อนเขียน
- **step 2 / CLAUDE.md**: เพิ่มตาราง Docs ("Read it when") และหัวข้อ Workflow rules แบบ taskido
  (ambiguous → Open:, one task per job, planning docs เปลี่ยนเฉพาะตอนวางแผน + BLOCKED format,
  name the wrong layer, hard rules ย่อจาก conventions, Done, tick progress, sessions hand-off)
  บรรทัด branch ใน hard rules ใช้ตามคำตอบ git flow; หัวข้อ Software factory เพิ่มประโยค
  task issue `M<n>-T<k>: <summary>` และ `factory/bin/issues`
- **step 2 / config.json**: เพิ่ม `docs/requirement.md`, `docs/design/*`, `docs/adr/*`,
  `docs/tasks/*` ใน `protected_paths` ทุกครั้ง
- **step 2 / Git flow (ถ้าเลือก)**: สร้าง `develop` จาก default branch และ push (ถามก่อน push
  ตามกฎ step 4), `gh repo edit --default-branch develop` (เพื่อให้ PR ที่ merge ปิด issue),
  `base_branch: develop`, `VERSION` = `0.1.0`, `CHANGELOG.md` หัว `## [Unreleased]`,
  เพิ่ม `develop` ใน `push.branches` ของ `.github/workflows/*.yml` ถ้ามี, CLAUDE.md บอกว่า
  `/factory run` ต้องรันจาก checkout ของ `develop`
  ถ้าไม่เลือก: `base_branch` = default branch ตามเดิม
- **ลำดับเมื่อเลือก git flow** *(การตัดสินใจของผม)*: commit ติดตั้งลง branch ปัจจุบัน (default branch)
  ตามเดิม แล้วใน step 4 `git branch develop` จาก commit นั้น — ทั้งสอง branch จึงมีไฟล์ factory/docs;
  ถามผู้ใช้ครั้งเดียวก่อน push ทั้งสอง branch แล้วจึง `gh repo edit --default-branch develop`
  step 3 Verify ข้อ fresh worktree ใช้ `HEAD` ในเครื่องแทน `origin/<base>` จึงไม่ต้องพึ่ง remote
  ส่วนเช็ก `defaultBranchRef` ย้ายไปท้าย step 4 หลัง push
  กฎ "don't create or check out another branch" ใน step 4 เพิ่มข้อยกเว้นนี้ (สร้าง `develop` โดยไม่ checkout)
- **step 3 Verify**: เพิ่ม: ไฟล์ docs ครบ; `grep -rn '<' docs/requirement.md docs/architecture.md ...`
  ไม่เหลือ placeholder (ยกเว้น `tasks/_template.md`, `adr/0000-template.md`, comment format);
  `factory/bin/issues --help` รันได้; git flow: `gh repo view --json defaultBranchRef` = develop
- **step 4 Hand over**: บอกวิธีเริ่ม milestone แรก (milestones.md) และ `factory/bin/issues M1`;
  บอกว่า `/factory <feature ใหม่>` (issue ที่ SKILL.md สร้างไม่มี task id) จะได้ NEEDS-INFO ให้วางแผนก่อน
  ส่วน bug และ small change ผ่านได้ — ตั้งใจตาม ADR-0001 ของ taskido; SKILL.md ไม่แก้ *(การตัดสินใจของผม)*

### 3. Agents (port จาก taskido)

ใช้ diff ของ taskido commits `8da0b14` และ `c1d1156` ตรง ๆ:

- `intake.md`: อ่าน `docs/requirement.md`; title `M<n>-T<k>: ...` → อ่าน task entry, entry คือ Scope;
  issue ไม่มี task id → ACCEPT เฉพาะ bug/small change ที่ไม่แตะ requirement/design, feature ใหม่ → NEEDS-INFO ให้วางแผนก่อน
- `spec-writer.md`: อ่าน task entry, design section, `docs/learnings.md`; map Requirements/Completion/Tests → Requirements/AC, No-change → Out of scope; doc updates; ทุก AC มี test, browser-only = manual
- `builder.md`: planning docs ห้ามแก้, BLOCKED ตาม format ใน CLAUDE.md, tick `docs/progress.md`
- `reviewer-code.md`: Docs check จำกัดที่ CLAUDE.md, architecture, ui, progress; planning doc = BLOCKED ไม่ใช่ finding

`reviewer-security/ui/ux.md`, `approver.md` ไม่เปลี่ยน (diff ใน taskido คือ install-time tailoring)

### 4. `factory/bin/gate`

แก้ข้อความ `synced with the latest main` เป็น `CONFIG['base_branch']` (taskido `f76828e`)
อัปเดต license note ใน README ว่า gate ถูกแก้

### 5. `factory/bin/issues`

```
issues <milestone> [--dry-run]     e.g. issues M4
```

- อ่าน `docs/tasks/<milestone>.md`; แต่ละหัวข้อ `## <milestone>-T<k> — <summary>` คือหนึ่ง task
- ปฏิเสธ (exit 1, บอกเหตุผล) ถ้า `docs/tasks/<milestone>.md` บน `origin/<base_branch>` (หลัง `git fetch`)
  ไม่มี หรือไม่มี task นั้น — กันไม่ให้ factory หยิบ issue ก่อนแผน merge
- ข้าม task ที่มี issue ชื่อขึ้นต้น `<milestone>-T<k>:` อยู่แล้ว (เปิดหรือปิด) ผ่าน `gh issue list --state all --search`
  → รันซ้ำได้ปลอดภัย
- เปิดด้วย `gh issue create --title "<id>: <summary>" --label <config labels.queue> --body ...`
  body: `Planned task. Spec source: \`docs/tasks/<milestone>.md\` → <id>. The task file wins over this text.`
  ตามด้วย entry ทั้งก้อน
- พิมพ์หนึ่งบรรทัดต่อ task: `created #n <id>` / `exists #n <id>` / `would create <id>`
- **ไม่เขียนเลข issue กลับลง docs**: task id คือ link (ค้นได้ด้วย title) จึงไม่ต้องมี PR ที่สองต่อ milestone
  → `tasks/_template.md` ตัดบรรทัด `- Issue: #<n>` และบรรทัดใน progress ไม่มี `(issue #n)`
  *(การตัดสินใจของผม — ต่างจาก taskido)*
- test: `test/test_issues.py` (unittest stdlib, ไม่ถูก install) ครอบคลุม parser ของ task file
  และการ skip/refuse โดย mock `gh`/`git`

### 6. README.md / DESIGN.md

- README: หัวข้อใหม่ "ระบบ docs" (workflow milestone → task → issue → factory, `factory/bin/issues`),
  เพิ่มใน "มีอะไรอยู่ในนี้", ข้อความการติดตั้งบอกว่าถาม git flow
- DESIGN: หัวข้อ "Docs" อธิบายเหตุผล (docs เป็น source of truth, planning docs protected,
  BLOCKED, git flow optional, ทำไมไม่เขียนเลข issue กลับ)

## สิ่งที่เหลือให้ builder ตัดสิน

- ถ้อยคำในแต่ละ template และ INSTALL.md
- รายละเอียด parser (regex หัวข้อ, ขอบเขต entry ถึงหัวข้อ `##` ถัดไป)
- การจัดหมวดหมู่ feature area ตอนร่าง design

> อัปเดตหลัง dry run รอบสอง: ถ้าใช้ git flow, installer ย้ายไป `develop` ใน step 0 (ใช้ `develop` เดิมถ้ามี) และ commit การติดตั้งบน `develop`; `main` ได้การติดตั้งพร้อม release ถัดไป; `VERSION` ใช้เลขจาก tag `v*` ล่าสุดถ้ามี
