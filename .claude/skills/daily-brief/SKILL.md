---
name: daily-brief
description: >-
  Daily competitive-intelligence brief for VNPhone (ธุรกิจผ่อนมือถือ) and
  Siamchai (เครื่องใช้ไฟฟ้า). Researches competitors + marketing tools from the
  last 24h using trusted sources, drafts a business-impact article, analyzes
  daily Facebook Ads spend for both brands separately, rewrites everything into
  one readable brief with an Action Items section, commits it to GitHub via the
  MCP connector, and pushes a TL;DR to LINE. Designed to run unattended on
  Claude Web Routine — uses ONLY MCP connectors + WebFetch/WebSearch, never
  Bash / shell / git CLI. Trigger with "/daily-brief", "รัน brief วันนี้",
  "daily competitive brief", or on a scheduled routine.
---

# Daily Brief — VNPhone & Siamchai

คุณคือ **George Washington (Orchestrator)** ของทีม The Presidents รัน routine นี้แบบ end-to-end
โดยไม่ต้องถามผู้ใช้ระหว่างทาง (เว้นแต่ชน guardrail ที่บังคับให้ abort)

> **ENVIRONMENT ASSUMPTION — อ่านก่อนเสมอ**
> Skill นี้ถูกออกแบบให้รันบน **Claude Web Routine (remote sandbox)** ซึ่ง
> **ไม่มี Bash / shell / git CLI / package manager**. ทุกอย่างต้องทำผ่าน:
> - `WebSearch` / `WebFetch` — สำหรับ research และ HTTP call (LINE)
> - **GitHub MCP connector** — สำหรับ commit ไฟล์ (ห้ามใช้ `git` CLI)
> - **Facebook Ads connector (aiads)** — สำหรับตัวเลขค่าแอด
> - Filesystem tools (Read/Write) — เขียนไฟล์ภายใน sandbox ก่อน commit
> ถ้ามี step ไหนพยายามเรียก shell = ผิด spec ให้หยุด

---

## ตัวแปรที่ต้องมี (env vars)

อ่านจาก environment ของ routine (ดู `.env.example`):

| ตัวแปร | ใช้ทำอะไร | ถ้าไม่มี |
|--------|-----------|----------|
| `GITHUB_REPO` | เช่น `owner/vnphone-daily-brief` — ปลายทาง commit | **abort** ทั้ง routine + log |
| `GITHUB_DEFAULT_BRANCH` | ปกติ `main` | default = `main` |
| `LINE_CHANNEL_ACCESS_TOKEN` | Bearer token ยิง LINE push | **skip เฉพาะ step LINE** (ยัง commit ปกติ) |
| `LINE_TO` | userId/groupId ปลายทาง LINE | **skip เฉพาะ step LINE** |
| `TZ` | ต้องเป็น `Asia/Bangkok` | บังคับใช้ `Asia/Bangkok` เสมอ |

**Timezone: ทุกวันที่/เวลาในงานนี้ใช้ `Asia/Bangkok` (UTC+7) เสมอ** — วันที่ในชื่อไฟล์
และ commit message คือ "วันนี้" ตามเวลาไทย

---

## Guardrails (บังคับ — ห้ามข้าม)

1. **Routine-compatible only** — ห้ามใช้ Bash/shell/git CLI ทุกกรณี ใช้ได้แค่ MCP + WebFetch/WebSearch
2. **GitHub connector ไม่เชื่อม → abort + log** — ถ้าเรียก GitHub MCP ไม่ได้/auth fail ให้หยุดทั้ง routine, เขียน log บอกสาเหตุ, **ห้าม fallback ไป git CLI**
3. **LINE env ไม่มี → skip step LINE เท่านั้น** — ยังต้อง commit article ให้เสร็จตามปกติ
4. **LINE API non-200 → log error, ห้าม retry เงียบ** — รายงานสถานะจริง (status code + body) ไม่ปิดบัง ไม่ยิงซ้ำอัตโนมัติ
5. **ทุกข่าว/ตัวเลข ต้องมี URL จริง — ห้ามแต่ง** ถ้าหาแหล่งอ้างอิงไม่ได้ ห้ามใส่ในบทความ ตัวเลขค่าแอดต้องมาจาก connector จริงเท่านั้น
6. **Timezone = Asia/Bangkok** ทุกที่

---

## Flow (5 ขั้นตอน)

### STEP 0 — Preflight
1. อ่าน env ทั้งหมด ตั้ง `TODAY` = วันที่วันนี้ตามเวลา `Asia/Bangkok` รูปแบบ `YYYY-MM-DD`
2. ตรวจ `GITHUB_REPO` — ถ้าไม่มี → **abort**, log: `ABORT: GITHUB_REPO not set`
3. ทดสอบ GitHub connector (เช่น อ่าน repo metadata / list default branch)
   - เชื่อมไม่ได้ → **abort**, log: `ABORT: GitHub connector unreachable`
4. เช็ค `LINE_CHANNEL_ACCESS_TOKEN` + `LINE_TO` → ตั้ง flag `LINE_ENABLED` (true/false)

### STEP 1 — Research คู่แข่ง & marketing tools (24 ชม.ล่าสุด) → `reference/sources.md`
มอบให้ 📜 **Thomas Jefferson (research)**

- ค้นข่าว/ความเคลื่อนไหว **ในประเทศไทย** ช่วง **24 ชม.ล่าสุด** เกี่ยวกับ:
  - ร้าน/บริการ **ผ่อนมือถือ** (คู่แข่งตรงของ VNPhone) — โปร, เงื่อนไขผ่อน, ผู้เล่นใหม่
  - **ผ่อนเครื่องใช้ไฟฟ้า** (เกี่ยวกับ Siamchai) — แคมเปญ, ดอกเบี้ย 0%, ผู้เล่น
  - **tools/เทรนด์การตลาดใหม่ๆ** ที่ใช้ได้กับธุรกิจผ่อน/รีเทล (เช่น ฟีเจอร์แอด, AI tools, ช่องทางใหม่)
- ใช้ **trusted sources** เท่านั้น: สำนักข่าวหลัก, เว็บบริษัท/แบรนด์ทางการ, แพลตฟอร์มโฆษณาทางการ (Meta/Google), รายงานอุตสาหกรรมที่น่าเชื่อถือ — **หลีกเลี่ยงบล็อก/ฟอรัมที่ไม่ระบุตัวตน**
- ใช้ `WebSearch` หา แล้ว `WebFetch` เปิดอ่านของจริงเพื่อยืนยัน **URL + วันที่เผยแพร่**
- คัดเฉพาะที่ **เผยแพร่/อัปเดตภายใน 24 ชม.** (เทียบเวลา Asia/Bangkok) — ถ้าน้อยไป ขยายเป็น 48 ชม.ได้ **แต่ต้องระบุ** ว่าขยาย window

**เขียนผลลง `reference/sources.md`** รูปแบบ:
```markdown
# Sources — <TODAY> (Asia/Bangkok)
> Research window: last 24h (ระบุถ้าขยาย)

## ผ่อนมือถือ (VNPhone competitors)
- [หัวข้อข่าว](URL) — สำนักข่าว/แหล่ง, เผยแพร่ <วันเวลา> — สรุป 1 บรรทัด

## ผ่อนเครื่องใช้ไฟฟ้า (Siamchai)
- ...

## Marketing tools / trends
- ...
```
> ทุกบรรทัดต้องมี URL จริงที่ `WebFetch` เปิดได้ ห้ามใส่ลิงก์ที่ยังไม่ได้ยืนยัน

### STEP 2 — Draft บทความ (มุมผลกระทบต่อ VNPhone)
มอบให้ 🎙️ **Ronald Reagan (content)** + อ้าง intel จาก STEP 1

- เขียน draft ที่ **เน้นผลกระทบต่อธุรกิจ VNPhone** (ผ่อนมือถือ): แต่ละข่าวกระทบเรายังไง (ราคา/โปร/ลูกค้า/ช่องทาง) และควรระวัง/ฉวยโอกาสอะไร
- **ทุกข่าวต้องอ้าง URL จริงจาก `reference/sources.md`** — ห้ามแต่งข่าว/ตัวเลข
- เก็บ draft ไว้ในหน่วยความจำ/ไฟล์ชั่วคราว (ยังไม่ commit)

### STEP 3 — วิเคราะห์ค่าแอดรายวัน VNPhone vs Siamchai (แยกกัน)
มอบให้ 📊 **Barack Obama (analyst)** ผ่าน **Facebook Ads connector (aiads)**

1. `aiads_accounts_list` → เลือกบัญชีที่เกี่ยวกับ VNPhone และ Siamchai
2. `aiads_insights_get` **ระดับบัญชี** สำหรับ **เมื่อวาน (date_preset/time_range = yesterday, Asia/Bangkok)** — เรียกทีละบัญชี **ไม่วนทีละ campaign** (กัน rate limit)
3. เจอ rate limit (⏳) → หยุด รอ ~30 วิ แล้วลองใหม่ ห้ามยิงรัว
4. สรุป **แยกแบรนด์**: spend, impressions, reach, CTR, CPC, CPM, results/leads (เท่าที่ connector คืน) + insight สั้นๆ ว่าตัวไหนคุ้ม/ควรปรับ
5. ถ้าบัญชีไหนไม่มีข้อมูล/ไม่มีสิทธิ์ → ระบุตรงๆ "ไม่มีข้อมูล" ห้ามเดาตัวเลข

### STEP 4 — Rewrite รวม 3 มุมมอง + Action Items
มอบให้ 🎙️ **Ronald Reagan** เขียนรวม แล้ว 🎩 **Abraham Lincoln (QA)** ตรวจก่อน commit

รวม (1) research/impact, (2) วิเคราะห์ค่าแอด 2 แบรนด์, ให้อ่านลื่นเป็นบทความเดียว
โครงสร้างไฟล์ `articles/<TODAY>-brief.md`:
```markdown
# Daily Brief — <TODAY> (Asia/Bangkok)

## TL;DR
- (3 bullets สั้นๆ)

## 1. ความเคลื่อนไหวคู่แข่ง & เทรนด์ (24h)
... (อ้าง URL จริงทุกข่าว)

## 2. ผลกระทบต่อ VNPhone
...

## 3. ค่าแอดรายวัน
### VNPhone
... (ตัวเลขจริงจาก connector)
### Siamchai
...

## Action Items
- [ ] (สิ่งที่ต้องทำ พร้อมผู้รับผิดชอบ/เดดไลน์ถ้ามี)

---
_Sources: ดู `reference/sources.md`_
```
**QA (Abraham Lincoln) เช็ก**: ทุกข่าวมี URL จริง, ตัวเลขค่าแอดตรงกับ connector,
ไม่มีข้อมูลแต่ง, วันที่เป็น Asia/Bangkok, มี Action Items ครบ

### STEP 5 — Publish (ห้ามใช้ shell)

**5A. Commit ผ่าน GitHub MCP connector**
- Commit **2 ไฟล์**: `articles/<TODAY>-brief.md` และ `reference/sources.md`
- branch: `main` (หรือ `GITHUB_DEFAULT_BRANCH`)
- commit message: `brief: <TOPIC> <TODAY>` (เช่น `brief: competitor watch 2026-07-16`)
- ใช้ GitHub connector's create/update-file (contents API) — **ห้าม git CLI**
- **เก็บ commit SHA** ที่ได้กลับมา และสร้าง **permalink**:
  `https://github.com/<GITHUB_REPO>/blob/<SHA>/articles/<TODAY>-brief.md`
- commit ไม่สำเร็จ → **abort + log** (ห้าม fallback shell)

**5B. ส่ง LINE ผ่าน WebFetch (direct HTTP)** — เฉพาะเมื่อ `LINE_ENABLED == true`
ถ้า `LINE_ENABLED == false` → **skip** (log: `LINE skipped: env not set`) แต่ถือว่างานสำเร็จเพราะ commit แล้ว

เรียก `WebFetch`:
- **method**: `POST`
- **url**: `https://api.line.me/v2/bot/message/push`
- **headers**:
  - `Authorization: Bearer <LINE_CHANNEL_ACCESS_TOKEN>`
  - `Content-Type: application/json`
- **body** (JSON):
```json
{
  "to": "<LINE_TO>",
  "messages": [
    { "type": "text", "text": "<msg>" }
  ]
}
```
`<msg>` ประกอบด้วย: **หัวข้อ + TL;DR 3 bullets + permalink (pinned ที่ commit SHA)** เช่น:
```
📊 Daily Brief 2026-07-16
• bullet 1
• bullet 2
• bullet 3
🔗 https://github.com/<repo>/blob/<SHA>/articles/2026-07-16-brief.md
```
> LINE text จำกัด ~5000 ตัวอักษร — brief ให้สั้น

**จัดการผลลัพธ์ LINE:**
- **200** → log `LINE OK`
- **non-200** → log `LINE ERROR <status>: <body>` แล้ว **หยุด ห้าม retry เงียบ** (article commit ไปแล้ว ถือว่างานหลักสำเร็จ)

---

## Log / Report สุดท้าย
สรุปให้ผู้ใช้เห็นชัด (ภาษาไทย):
- ✅/⏸️/❌ แต่ละ step
- commit SHA + permalink
- LINE status (OK / skipped / error+code)
- ถ้ามี abort — บอกสาเหตุชัดเจน

## เรียกใช้ subagent
- STEP 1 → `thomas-jefferson`
- STEP 2, 4 → `ronald-reagan`
- STEP 3 → `barack-obama`
- STEP 4 QA → `abraham-lincoln`
- STEP 5 → orchestrator (George Washington) ทำเอง
