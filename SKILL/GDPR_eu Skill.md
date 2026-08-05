---
name: gdpr-eu-skill
description: >-
  GDPR EU key articles vs Thailand PDPA parallels and TII relevance. Use when
  comparing EU GDPR to PDPA, drafting bilingual compliance notes, or mapping
  Legal Basis / DPIA / breach clocks across regimes.
---

# GDPR_eu Skill (GDPR EU ↔ PDPA · TII)

## When to use

- เปรียบเทียบ **GDPR (EU)** กับ **PDPA ไทย** สำหรับดีไซน์ TII / เอกสารลูกค้าข้ามชาติ
- แมป Legal Basis, DPIA, breach, roles โดยไม่ผสมกฎหมายสองฉบับเป็นอันเดียว
- เขียนข้อความ EN ในเดโมให้ขนานกับศัพท์ PDPA

## หลักการร่วม (สูง ๆ)

ทั้งสองฉบับยึดแนว: ฐานกฎหมาย · วัตถุประสงค์จำกัด · minimization · สิทธิเจ้าของข้อมูล · accountability · ความมั่นคงปลอดภัย · (มักมี) DPIA เมื่อเสี่ยงสูง

**อย่าใช้ GDPR แทน PDPA ในกิจกรรมที่เกิดในไทย** — ใช้เป็นคู่เทียบและเมื่อมีองค์ประกอบ EU จริง

## ตารางเทียบแบบภาษาธรรมดา

| ธีม | GDPR (แนวอ้างอิง) | PDPA ไทย (แนวขนาน) | TII |
|-----|-------------------|---------------------|-----|
| บทบาท | Controller / Processor | ผู้ควบคุม / ผู้ประมวลผล | Trust Authority — ไม่ใช่ controller ของข้อมูลลูกค้าทั้งหมด |
| ฐานกฎหมายทั่วไป | Art. 6 | ม.24 | Legal Basis registry + Gate |
| ข้อมูลอ่อนไหว | Art. 9 | ม.26 | ตรวจเข้ม / มักต้อง DPIA |
| ความยินยอม | Art. 7 (+เงื่อนไข) | ม.19 | Consent status real-time |
| สิทธิเจ้าของข้อมูล | Ch. III (เช่น Art. 12–22) | ม.30–36 | นาฬิกา DSR (เดโม ~30d) |
| Minimization | Art. 5(1)(c) | ม.22 | Scope / field deny |
| บันทึกกิจกรรม | Art. 30 | ม.39 ROPA | Processing Activity ID ↔ Passport |
| DPIA | Art. 35 | แนวทาง DPIA ตามบริบท PDPA / ความเสี่ยงสูง | Assess→Gate→Passport→Audit |
| Breach notify | Art. 33 (~72h ต่อ supervisory authority) | ประกาศแจ้งเหตุละเมิด **พ.ศ. 2565** | Legal clock 72h ในเดโม |
| DPO | Art. 37–39 | ม.41–42 | บทบาทผู้อนุมัติใน workflow |
| โอนข้ามแดน | Ch. V | ม.28–29 | Policy / trust เงื่อนไขการเชื่อม |

ตัวเลขมาตรา GDPR ข้างต้นเป็น **จุดอ้างอิงบท** — ไม่ใช่การแปลกฎหมายอย่างเป็นทางการ

## สิ่งที่ต่างกัน (ระวัง)

- เกณฑ์บังคับใช้ / ค่าปรับ / หน่วยงานกำกับคนละชุด (**PDPC** vs EU supervisory authorities)
- รายละเอียดฐานกฎหมายและข้อยกเว้น **ไม่ copy-paste**
- “Legitimate interests” (GDPR) ≈ ทิศทาง ม.24(5) แต่ต้องทำ LIA ตามบริบทไทย/องค์กร

## TII relevance

1. Gateway ตรวจ Purpose + Legal Basis ก่อนเข้าถึง — ใช้ได้ทั้งดีไซน์ PDPA และแนว GDPR accountability  
2. ไม่เก็บ Data Subject PII ใน TII ช่วยลดขอบเขตประมวลผลของ Trust layer  
3. Audit metadata รองรับ accountability ทั้งสองระบอบ  
4. เมื่อมีโอนข้อมูลไป EU/จาก EU — แยกวิเคราะห์ transfer tools (ไม่ใช่แค่มี Passport)

## Agent checklist

```
- [ ] ระบุกฎหมายหลักของกิจกรรม (PDPA / GDPR / ทั้งคู่)
- [ ] ตารางเทียบใช้เพื่อสื่อสาร — ไม่ใช้แทนคำปรึกษาทนาย
- [ ] Legal Basis code ในระบบตรงระบอบที่ใช้จริง
- [ ] Breach clock และผู้รับแจ้งถูกต้องตามระบอบ
- [ ] ไม่เคลมว่า Passport = GDPR adequacy / certification
```

## Cross-links

- `PDPA Skill.md` · `Lawful Basis Skill.md` · `RoPa Skill.md`
- `SOC2 Skill.md` (Privacy criterion) · `ISO72001 Skill.md` / `ISO47000 Skill.md`
- Demo: `code/platform/` Legal Clock + DPIA Support
