# Agent AIOps 🔬

> แหล่งรวมเครื่องมือ Digital Forensics ยุคใหม่ — ขับเคลื่อนด้วย AI

[![Deploy GitHub Pages](https://github.com/pripramot/agent-aiops/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/pripramot/agent-aiops/actions/workflows/deploy-pages.yml)

🌐 **GitHub Pages:** <https://pripramot.github.io/agent-aiops>

## โครงสร้าง Monorepo

```
agent-aiops/
├── apps/
│   └── web/          # GitHub Pages landing page (HTML + Tailwind CSS)
├── packages/
│   └── shared/       # Shared utilities and constants
└── .github/
    └── workflows/    # CI/CD — auto-deploy to GitHub Pages
```

## แพ็กเกจ

| เส้นทาง | คำอธิบาย |
|---------|----------|
| `apps/web` | หน้าเว็บ Landing Page ภาษาไทย ใช้ Tailwind CSS รองรับมือถือ 100% |
| `packages/shared` | Logic และ constants ที่ใช้ร่วมกันทั่วทั้งโปรเจกต์ |

## การตั้งค่า GitHub Pages

> **สำคัญ:** ต้องตั้งค่า GitHub Pages ให้ใช้ **GitHub Actions** เป็นแหล่ง deploy ก่อน
> ถ้าไม่ตั้งค่า จะแสดง README.md แทนหน้าเว็บจริง

1. ไปที่ **Settings** → **Pages** ของ Repository
2. ในส่วน **Source** เลือก **GitHub Actions**
3. Push โค้ดไปที่ `main` branch หรือกด **Run workflow** ใน Actions tab

Workflow จะ deploy ไฟล์จาก `apps/web/` ไปยัง GitHub Pages โดยอัตโนมัติ

## เริ่มต้นพัฒนา

```bash
# Clone the repository
git clone https://github.com/pripramot/agent-aiops.git
cd agent-aiops

# แก้ไขหน้าเว็บ — เปิด apps/web/index.html ในเบราว์เซอร์ หรือใช้ Live Server ใน VS Code

# แก้ไข shared utilities
code packages/shared/index.js
```

## เครื่องมือที่รองรับ

- **MVT** — Mobile Verification Toolkit (iOS & Android spyware detection)
- **ALEAPP** — Android Logs Events And Protobuf Parser
- **iLEAPP** — iOS Logs Events And Plists Parser
- **AvillaForensics** — All-in-one mobile data extraction
- **Whapa** — WhatsApp forensics analyzer
- **Sleuth Kit / Autopsy** — Disk image analysis

## แนวทางการพัฒนาเพิ่มเติม

### ระยะสั้น (Quick Wins)
- **เพิ่ม `package.json` ที่ root** — ใช้ npm workspaces จัดการ monorepo ได้สะดวกขึ้น
- **เพิ่ม `.nojekyll`** ใน `apps/web/` — ป้องกัน Jekyll ประมวลผลไฟล์ (ไฟล์นี้จะถูก deploy ไปพร้อมกับ artifact)
- **เพิ่ม Linter (ESLint / Prettier)** — รักษาคุณภาพโค้ดให้สม่ำเสมอ

### ระยะกลาง (Feature Development)
- **สร้าง Dashboard UI (`apps/dashboard`)** — หน้า Web App สำหรับอัปโหลดและวิเคราะห์ไฟล์
- **สร้าง API Backend (`apps/api`)** — REST/GraphQL API สำหรับรันเครื่องมือ Forensics
- **เพิ่ม `packages/forensics-core`** — wrapper สำหรับเรียกใช้ MVT, ALEAPP, iLEAPP ผ่าน Node.js
- **เพิ่ม Unit Tests** — ใช้ Vitest หรือ Jest ทดสอบ shared utilities

### ระยะยาว (Architecture)
- **ใช้ Turborepo หรือ Nx** — จัดการ build/test/cache ของ monorepo อย่างมีประสิทธิภาพ
- **Docker Compose** — สร้าง container สำหรับแต่ละเครื่องมือ Forensics
- **AI Agent Pipeline** — ใช้ LangChain / CrewAI เชื่อมต่อเครื่องมือเข้ากับ AI วิเคราะห์อัตโนมัติ
- **ระบบ Authentication** — จำกัดสิทธิ์การเข้าถึงข้อมูลที่ละเอียดอ่อน

## License

MIT © [pripramot](https://github.com/pripramot)