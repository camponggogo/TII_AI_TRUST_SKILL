---
name: ropa-skill
description: >-
  Records of Processing Activities (ROPA) under Thailand PDPA ม.39 — required
  fields, retention, and how TII links ROPA/Processing Activity IDs to Passport,
  Purpose, and audit evidence. Use when building ROPA, accountability docs, or
  DPIA/Passport bindings.
---

# RoPA Skill (บันทึกรายการกิจกรรมการประมวลผล · ม.39)

## When to use

- จัดทำ / ทบทวน **ROPA (Records of Processing Activities)** ตาม **ม.39**
- เชื่อม ROPA กับ TII: Purpose ID, Passport Scope, DPIA, Allow List
- ตรวจว่ากิจกรรมมีฐานกฎหมาย ระยะเวลาเก็บ และผู้รับข้อมูลครบก่อน go-live

## Core idea

ROPA คือ **บัญชีกิจกรรม** ที่ผู้ควบคุมข้อมูล (และในหลายกรณีผู้ประมวลผลตามหน้าที่) ต้องจัดทำเพื่อ **accountability** — ไม่ใช่แค่สไลด์ compliance

ใน TII: ROPA ไม่ได้ถูกแทนที่ด้วย Passport แต่ **Passport / Gate บังคับใช้สิ่งที่ ROPA ประกาศ** (Purpose, Legal Basis, Scope)

## ฟิลด์ที่ควรมีใน ROPA (ภาษาธรรมดา)

ไม่ใช่แบบฟอร์มทางการของ สคส. ทุกช่อง — เป็น checklist ปฏิบัติ:

| ฟิลด์ | รายละเอียดสั้น |
|-------|----------------|
| Processing Activity ID | รหัสกิจกรรม (ใช้ผูก TII) |
| ชื่อกิจกรรม / คำอธิบาย | ทำอะไรกับข้อมูล |
| วัตถุประสงค์ (Purpose) | ทำไมต้องประมวลผล |
| ฐานกฎหมาย | ม.24 / ม.26 / consent ฯลฯ |
| หมวดข้อมูล | ทั่วไป / อ่อนไหว / ประเภทข้อมูล |
| เจ้าของข้อมูล (หมวด) | ลูกค้า พนักงาน คู่ค้า ฯลฯ — ไม่ต้องใส่รายชื่อคนใน ROPA |
| ผู้ควบคุม / ผู้ประมวลผล | บทบาทและผู้เกี่ยวข้อง |
| ผู้รับ / การเปิดเผย | ใครได้รับ รวมโอนต่างประเทศถ้ามี |
| ระยะเวลาเก็บรักษา | ตามวัตถุประสงค์ + กฎหมายเฉพาะ |
| มาตรการความมั่นคงปลอดภัย | อ้างนโยบาย / ประกาศมาตรการฯ 2565 |
| DPIA | จำเป็นหรือไม่ · ลิงก์เอกสาร |
| DPO / เจ้าของกิจกรรม | ผู้รับผิดชอบ |

## ลิงก์กับ TII

```
ROPA Activity ID
  → Purpose Registry (Purpose ID + Legal Basis)
  → DPIA (ถ้าความเสี่ยงสูง)
  → Trust Passport (scope / expiry / guardian)
  → Privacy Gate (VERIFY BEFORE ACCESS)
  → Allow/Deny + Audit metadata
```

**TII เก็บ:** รหัสกิจกรรม, Purpose, Legal Basis code, decision metadata  
**TII ไม่เก็บ:** เนื้อหาข้อมูลส่วนบุคคลในกิจกรรมนั้น

## Checklist ก่อนออก Passport / เปิด API

```
- [ ] มี Processing Activity ID ใน ROPA
- [ ] Purpose และ Legal Basis ตรงกันทั้ง ROPA และ TII Registry
- [ ] หมวดข้อมูลอ่อนไหวแยกและมีฐาน ม.26
- [ ] Retention มีเหตุผล — ไม่ใส่ “5 ปี” แบบเหมารวมโดยไม่มีที่มา
- [ ] ผู้ประมวลผล / vendor มี DPA และ Trust status
- [ ] High-risk → DPIA อนุมัติก่อน go-live
- [ ] Notice / สิทธิเจ้าของข้อมูล สอดคล้องกับกิจกรรมจริง
```

## ประกาศที่เกี่ยวข้อง

- **ประกาศมาตรการความมั่นคงปลอดภัยของข้อมูลส่วนบุคคล พ.ศ. 2565** — อ้างในช่องมาตรการของ ROPA
- **ประกาศหลักเกณฑ์การแจ้งเหตุละเมิดข้อมูลส่วนบุคคล พ.ศ. 2565** — เชื่อมแผน incident กับกิจกรรมที่มีความเสี่ยง

## Cross-links

- `Lawful Basis Skill.md` — ม.24 / ม.26
- `PDPA Skill.md` — ม.37 หน้าที่ผู้ควบคุม · ม.39–40
- `ISO72001 Skill.md` — ISMS controls รองรับบันทึกและหลักฐาน
- Platform: `code/platform/` → DPIA Support

## Anti-patterns

- ROPA เป็นไฟล์ Excel ค้างปี โดยไม่เชื่อม Gate
- Passport มี Purpose ที่ไม่มีใน ROPA
- ใส่ PII จริง (ชื่อลูกค้า) ลงใน ROPA แทนหมวดเจ้าของข้อมูล
