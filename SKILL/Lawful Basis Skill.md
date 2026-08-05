---
name: lawful-basis-skill
description: >-
  Thailand PDPA lawful bases (ม.24, ม.26), consent vs other bases, and how TII
  verifies Legal Basis before access. Use when agents work on Legal Basis,
  consent, Privacy Gate, Purpose Registry, or VERIFY BEFORE ACCESS checks.
---

# Lawful Basis Skill (PDPA · TII)

## When to use

- ออกแบบ/ตรวจ **ฐานกฎหมาย** ก่อนประมวลผลข้อมูลส่วนบุคคล
- เชื่อม **Purpose ID ↔ Legal Basis** ใน TII Privacy Gate / Passport
- แยกกรณีใช้ **ความยินยอม (ม.19)** กับฐานอื่นใน **ม.24 / ม.26**
- รีวิว Allow/Deny หรือ Deny-by-Default เมื่อ Legal Basis ไม่ครบ

## Core rules

1. **ไม่มีฐานกฎหมาย = ห้ามประมวลผล** (และใน TII = **DENY by default**)
2. **Consent ไม่ใช่ฐานเดียว** — ใช้เมื่อเหมาะสม ไม่ทดแทนฐานอื่นโดยไม่จำเป็น
3. **ข้อมูลทั่วไป → ม.24** · **ข้อมูลอ่อนไหว → ม.26** (เงื่อนไขเข้มกว่า)
4. TII **ตรวจสอบ metadata** (Purpose ID, Legal Basis code, Controller, Consent status) — **ไม่เก็บเนื้อหา PII ของ Data Subject**
5. การเปลี่ยนวัตถุประสงค์ต้องมีฐานใหม่รองรับ (อ้างอิงหลัก ม.21 / ม.27 ตามบริบท)

## ม.24 — ข้อมูลส่วนบุคคลทั่วไป (สรุปภาษาธรรมดา)

ฐานที่ใช้บ่อย (ไม่ใช่ข้อความกฎหมายเต็ม):

| ฐาน (แนวทาง) | ใช้เมื่อโดยย่อ |
|--------------|----------------|
| ความยินยอม | เจ้าของข้อมูลให้ความยินยอมอย่างชัดเจน (ดู ม.19 ด้วย) |
| สัญญา ม.24(3) | จำเป็นต่อการทำ/ปฏิบัติตามสัญญากับเจ้าของข้อมูล |
| ประโยชน์โดยชอบด้วยกฎหมาย ม.24(5) | LIA / สมดุลผลประโยชน์ — ต้องประเมินและบันทึก |
| หน้าที่ตามกฎหมาย ม.24(6) | จำเป็นเพื่อปฏิบัติตามกฎหมาย |
| ฐานอื่นใน ม.24 | เช่น ชีวิต/สุขภาพฉุกเฉิน, ภารกิจสาธารณะ — ใช้เมื่อเข้าเงื่อนไขจริง |

> อย่า invent quote มาตรา — อ้างรหัสฐาน + เหตุผลธุรกิจที่ตรวจได้

## ม.26 — ข้อมูลอ่อนไหว

- ครอบคลุมหมวดอ่อนไหวตามกฎหมาย (เช่น สุขภาพ ชีวภาพ ความคิดเห็นทางการเมือง ประวัติอาชญากรรม ฯลฯ ตามที่กฎหมายกำหนด)
- **ต้องมีเงื่อนไข ม.26 รองรับ** — ไม่ใช้ ม.24 ทั่วไปแทน
- ใน TII: topic/field อ่อนไหว → ตรวจ Legal Basis แบบเข้ม + มักต้อง step-up / DPIA

## Consent (ม.19) vs ฐานอื่น

| | Consent | ฐานอื่น (เช่น สัญญา / LIA) |
|---|---------|---------------------------|
| เมื่อเหมาะ | การตลาด, การใช้ทางเลือก, กรณีกฎหมายชี้ชัดว่าต้องยินยอม | จำเป็นตามสัญญา/กฎหมาย/ประโยชน์โดยชอบ |
| ความเสี่ยง | ถอนง่าย → ต้องหยุดใช้ตาม scope | ใช้ consent แทนโดยไม่จำเป็น = ออกแบบผิด |
| TII | ตรวจ Consent ID/version/withdrawal แบบ real-time | ตรวจ Legal Basis code ใน registry |

## TII ตรวจ Legal Basis อย่างไร

Checklist ก่อน ALLOW:

```
- [ ] มี Purpose ID ใน Purpose Registry
- [ ] มี Legal Basis ผูกกับ Purpose (ม.24 หรือ ม.26 ตามหมวดข้อมูล)
- [ ] Controller ของกิจกรรมระบุชัด
- [ ] ถ้าฐาน = consent → consent ยังไม่ถูกถอน และ version ตรง
- [ ] Scope / topic อยู่ใน Allow List ของ Controller
- [ ] ข้อมูลอ่อนไหวผ่านเงื่อนไข ม.26 (ถ้าเกี่ยวข้อง)
- [ ] ผล Permit/Deny บันทึกเป็น metadata (ไม่ log payload)
```

**Fail closed:** ไม่พบ Purpose / Legal Basis / Consent ที่จำเป็น = **DENY**

## Cross-links

- `PDPA Skill.md` — ภาพรวมสิทธิและบทบาท
- `RoPa Skill.md` — บันทึกกิจกรรมต้องระบุฐานกฎหมาย
- `GDPR_eu Skill.md` — Art.6 / Art.9 เทียบ ม.24 / ม.26
- Platform demo: `code/platform/` → Issue/Verify + DPIA Support

## Anti-patterns

- ใส่ “consent” เป็นค่า default ทุก API
- ออก Trust Passport โดยไม่มี Legal Basis ใน registry
- ให้ TII เก็บสำเนาแบบฟอร์มยินยอมเต็มที่มี PII เกินจำเป็น (เก็บหลักฐาน hash/status พอ)
