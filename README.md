# VNPhone Daily Brief 🦸

Repo นี้เก็บ **Claude Skill** ชื่อ `daily-brief` ที่รันเป็น **Claude Web Routine**
(remote sandbox — ไม่มี Bash/shell/git CLI) เพื่อสร้าง "brief ข่าวกรองคู่แข่ง + ค่าแอดรายวัน"
ของ 2 แบรนด์: **VNPhone** (ผ่อนมือถือ) และ **Siamchai** (เครื่องใช้ไฟฟ้า)

ทีมทำงานสไตล์ US Presidents multi-agent (George Washington orchestrate → Thomas Jefferson / Ronald Reagan / Barack Obama / Abraham Lincoln)

## Skill ทำอะไร (5 ขั้น)

1. **Research (24h)** — คู่แข่งผ่อนมือถือ, ผ่อนเครื่องใช้ไฟฟ้า, tools การตลาดใหม่ๆ ในไทย จาก trusted sources → เขียนลง `reference/sources.md` (ทุกลิงก์เป็น URL จริง)
2. **Draft** — บทความเน้น **ผลกระทบต่อธุรกิจ VNPhone** (ทุกข่าวอ้าง URL จริง ห้ามแต่ง)
3. **Analyze ads** — วิเคราะห์ค่าแอดรายวัน VNPhone และ Siamchai **แยกกัน** ผ่าน Facebook Ads connector (ตัวเลขจริงเท่านั้น)
4. **Rewrite** — รวม 3 มุมมองเป็นบทความเดียวอ่านลื่น + ปิดท้ายด้วย **Action Items**
5. **Publish** — commit `articles/YYYY-MM-DD-brief.md` + `reference/sources.md` ผ่าน **GitHub connector**, แล้วส่ง **TL;DR ไป LINE** ผ่าน WebFetch

## โครงสร้าง repo

```
vnphone-daily-brief/
├── .claude/skills/daily-brief/SKILL.md   ← หัวใจ: instruction ทั้งหมด + guardrails
├── articles/                              ← บทความ brief รายวัน (YYYY-MM-DD-brief.md)
├── reference/sources.md                   ← แหล่งข่าวที่ยืนยันแล้ว (เขียนทับทุกวัน)
├── .env.example                           ← ตัวอย่าง env vars
├── .gitignore
└── README.md
```

---

## Running in Claude Web Routine

Skill นี้ออกแบบให้รันบน **remote sandbox** — **ใช้ได้เฉพาะ MCP connectors + WebFetch/WebSearch, ห้าม Bash/shell/git CLI**

### 1) ตั้ง GitHub connector (จำเป็น)
- ไปที่ **claude.ai → Settings → Connectors** แล้วเชื่อม **GitHub connector** (ให้สิทธิ์เข้าถึง repo `GITHUB_REPO`)
- Skill ใช้ connector นี้ในการ **create/update file + commit** (ไม่ใช้ `git` CLI)
- ⚠️ ถ้า connector ไม่เชื่อม → routine จะ **abort + log** ตาม guardrail (ไม่ fallback ไป shell)
- ต้องการยิง LINE ด้วย: ไม่ต้องต่อ connector เพิ่ม — ใช้ WebFetch ตรงไป LINE API

### 2) ตั้ง Environment Variables
ตั้งใน routine settings (ดู `.env.example`):

| ตัวแปร | จำเป็น | หมายเหตุ |
|--------|:------:|----------|
| `GITHUB_REPO` | ✅ | `owner/repo` — ถ้าไม่มี = abort |
| `GITHUB_DEFAULT_BRANCH` | – | default `main` |
| `LINE_CHANNEL_ACCESS_TOKEN` | – | ไม่มี = ข้าม step LINE (ยัง commit) |
| `LINE_TO` | – | userId/groupId ปลายทาง |
| `TZ` | – | บังคับ `Asia/Bangkok` |

**หา LINE token:** LINE Developers Console → สร้าง Messaging API channel → คัดลอก *Channel access token* และ *userId/groupId* ปลายทาง

### 3) ตั้ง Schedule
- claude.ai → **Routines / Scheduled tasks** → สร้าง routine ใหม่
- **Prompt:** `รัน skill daily-brief` (หรือ `/daily-brief`)
- **Timezone:** `Asia/Bangkok`
- **แนะนำเวลา:** ทุกวัน **08:00 น.** (ได้ข่าว 24h ล่าสุด + ตัวเลขแอดของเมื่อวานครบ)
- ผูก connector: GitHub + Facebook Ads (aiads) กับ routine นี้

### 4) ผลลัพธ์แต่ละวัน
- ไฟล์ `articles/YYYY-MM-DD-brief.md` ถูก commit เข้า `main`
- LINE ได้ข้อความ: หัวข้อ + TL;DR 3 bullets + permalink (pinned commit SHA)

---

## Guardrails (สรุป)
- **Routine-compatible only** — ห้าม Bash/shell/git CLI
- **GitHub connector ไม่เชื่อม → abort + log**
- **LINE env ไม่มี → skip เฉพาะ step LINE** (ยัง commit)
- **LINE API non-200 → log error, ห้าม retry เงียบ**
- **ทุกข่าว/ตัวเลข ต้องมี URL/แหล่งจริง — ห้ามแต่ง**
- **Timezone: Asia/Bangkok** เสมอ

## หมายเหตุความปลอดภัย
- `.env` อยู่ใน `.gitignore` — **ห้าม commit token จริง**
- token เก็บใน routine env vars เท่านั้น
