---
name: pdpa-skill
description: >-
  Thailand Personal Data Protection Act (PDPA) overview for agents: roles,
  data subject rights, breach duties, minimization, Privacy by Design, and TII
  positioning as Trust Authority. Use for PDPA reviews, demo copy, or compliance
  design in the PDPA/TII project.
---

# PDPA Skill (พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล · ประเทศไทย)

## When to use

- อธิบาย / ออกแบบตาม **PDPA ไทย** ในโปรเจกต์ TII
- แยกบทบาท Controller / Processor / Data Subject
- ตรวจสิทธิเจ้าของข้อมูล, การแจ้งเหตุละเมิด, Data Minimization, Privacy by Design
- เขียนข้อความเดโม/พิทช์ให้ถูกสถานะกฎหมายของ TII

## บทบาทหลัก (ภาษาธรรมดา)

| บทบาท | ความหมายสั้น |
|-------|----------------|
| **เจ้าของข้อมูล (Data Subject)** | บุคคลที่ข้อมูลระบุตัวได้ |
| **ผู้ควบคุมข้อมูล (Controller)** | ผู้กำหนดวัตถุประสงค์และวิธีการประมวลผล |
| **ผู้ประมวลผลข้อมูล (Processor)** | ประมวลผลตามคำสั่งของผู้ควบคุม |
| **DPO** | เจ้าหน้าที่คุ้มครองข้อมูล (เมื่อเข้าเกณฑ์ ม.41–42) |

### สถานะ TII (สำคัญ)

- TII = **Trust Authority / Trust Service Provider**
- **ไม่ใช่** Data Controller ของข้อมูลลูกค้าทั้งหมดของทุกองค์กร
- วิเคราะห์รายกิจกรรม: TII อาจเป็น Controller เฉพาะบัญชี/Credential/telemetry ของบริการตนเอง และเป็น Processor เมื่อบังคับนโยบายตามลูกค้า

## หลักออกแบบที่ต้องยึด

1. **Purpose before Processing** — มีวัตถุประสงค์ + ฐานกฎหมายก่อนเปิดใช้
2. **Data Minimization (ม.22)** — เก็บเท่าที่จำเป็น
3. **Privacy by Design / by Default** — ค่าเริ่มต้นปลอดภัย; การแชร์/ฝึก AI/marketing ปิดถ้าไม่จำเป็น
4. **Deny by Default** ใน Gateway เมื่อ metadata ไม่ครบ
5. **Evidence by Design** — หลักฐานการตัดสินใจโดยไม่ทำให้ audit log เป็นคลัง PII

## สิทธิเจ้าของข้อมูล (ม.30–36 โดยย่อ)

เข้าถึง · แก้ไข · ลบ · จำกัด · คัดค้าน · ถอนความยินยอม · (และสิทธิอื่นตามที่กฎหมายกำหนด)

**นาฬิกาปฏิบัติ:** เป้าหมายปฏิบัติงานที่พบบ่อยในเดโม TII — ตอบ DSR ประมาณ **30 วัน** (ตรวจ SLA จริงขององค์กรเสมอ)

## หน้าที่ผู้ควบคุมที่เกี่ยวเนื่อง (สรุป)

- **ม.37** — มาตรการความมั่นคงปลอดภัย, ลบเมื่อหมดความจำเป็น, แจ้งเหตุละเมิด ฯลฯ
- **ม.39** — ROPA
- **ม.23** — แจ้งรายละเอียดแก่เจ้าของข้อมูลเมื่อเก็บข้อมูล
- **ม.27** — ไม่ใช้/เปิดเผยนอกวัตถุประสงค์โดยไม่มีฐานรองรับ
- **ม.28–29** — การส่ง/โอนไปต่างประเทศ (เมื่อเกี่ยวข้อง)

## การละเมิดข้อมูล (Breach)

อ้างอิงแนวทาง **ประกาศหลักเกณฑ์การแจ้งเหตุละเมิดข้อมูลส่วนบุคคล พ.ศ. 2565**

- นาฬิกาที่สื่อในเดโม TII: **72 ชั่วโมง** แจ้งต่อ สคส. (PDPC) เมื่อเข้าเกณฑ์
- เก็บหลักฐาน incident แบบ chain-of-custody — **หลีกเลี่ยงการคัดลอกข้อมูลรั่วเต็มชุดเข้า TII**

 paired with: **ประกาศมาตรการความมั่นคงปลอดภัยของข้อมูลส่วนบุคคล พ.ศ. 2565**

## TII 5 Roles (ย่อ)

1. ยืนยันตัวตนและอำนาจจัดการ AI  
2. Purpose & Authorization Gateway (Privacy Gate)  
3. สนับสนุน PDPA / DPIA  
4. Third-Party & AI Trust Management  
5. Accountability & Audit Evidence  

รายละเอียด: `docs/TII_5_Roles_PDPA_Design.md`

## สิ่งที่ TII เก็บ / ไม่เก็บ

| เก็บได้ | ไม่เก็บ |
|---------|---------|
| Allow/Deny, revoked credentials | ชื่อ/เลขบัตร/ชีวภาพของ Data Subject |
| Trust / risk metadata | Prompt หรือ payload เต็ม |
| Public keys / fingerprints | เอกสารยืนยันตัวตนเกินจำเป็นหลังตรวจ |

## Crypto messaging (เดโม)

แนะนำ: **RSA-3072 / ECC + AES-256-GCM + SHA-3**  
ไม่แนะนำ: **RSA-1024 / DES**

## Agent checklist

```
- [ ] ระบุ Controller ของกิจกรรมชัด (ไม่โยนให้ TII ทั้งระบบ)
- [ ] มี Purpose + Legal Basis ก่อน ALLOW
- [ ] Minimization และ retention มีเหตุผล
- [ ] สิทธิ DSR / breach clock มีเจ้าของงาน
- [ ] Audit เก็บ metadata ไม่เก็บ PII เกินจำเป็น
- [ ] อ้างประกาศ 2565 เมื่อพูดเรื่อง security / breach
```

## Cross-links

- `Lawful Basis Skill.md` · `RoPa Skill.md`
- `GDPR_eu Skill.md` · `SOC2 Skill.md`
- `ISO72001 Skill.md` (ISMS) · `ISO47000 Skill.md` (AIMS / 42001)
- Demo: `code/platform/`
