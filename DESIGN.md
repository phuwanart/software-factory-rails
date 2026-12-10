# Design

factory ทำงานอย่างไร และทำไมถึงออกแบบแบบนี้ ทุกอย่างก่อนหัวข้อ [Rails](#rails)
คือการออกแบบ v2 ของ upstream (ZazenCodes) ซึ่งใช้ได้เหมือนเดิมในฉบับนี้ โค้ดมีขนาดเล็ก
อ่านจบได้ในรอบเดียว: skill หนึ่งตัว, agents แปดตัว, scripts สี่ตัว, ไฟล์ config หนึ่งไฟล์ และ templates ของ docs

## แนวคิด

โรงงานซอฟต์แวร์เปลี่ยนคิวของคำขอให้เป็นโค้ดที่ merge แล้วผ่าน pipeline ที่ตายตัว
scripts ทำขั้นตอนที่ผลแน่นอน เช่น รัน tests, เปลี่ยน state และ merge ส่วน agents
ใช้วิจารณญาณในระหว่างนั้น: คำขอนี้ควรทำไหม, จะ build อะไรกันแน่, ตัวโค้ด และโค้ดดีพอหรือยัง
ทุกขั้นทิ้งไฟล์ไว้ ทำให้เห็นว่าเกิดอะไรขึ้นและเพราะอะไร ไฟล์ของทุกขั้นขึ้นต้นด้วย
`## Summary` สามถึงห้าข้อ คนจึงไล่ดู job บน dashboard ได้เร็ว และอ่านรายละเอียดเฉพาะจุดที่สำคัญ

## ส่วนประกอบ

| ส่วน | ไฟล์ | หน้าที่ |
|---|---|---|
| Queue | GitHub issues ที่มี label `factory` | สิ่งที่จะ build ใครก็เปิด issue ได้ แต่ติด label ได้เฉพาะคนที่มีสิทธิ์ triage หรือ write |
| Orchestrator | `.claude/skills/factory/SKILL.md` | session ที่รัน `/factory` เริ่ม job, spawn agents, เรียก scripts ตัวเองไม่เขียนอะไร |
| Agents | `.claude/agents/*.md` | หนึ่งไฟล์ต่อหนึ่งบทบาท แต่ละตัวอ่านไฟล์ เขียนไฟล์เดียว และตอบกลับบรรทัดเดียว |
| State | `factory/jobs/<job-id>/` | `job.json` กับไฟล์ของทุก agent อยู่ใน gitignore เก็บเฉพาะเครื่องที่รัน factory |
| Spine | `factory/bin/job`, `gate`, `route` | ผลแน่นอน `job` เป็นตัวเดียวที่เขียน `job.json` และปฏิเสธการเปลี่ยน state ที่ไม่ถูกต้อง |
| Checks | `factory/checks.sh` | คำสั่ง test, lint, typecheck และ build ของ repo เป็น script เดียวที่เฉพาะกับ repo |
| Exit | PR | ทุก job จบเป็น PR ที่ปิด issue ของมัน การ merge คือการอนุมัติ |

## Pipeline

```
intake (fable)     → ACCEPT (scope possibly changed) | NEEDS-INFO | REJECT, posted as an issue comment
route (script)     → reviewers + models from risk/surfaces via config.json
worktree           → factory/<job-id> from origin/main
spec-writer (opus) → spec.md
builder            → commits; first round pushes + opens draft PR "Closes #<n>"
gate (script)      → checks.sh; FAIL → builder gets the log, no reviewers spawned
reviewers (routed) → parallel, WAIT FOR ALL; CHANGES → builder → gate → reviewers (max rounds)
approver (opus)    → APPROVE: sync origin/main, gate, gh pr merge
                     ESCALATE: PR ready, decision as PR comment, label factory:needs-human
```

`stage` ใน `job.json` เป็นหนึ่งใน `intake`, `needs-info`, `spec`, `build`,
`gate`, `review`, `approve`, `merging`, `needs-human`, `merged`, `rejected`
การเปลี่ยน state ที่ถูกต้องอยู่ใน `TRANSITIONS` ที่ต้นไฟล์ `factory/bin/job`

## การตัดสินใจ

**Issues คือคิว คุณเป็นคนสั่งรัน** `/factory run` ทำทุก issue `factory` ที่เปิดอยู่
ไม่มีอะไรรันใน GitHub Actions หรือตามตารางเวลา factory รันบนเครื่องคุณ ด้วยแผน Claude
ของคุณ เมื่อคุณสั่ง issue เปิด Claude Code session เองไม่ได้ และการรันในเครื่องทำให้
worktrees, dev servers และ dashboard อยู่ตรงหน้าคุณ

**Orchestrator ตัวเดียวคุมทุก job** session ที่รัน `/factory run` เริ่ม job ได้ถึง
`concurrency` ตัว และ spawn ทุก agent เป็น background subagent ไม่มี orchestrator
ต่อ job ที่ต้องประสานกัน context ของมันจึงเล็ก เพราะ agents ตอบบรรทัดเดียวและ scripts
พิมพ์บรรทัดเดียว รายละเอียดอยู่ในไฟล์ที่ agent ถัดไปอ่าน Claude Code อนุญาต subagent
พร้อมกัน 20 ตัวต่อ session โดยค่าเริ่มต้น พอสำหรับสาม job ที่มี reviewer สี่ตัว

**Fable ที่ประตู ครั้งเดียว** intake เป็นการเรียก Fable ครั้งเดียวต่อ job มันตัดสินว่า
issue ควรทำไหม เขียน scope ใหม่เมื่อ issue ใหญ่หรือคลุมเครือเกินไป และถามผู้เขียนเมื่อมีแค่
ผู้เขียนที่ตอบได้ คำตัดสินโพสต์เป็น comment บน issue โดยไม่แก้เนื้อหา issue คำถามไปถึงผู้เขียน
ก่อนมี spec ดังนั้น spec writer ไม่ต้องหยุดรอคำตอบ

**ความเสี่ยงกำหนดงาน script เป็นคนกำหนดเส้นทาง** intake ให้คะแนนความเสี่ยง (`low`,
`medium`, `high`) และ surfaces (`ui`, `security`) แล้ว `factory/bin/route`
เปิดหาใน `config.json`:

| | code review | ux | ui | security |
|---|---|---|---|---|
| low | Haiku | | | |
| medium | Sonnet | | | |
| high | Sonnet | | | |
| + `ui` surface | | Sonnet | Haiku | |
| + `security` surface | | | | Opus |

builder รันบน Opus เสมอ

งานเสี่ยงต่ำที่ไม่มี UI ใช้ Haiku reviewer ตัวเดียว เส้นทางทั้งหมดเห็นได้ในไฟล์เดียว
และเปลี่ยนได้โดยไม่ต้องแตะ prompt

**Scripts ตัดสินว่าใช้งานได้ไหม** gate รัน `checks.sh` ก่อน spawn reviewer ใด ๆ
และรันอีกครั้งหลัง sync กับ `main` ก่อน merge build ที่ fail กลับไปหา builder
พร้อม log ทันที gate รัน `checks.sh` จาก main checkout ดังนั้น branch แก้ checks
ที่ใช้ตัดสินตัวเองไม่ได้ และ fail ทุก branch ที่แก้หรือลบไฟล์ใน `protected_paths`
ซึ่งก็คือ checks และ config ของ factory เอง tests ไม่ได้ถูก protect เพราะ feature
ต้องแก้ tests ได้ code reviewer จะ fail test ที่ถูกทำให้อ่อนลง ถูก skip หรือถูกเขียน
เป็นกรณีพิเศษเพื่อให้ผ่าน builder ยังมี hook `SubagentStop` ที่รัน checks ก่อนจบ
เป็นการเตือน แต่ gate ยังเป็นตัวตัดสิน

**Agents ตัดสินสิ่งที่ scripts ทำไม่ได้** reviewers ไม่รัน test suite ซ้ำ แต่อ่าน
diff เพื่อดูความถูกต้อง scope ความปลอดภัย UX และความเข้ากันของหน้าตา

**หนึ่ง PR ต่อหนึ่ง issue merge ผ่าน GitHub** v1 merge ในเครื่อง ซึ่งพังเมื่อ main
checkout สกปรกหรือกำลังใช้งาน v2 merge ด้วย `gh pr merge` ดังนั้น branch protection,
required checks และประวัติ PR ใช้ได้ครบ และ main checkout ของคุณไม่ถูกแตะ ก่อน merge
branch จะ sync กับ `main` และผ่าน gate อีกรอบ เพราะ job อื่นอาจ merge ไปแล้วหลังจากทดสอบ

**คุณอนุมัติด้วยการ merge** approver merge งานที่ตัวเองจะ merge และ escalate
ที่เหลือพร้อมคำถามที่เจาะจง PR ที่ถูก escalate จะพร้อมให้รีวิว และ issue ได้ label
`factory:needs-human` merge เพื่ออนุมัติ หรือบอก factory ว่าต้องแก้อะไรด้วย
`/factory <anything>` คำพูดของคุณจะไปถึง builder เป็น `feedback-<k>.md` และ job
รันอีกรอบ ถ้าจะทิ้ง job ที่รอคุณหรือรอผู้เขียน ให้บอก factory ให้ reject: เหตุผลจะไปอยู่
บน issue, PR ปิด และ job ย้ายไป Done

**State เป็นไฟล์ จึงทำต่อได้** ทุกข้อมูลที่ orchestrator ต้องใช้อยู่ใน `factory/jobs/`
ถ้า session ตายหรือถูก compact สั่ง `/factory run` ใหม่ก็จะอ่านคิวและทำทุก job ต่อจาก
stage ของมัน

**วัดค่าใช้จ่ายต่อ job** Claude Code เขียน transcript ของแต่ละ subagent พร้อม model
และจำนวน token ต่อข้อความไว้ที่ `~/.claude/projects/<project>/<session>/subagents/`
ทุก prompt ของ factory ขึ้นต้นด้วยโฟลเดอร์ของ job ดังนั้น `factory/bin/job` รวม
transcripts ที่อ้างถึงโฟลเดอร์นั้นแล้วคิดราคาด้วย `prices_usd_per_mtok` ตัวเลขนี้คือ
ราคาเทียบเท่า API ของ agents ใน job ถ้าใช้ subscription มันบอกสัดส่วนการใช้ ไม่ใช่ยอดบิล
token ของ orchestrator เองไม่ถูกนับเข้า job รูปแบบ transcript ไม่ใช่ interface ที่มีเอกสาร
รับรอง การอัปเดต Claude Code อาจทำให้ส่วนนี้พังได้

## Guardrails

- รันเฉพาะ issue ที่มี label `factory` การติด label ต้องมีสิทธิ์ triage หรือ write
  label จึงเป็นเส้นแบ่งความไว้ใจ
- ข้อความใน issue ถึง agents ในรูปข้อมูลที่ถูกอ้างอิงใน `issue.md` โดยมี comment
  เฉพาะจากผู้เขียน issue และผู้ควบคุม factory ไม่เคยเป็นส่วนหนึ่งของ prompt
  intake ซึ่งอ่านมันเป็นตัวแรกไม่มี shell
- agents push เฉพาะ branch `factory/*` มีแค่ `factory/bin/job merge` ที่ merge
  ผ่าน `gh pr merge` factory ไม่ deploy เด็ดขาด
- หนึ่ง PR ต่อหนึ่ง issue และ build ได้ไม่เกิน `max_rounds` รอบต่อ job ก่อนถามคน

## Rails

spine (`factory/bin/job`, `route`), orchestrator skill และ dashboard เป็นของ upstream
ทุก byte (`gate` แก้ข้อความบรรทัดเดียวให้ใช้ `base_branch`) ดังนั้น job เคลื่อน merge และแสดงผลเหมือน v2 ทุกอย่าง มีแค่ชั้นที่เฉพาะกับ
repo ที่เปลี่ยน:

- **Gate** รันขั้นตอน CI ของ Rails ที่ผลขึ้นกับ branch อย่างเดียว: RuboCop,
  Brakeman, `db:prepare` และ tests ส่วน advisory audits (`bundler-audit`,
  `importmap audit`) เปลี่ยนผลเมื่อมีการประกาศ CVE ใหม่ ไม่ใช่เมื่อ branch เปลี่ยน
  จึงจะทำให้ทุก job fail พร้อมกัน ควรอยู่ใน CI หรือรันตามตารางเวลา
- **Worktrees** เป็น checkout เต็มที่ไม่มี state ที่อยู่ใน gitignore: ไม่มี
  `config/master.key`, ไม่มี `.env`, ไม่มีฐานข้อมูล, ไม่มี `tmp/pids` และไม่มี CSS
  ที่ build แล้ว ฐานข้อมูล SQLite อยู่ใต้ `storage/` แต่ละ worktree จึงได้ของตัวเอง
  แต่ test database ของ Postgres ที่ใช้ร่วมกันไม่เป็นแบบนั้น INSTALL.md จึงให้ผู้ติดตั้ง
  เลือกระหว่างฐานข้อมูลต่อ worktree หรือ `concurrency: 1` secrets เป็นการตัดสินใจตอน
  ติดตั้งอย่างชัดเจน ไม่ใช่สิ่งที่ `checks.sh` แอบ link เข้ามา
- **Dev servers** ใช้ `-P tmp/pids/server-<port>.pid` เพราะ UX และ UI reviewer
  ใช้ worktree เดียวกัน และ Rails ไม่ยอมเปิด server ตัวที่สองบน pid file ค่าเริ่มต้น
  ในแอปที่ใช้ tailwindcss-rails agents สั่ง `bin/rails tailwindcss:build` ก่อน
  เพราะเปิดด้วย `bin/rails server` ไม่ใช่ `bin/dev` จึงไม่มี watcher มา build CSS ให้
- **Hotwire และ Tailwind** เป็น stack ที่ checklists ของ agents ตั้งต้นไว้: Turbo
  Frames/Streams ก่อน JavaScript เอง, Stimulus controllers ที่เล็กและเก็บกวาดตัวเอง,
  status code ที่ Turbo ต้องการ, Turbo Stream broadcasts ที่ scope ตามผู้ใช้ และ
  utility จาก theme ของ Tailwind ที่เขียน class name เต็มเพื่อให้ Tailwind generate ได้
- **Escalation** ตามสิ่งที่ย้อนกลับยากในแอป Rails: migrations และ backfills ที่ทำลาย
  ข้อมูล, การเปลี่ยน gem, authentication และ authorization, deploy config (Kamal,
  Dockerfile, CI), credentials, mail และ recurring jobs encrypted credentials
  เป็น protected paths: ไม่มี job ไหนควรแก้มัน

## Docs

ระบบ docs มาจากโปรเจกต์ที่ใช้ workflow แบบ docs-first ร่วมกับ factory จนได้ผลแล้ว
factory เดิมตัดสินว่าผลิตภัณฑ์ควรทำอะไรจากตัว issue อย่างเดียว ระบบ docs ย้ายการตัดสินใจนั้นมาไว้
กับคนตอนวางแผน และให้ job build จากแผนที่เขียนไว้

**docs เป็น source of truth** requirement, design, milestones และ tasks อยู่ใน
`docs/` ใน version control แต่ละ agent อ่านเฉพาะส่วนที่ตารางใน CLAUDE.md บอก
intake ใช้ task entry เป็น scope ส่วน spec-writer แปลง Requirements, Completion
condition และ Tests ของ entry เป็น acceptance criteria job จึงแทบไม่ต้องเดา

**planning docs ป้องกันด้วย gate** แทนที่จะเชื่อคำสั่งใน prompt อย่างเดียว
`protected_paths` ทำให้ gate fail ทุก branch ที่แก้มัน งานที่ต้องเปลี่ยน design จึงหยุดเป็น
BLOCKED และไปถึงคนพร้อมทางเลือก ช้ากว่าให้ job แก้เอง แต่ design ยังผ่านตาคนเสมอ

**ร่าง docs จากโค้ดจริงตอนติดตั้ง** template ว่างไม่มีประโยชน์จนกว่าจะมีคนมาเติม และ
agents จะอ่าน docs ว่างแล้วไม่รู้อะไรเลย installer จึงร่างจากโค้ดและ tests และห้ามเขียน
พฤติกรรมที่ไม่เห็นในโค้ด requirement ที่มีอยู่ก่อนติด `M0` ส่วนที่ต้องเติมใน template
เขียนเป็น `<fill: ...>` ทั้งหมด จึงเช็กได้ด้วย grep เดียวว่าไม่มีอะไรค้าง

**git flow เป็นทางเลือก** โปรเจกต์ต้นแบบใช้ git flow เต็มรูปแบบ แต่การบังคับจะเปลี่ยน default
branch และ release flow ของทุก repo ที่ติดตั้ง agents อ่าน `base_branch` จาก config
อยู่แล้ว ทั้งสองแบบจึงใช้ agents ชุดเดียวกัน ต่างกันแค่ config, conventions, CLAUDE.md
และ default branch บน GitHub

**ไม่เขียนเลข issue กลับลง docs** task id ใน title ของ issue (`M<n>-T<k>: ...`)
เป็นตัวเชื่อมอยู่แล้ว การเขียนเลขกลับลง task file ซึ่งเป็น planning doc จะต้องเปิด PR
รอบสองทุก milestone `factory/bin/issues` จึงหา issue เดิมจาก title แทน และอ่าน task
file จาก `origin/<base_branch>` เพื่อไม่ให้ factory หยิบ issue ก่อนแผน merge

**บรรทัดว่างคั่นใน `progress.md`** builder ติ๊ก task ของตัวเองใน branch ของ job ถ้า
job ที่รันขนานกันแก้บรรทัดที่ติดกัน git จะ conflict ตอน merge แล้ว job ไป needs-human
แต่ถ้ามีบรรทัดว่างคั่น git merge ได้เอง

## AI-native SDLC playbook

playbook ของ Anthropic บอกว่าเมื่อ agents เขียนโค้ดแล้ว การวางแผน รีวิว และ governance
จะกลายเป็นคอขวด และทุกขั้นควรทิ้ง artifact ที่อยู่ใน version control ให้ขั้นถัดไปอ่าน
factory ทำงานแบบนั้นอยู่แล้ว ตารางนี้แสดงว่าแต่ละแนวปฏิบัติอยู่ตรงไหน

| แนวปฏิบัติใน playbook | ใน factory |
|---|---|
| Plan → Design → Build แต่ละขั้น commit artifact (`intent.md`, `spec.md`, `plan.md`) | `intake.md` (เจตนาและ scope) → `spec.md` ที่มีหัวข้อ `## Plan` (ไฟล์ ลำดับ ความเสี่ยง หลักฐาน) → `build.md` แผนอยู่ใน `spec.md` dashboard และ scripts จึงไม่ต้องรู้จักไฟล์ใหม่ |
| แผนละเอียดพอให้คนที่ไม่เคยเห็นบทสนทนาลงมือทำได้ | กฎ `## Plan` ของ spec-writer |
| คนยังรับผิดชอบการตัดสินใจเชิงวิจารณญาณ | approver escalate การตัดสินใจเชิง product, auth, เงิน, migrations, gems และ deploy config คุณอนุมัติด้วยการ merge |
| sessions ขนานกัน หนึ่ง git worktree ต่อ session เริ่มที่สองหรือสาม | หนึ่ง worktree ต่อ job, `concurrency: 3` INSTALL แนะนำให้เริ่มที่ 1 |
| งานที่ทำซ้ำเป็น subagents ใน `.claude/agents/` workflows เป็น skills | agents แปดตัวและ skill `/factory` |
| skill เป็นคำแนะนำ hook คือชั้นที่บังคับได้แน่นอน | agents ถูกบอกกฎ ส่วน gate (`checks.sh`, protected paths) และ `factory/bin/job` บังคับใช้ Stop hook ของ builder รัน checks |
| คำสั่งเดียวที่ exit non-zero เมื่อ fail | `factory/checks.sh` |
| สำหรับ bug ให้ commit test ที่ fail ก่อน แล้วแก้โดยไม่แตะ test นั้น แก้โค้ด ไม่ใช่แก้ test | กฎของ builder และ reviewer-code fail test ที่ถูกทำให้อ่อนลงหรือเขียนเป็นกรณีพิเศษ |
| รีวิวหา bug, ความปลอดภัย และความตรงกับ spec เก็บ finding ที่ block ไว้สำหรับของที่พังจริง จำกัด nit | reviewer-code, -security, -ux, -ui; `CHANGES` เฉพาะปัญหาจริง เรื่องรสนิยมไปอยู่ใต้ Notes |
| ไม่ให้ agents เข้าถึง secrets | `.claude/settings.json` ห้าม Read tool เปิด `master.key`, `config/credentials/*.key` และไฟล์ `.env` แต่ Bash ยังอ่านได้: เป็นรั้วกั้น ไม่ใช่ sandbox |
| `CLAUDE.md`/`AGENTS.md` สั้น ๆ ที่มีคำสั่ง build, test, lint ผลลัพธ์ที่ปกติ และกฎว่าเสร็จคืออะไร เพิ่มข้อแก้เมื่อ Claude ทำผิดซ้ำ | หัวข้อ `CLAUDE.md` ใน INSTALL.md |
| วัด first-pass merge rate, จำนวนรอบที่แก้, เวลาที่แต่ละ gate | รอบ ผล gate และ review ค่าใช้จ่ายและเวลาของแต่ละ job อยู่บน dashboard และใน `factory/bin/job summary` |

ที่ตั้งใจไม่ทำ: deploy gates และระดับ monitoring ของ production (factory ไม่ deploy),
managed settings (เป็นการตัดสินใจระดับองค์กร) และ evals ต่อเนื่องของ prompts ของ agents
(ควรเพิ่มเมื่อ factory มีประวัติ job จริงให้ replay)

## สิ่งที่เปลี่ยนจาก v1 (ประวัติของ upstream)

| v1 | v2 | ผู้ขอ |
|---|---|---|
| `/factory <feature>` หนึ่ง job ต่อ session | `/factory run` ทำทั้งคิว issue ครั้งละ `concurrency` job มี orchestrator เดียว | Alex; @spec2k5, @MrHossamsaraya |
| build prompt แบบ copy-paste | install prompt เดียวที่ชี้มาที่โฟลเดอร์นี้ | @felipeclavijo1736 |
| ทุก job ได้ reviewer ครบสี่ตัว | Fable intake ให้คะแนนความเสี่ยงและ surfaces แล้ว script เลือก reviewers และ models | @mptrista, @Robin-ox2mz |
| ทุกคำตัดสินเป็นความเห็นของ LLM | `checks.sh` เป็น gate ก่อนรีวิวและก่อน merge | @Robin-ox2mz |
| `git merge` ในเครื่อง ต้องการ main checkout ที่สะอาด | หนึ่ง PR ต่อ issue merge ด้วย `gh pr merge` | merge ที่พังตอนถ่ายทำ v1 |
| `/factory approve` | merge PR บน GitHub | v1 |
| spec writer อาจค้างรอคำถาม | intake ถามบน issue แล้วพัก job ไว้ | @acidrazor |
| มองไม่เห็นค่าใช้จ่าย | ค่าใช้จ่ายและเวลาต่อ job บน dashboard และในสรุปการรัน | comment ที่พบบ่อยที่สุด |
| ไม่มี license | GPLv3 และมี commercial license ให้ (จาก upstream) | @mapledev9335 |
