---
name: iso47000-skill
description: >-
  Filename ISO47000 kept as requested; body maps primarily to ISO/IEC 42001 AI
  Management System (AIMS), with a note on ISO 37000 governance. Use for AI
  governance, AI risk, human oversight, and linking TII Passport/Trust to an
  AI management system.
---

# ISO47000 Skill → **ISO/IEC 42001** (AIMS) [ชื่อไฟล์คงตามที่ผู้ใช้ขอ]

## Naming clarification

ผู้ใช้ตั้งชื่อไฟล์ `ISO47000 Skill.md` — **ไม่มีมาตรฐานสากลที่ใช้กันแพร่หลายในชื่อ “ISO 47000” สำหรับ AI trust ในบริบทนี้**

| ความเป็นไปได้ | มาตรฐานจริง | ใช้เมื่อ |
|---------------|-------------|---------|
| **หลัก (ใช้ในสกิลนี้)** | **ISO/IEC 42001** — Artificial Intelligence Management System (AIMS) | บริหาร AI ทั้งวงจรชีวิต ความเสี่ยง จริยธรรม accountability |
| ทางเลือกที่เลขใกล้ | **ISO 37000** — Governance of organizations | ธรรมาภิบาลองค์กรระดับ board (ไม่ใช่ AIMS โดยตรง) |

Pitch PDF ที่สกัดได้พูดธีม **AI Passport / SSL for AI / Risk Score / Human in the loop** — สอดคล้องกับแนว **AI management + oversight** มากกว่า ISMS อย่างเดียว จึงแมปหลักไป **42001**

ถ้าเอกสารต้นฉบับระบุเลขมาตรฐานอื่น ให้ทำตามเอกสารนั้น

## When to use

- ออกแบบนโยบายบริหาร AI, human oversight, AI risk tier
- เชื่อม Trust Passport / Guardian / DPIA กับระบบบริหาร AI ขององค์กร
- แยกงาน **42001 (AI)** ออกจาก **27001 (ISMS)** และ **PDPA (ข้อมูลส่วนบุคคล)**

## Core idea (ภาษาธรรมดา)

ISO/IEC 42001 ช่วยให้องค์กรมี **ระบบบริหาร AI**: นโยบาย, บทบาท, ประเมินผลกระทบ/ความเสี่ยง AI, lifecycle controls, ซัพพลายเออร์ AI, การติดตามและปรับปรุง

TII ช่วย **enforce trust & access** — ไม่ได้แทนที่ AIMS ทั้งองค์กร

## หลักที่เข้ากับ TII

1. **AI มีตัวตนและผู้รับผิดชอบ** → Passport + Guardian/Owner  
2. **Purpose-bound use** → Purpose Registry + Gate  
3. **Risk-based controls** → Trust ★, Risk Authority, DPIA signals  
4. **Human oversight** สำหรับความเสี่ยงสูง → step-up / Human in the loop  
5. **Transparency & accountability** → decision metadata / audit (ไม่เก็บ PII เกินจำเป็น)  
6. **Supplier / third-party AI** → Trust Management + Allow/Deny  

## Agent checklist

```
- [ ] แยก ISMS (27001) กับ AIMS (42001) — คนละระบบ แต่อาจใช้หลักฐานร่วม
- [ ] ทุก AI production มี Guardian และ Passport ที่ยังไม่ revoke
- [ ] High-risk AI มีการประเมิน + การอนุมัติคน
- [ ] การใช้ข้อมูลส่วนบุคคลของ AI ผ่าน PDPA Legal Basis / ROPA
- [ ] Monitoring + revocation มีผลจริงเมื่อ trust ตก
- [ ] ไม่เคลมว่า “ใช้ TII = certified 42001”
```

## เทียบกับสกิลอื่น

| สกิล | โฟกัส |
|------|--------|
| `ISO72001 Skill.md` | **27001** ความมั่นคงปลอดภัยสารสนเทศ |
| `ISO47000 Skill.md` (ไฟล์นี้) | **42001** ระบบบริหาร AI |
| `PDPA Skill.md` | กฎหมายข้อมูลส่วนบุคคลไทย |

## Cross-links

- `PDPA Skill.md` · `Lawful Basis Skill.md` · `RoPa Skill.md`
- Platform screens: Passport, Trust, DPIA Support, Verify
