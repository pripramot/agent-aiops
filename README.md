# Agent AIOps 🔬

> แหล่งรวมเครื่องมือ Digital Forensics ยุคใหม่ — ขับเคลื่อนด้วย AI

[![GitHub Pages](https://github.com/pripramot/agent-aiops/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/pripramot/agent-aiops/actions/workflows/deploy-pages.yml)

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

## การ Deploy อัตโนมัติ

เมื่อ push โค้ดไปที่ `main` branch และมีการเปลี่ยนแปลงใน `apps/web/` — GitHub Actions จะ deploy หน้าเว็บไปยัง GitHub Pages โดยอัตโนมัติ

🌐 **GitHub Pages:** `https://pripramot.github.io/agent-aiops`

## เครื่องมือที่รองรับ

- **MVT** — Mobile Verification Toolkit (iOS & Android spyware detection)
- **ALEAPP** — Android Logs Events And Protobuf Parser
- **iLEAPP** — iOS Logs Events And Plists Parser
- **AvillaForensics** — All-in-one mobile data extraction
- **Whapa** — WhatsApp forensics analyzer
- **Sleuth Kit / Autopsy** — Disk image analysis

## License

MIT © [pripramot](https://github.com/pripramot)