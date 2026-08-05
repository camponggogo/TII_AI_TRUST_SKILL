# TII AI Trust Skill

ชุด Skill สำหรับ AI agent ที่ทำงานด้านความน่าเชื่อถือ (Trust) และการคุ้มครองข้อมูลส่วนบุคคล — โฟกัสเฉพาะไฟล์ใน `SKILL/` เท่านั้น

โครงสร้าง:

```
TII_AI_TRUST_SKILL/
  README.md
  SKILL/
    Lawful Basis Skill.md
    RoPa Skill.md
    PDPA Skill.md
    ISO72001 Skill.md
    ISO47000 Skill.md
    SOC2 Skill.md
    GDPR_eu Skill.md
    Quiz_Skill_Test.md
```

---

## Lawful Basis Skill.md

**ครอบคลุม / What it covers**  
ฐานกฎหมายตาม พ.ร.บ.คุ้มครองข้อมูลส่วนบุคคล (PDPA) มาตรา 24 และ 26, ความต่างระหว่าง consent (ม.19) กับฐานอื่น และการตรวจ Legal Basis ก่อนอนุญาตเข้าถึง (VERIFY BEFORE ACCESS / Deny-by-Default)

**เมื่อไหร่ที่ agent ควรใช้ / When to use**  
เมื่อทำงานเรื่อง Legal Basis, consent, Privacy Gate, Purpose Registry หรือการตรวจสอบก่อนเข้าถึงข้อมูล

**ผลลัพธ์ / เกตสำคัญ / Key outputs & gates**  
Checklist สำหรับ ALLOW (Purpose ID, Legal Basis, Controller, consent version, scope/allow list) — ถ้า metadata ไม่ครบ = **DENY**

---

## RoPa Skill.md

**ครอบคลุม / What it covers**  
Records of Processing Activities (ROPA) ตาม PDPA มาตรา 39 — ฟิลด์บังคับ, retention, และการผูก ROPA / Processing Activity ID กับ Purpose, Passport และหลักฐาน audit

**เมื่อไหร่ที่ agent ควรใช้ / When to use**  
เมื่อสร้างหรือตรวจ ROPA, เอกสาร accountability หรือการผูก DPIA / Passport กับกิจกรรมการประมวลผล

**ผลลัพธ์ / เกตสำคัญ / Key outputs & gates**  
Checklist ก่อนออก Passport / เปิด API: มี Processing Activity ID, Purpose+Legal Basis สอดคล้อง registry, retention ชัด, high-risk ต้องมี DPIA ก่อน go-live

---

## PDPA Skill.md

**ครอบคลุม / What it covers**  
ภาพรวม PDPA สำหรับ agent: บทบาท (Data Subject / Controller / Processor / DPO), สิทธิเจ้าของข้อมูล, หน้าที่เมื่อเกิดเหตุละเมิด, Data Minimization, Privacy by Design และการวางตำแหน่ง TII เป็น Trust Authority

**เมื่อไหร่ที่ agent ควรใช้ / When to use**  
เมื่อทบทวน PDPA, เขียนข้อความ demo/compliance หรือออกแบบการควบคุมตาม PDPA ในบริบท TII

**ผลลัพธ์ / เกตสำคัญ / Key outputs & gates**  
หลักการ Purpose before Processing, Deny by Default, Evidence by Design; อ้างอิง ม.22/23/27/28-29/37/39 และ timeline การแจ้งเหตุ (เช่นกรอบ ~72 ชม. ตามแนวทางที่เกี่ยวข้อง)

---

## ISO72001 Skill.md

**ครอบคลุม / What it covers**  
Skill ที่ชื่อไฟล์ `ISO72001` แต่เนื้อหาแมปไปยัง **ISO/IEC 27001** (Information Security Management System / ISMS) — Annex A, SOA, การจัดการความเสี่ยง และการแมป trust controls ของ TII กับ 27001

**หมายเหตุการตั้งชื่อ / Naming note**  
`ISO72001 Skill.md` → **ISO/IEC 27001** (ISMS) ตามที่ระบุในเอกสาร skill

**เมื่อไหร่ที่ agent ควรใช้ / When to use**  
เมื่อพูดถึง ISMS, Annex A, Statement of Applicability, risk treatment หรือแมปควบคุมความปลอดภัยของ TII กับ 27001

**ผลลัพธ์ / เกตสำคัญ / Key outputs & gates**  
แยก ISMS (27001) จาก AIMS (42001) ให้ชัด; ใช้ checklist ด้าน security/trust ที่ผูกกับ Passport / Gate / audit โดยไม่เก็บ PII ของ Data Subject ในชั้น trust

---

## ISO47000 Skill.md

**ครอบคลุม / What it covers**  
Skill ที่ชื่อไฟล์ `ISO47000` แต่เนื้อหาแมปไปยัง **ISO/IEC 42001** (AI Management System / AIMS) — ความเสี่ยง AI, oversight, transparency และ supplier/third-party AI

**หมายเหตุการตั้งชื่อ / Naming note**  
`ISO47000 Skill.md` → **ISO/IEC 42001** (AIMS) ตามที่ระบุในเอกสาร skill

**เมื่อไหร่ที่ agent ควรใช้ / When to use**  
เมื่อออกแบบหรือตรวจระบบจัดการ AI, Guardian/Passport สำหรับ AI production, high-risk AI หรือความสัมพันธ์กับผู้ให้บริการ AI ภายนอก

**ผลลัพธ์ / เกตสำคัญ / Key outputs & gates**  
Checklist: แยก 27001 vs 42001; AI production มี Guardian/Passport และ revoke ได้; high-risk ต้องมี oversight; ไม่เคลมว่า “ใช้ TII = certified 42001”

---

## SOC2 Skill.md

**ครอบคลุม / What it covers**  
ภาพรวม SOC 2 Trust Services Criteria (Security, Availability, Confidentiality, Processing Integrity, Privacy) และแนวทางแมปกับ Passport / Gate / Allow List / Audit ของ TII

**เมื่อไหร่ที่ agent ควรใช้ / When to use**  
เมื่อคุยกับผู้สอบทาน/auditor ด้วยภาษา SOC 2 หรือจัดภาษาควบคุม trust ให้สอดคล้อง TSC

**ผลลัพธ์ / เกตสำคัญ / Key outputs & gates**  
แมป hint ตามแต่ละ criterion; ห้ามเคลม “TII คือ SOC 2”; Privacy criterion ควรอ้างอิง PDPA (และ GDPR เมื่อเกี่ยวข้อง)

---

## GDPR_eu Skill.md

**ครอบคลุม / What it covers**  
บทความหลักของ GDPR (EU) เทียบเคียงกับ PDPA ไทย และความเกี่ยวข้องกับ TII — Legal Basis, สิทธิ, ROPA, DPIA, breach clock, DPO, การโอนข้อมูล

**เมื่อไหร่ที่ agent ควรใช้ / When to use**  
เมื่อเปรียบเทียบ GDPR กับ PDPA, ร่างโน้ต bilingual หรือแมป Legal Basis / DPIA / ระยะเวลาแจ้งเหตุข้ามระบอบกฎหมาย

**ผลลัพธ์ / เกตสำคัญ / Key outputs & gates**  
ตารางเทียบ Art.6/9/7/30/33/35 ฯลฯ กับ ม.24/26/19/39 และแนวทางไทย; checklist ให้ระบุระบอบกฎหมายที่ใช้อยู่และไม่ copy-paste ข้ามเขตอำนาจโดยไม่ปรับ

---

## Quiz_Skill_Test.md

**ครอบคลุม / What it covers**  
เกตบังคับหลังเรียนรู้ skill อื่น — AI ต้องทำแบบทดสอบความรู้ PDPA/TII, สร้างรายงานเข้ารหัส `Skill_Test_Report.tcer` (โปรโตคอล demo RSA+DES) แล้วจึงไปต่อที่ `AI_Passport_Cert.tii`

**เมื่อไหร่ที่ agent ควรใช้ / When to use**  
เมื่อ agent อ้างว่าพร้อม, ขอ Trust Passport cert หรือต้องวัดคะแนนความรู้หลังอ่าน skill ชุดนี้

**ผลลัพธ์ / เกตสำคัญ / Key outputs & gates**  
- ต้องทำ quiz **ก่อน** claim readiness / ออก cert  
- ผ่านที่ **≥ 80%** — ต่ำกว่านั้นห้ามออก passport cert  
- ต้องมี `Skill_Test_Report.tcer` ที่ verify ได้ก่อนออก `AI_Passport_Cert.tii`  
- ครอบคลุม PDPA, Lawful Basis, ROPA, ISO (ISMS/AIMS), SOC 2, GDPR↔PDPA, Zero Trust / VERIFY BEFORE ACCESS

---

## ลำดับการใช้งานที่แนะนำ (สำหรับ agent)

1. อ่าน `PDPA Skill.md` → `Lawful Basis Skill.md` → `RoPa Skill.md`  
2. เติมมาตรฐาน: `ISO72001 Skill.md` (27001), `ISO47000 Skill.md` (42001), `SOC2 Skill.md`, `GDPR_eu Skill.md` ตามงาน  
3. จบด้วย `Quiz_Skill_Test.md` เป็นเกตก่อนอ้างความพร้อมหรือขอ cert