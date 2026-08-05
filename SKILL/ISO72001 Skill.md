---
name: iso72001-skill
description: >-
  Maps user filename ISO72001 to ISO/IEC 27001 Information Security Management
  System (ISMS). Use when agents discuss ISMS, Annex A controls, SOA, risk
  treatment, or mapping TII trust controls to 27001 — unless a source PDF
  explicitly names another standard.
---

# ISO72001 Skill → **ISO/IEC 27001** (ISMS)

## Naming clarification

| ที่ผู้ใช้พิมพ์ | ความหมายที่ใช้ในสกิลนี้ |
|----------------|-------------------------|
| `ISO72001 Skill.md` | **ISO/IEC 27001** — Information Security Management System (ISMS) |

ใน pitch PDF *Love Style Thailand* ที่สกัดได้ **ไม่ได้ระบุ ISO 72001/27001 โดยตรง** — จึงใช้การแมปมาตรฐานตามที่ระบุในคำสั่งโปรเจกต์

ถ้าเอกสารต้นทางระบุ **ISO/IEC 42001** หรือมาตรฐานอื่น ให้ทำตามเอกสารนั้นและอัปเดตสกิลนี้

## When to use

- ออกแบบ/แมป **ISMS** กับ TII (Passport, Gate, Audit, Crypto)
- พูดถึง Statement of Applicability (SoA), risk assessment, Annex A
- เชื่อม PDPA มาตรการความมั่นคงปลอดภัย กับ control framework สากล

## Core idea (ภาษาธรรมดา)

ISO/IEC 27001 กำหนดให้มี **ระบบบริหารความมั่นคงปลอดภัยสารสนเทศ**: บริบทองค์กร → ผู้นำ → การวางแผนความเสี่ยง → สนับสนุน → ปฏิบัติการ → ประเมินผล → ปรับปรุง

ไม่ได้ “รับรอง PDPA อัตโนมัติ” แต่ช่วยโครงสร้าง control + หลักฐาน

## วงจรที่ agent ควรตรวจ

```
- [ ] ขอบเขต ISMS ชัด (ระบบ/องค์กรที่ครอบคลุม)
- [ ] ประเมินความเสี่ยงข้อมูลและ AI access paths
- [ ] มี SoA / controls ที่เลือกพร้อมเหตุผล
- [ ] Access control + cryptography + logging สอดคล้องจริง
- [ ] Incident / supplier security มีกระบวนการ
- [ ] Internal audit + management review มีรอบ
```

## แมปคร่าว ๆ ไปยัง TII (hints ไม่ใช่ certificate mapping ทางการ)

| ธีม 27001 | TII / PDPA |
|-----------|------------|
| Access control | Privacy Gate, Allow/Deny, Passport scope |
| Cryptography | RSA-3072 / ECC, AES-256-GCM, SHA-3 |
| Supplier relationships | Third-Party Trust, DPA, Trust ★ |
| Logging & monitoring | Audit metadata (ไม่เก็บ PII เกินจำเป็น) |
| Incident management | Legal clock 72h + ประกาศแจ้งเหตุละเมิด 2565 |
| Secure development / change | Issue Passport workflow, policy versioning |

อ้างอิงไทยที่คู่กัน: **ประกาศมาตรการความมั่นคงปลอดภัยของข้อมูลส่วนบุคคล พ.ศ. 2565**

## สิ่งที่ห้ามพูดเกินจริง

- “มี TII = ได้ 27001 certified”
- “ISO72001” เป็นเลขมาตรฐานจริงโดยไม่แก้ในเนื้อหา — ในเอกสารนี้ต้องชี้ว่าหมายถึง **27001**

## Cross-links

- `PDPA Skill.md` — ม.37 ความมั่นคงปลอดภัย
- `SOC2 Skill.md` — Trust Services เทียบเคียง
- `ISO47000 Skill.md` — AI Management (42001) คนละเรื่องกับ ISMS
- Platform: Trust Status + Crypto pills
