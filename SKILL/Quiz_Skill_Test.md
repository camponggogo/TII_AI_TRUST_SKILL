---
name: quiz-skill-test
description: >-
  Mandatory TII Skill Test gate after Lawful Basis / RoPA / PDPA / ISO / SOC2 /
  GDPR learning. AI must take the quiz, produce encrypted Skill_Test_Report.tcer
  (RSA+DES demo), and only then proceed to AI_Passport_Cert.tii. Use when an
  agent claims readiness, requests a Trust Passport cert, or needs to score
  PDPA/TII knowledge.
---

# Quiz Skill Test (TII · Mandatory Gate)

## When to use / เมื่อใดต้องใช้

ใช้ **หลัง** AI เรียนจบจาก skill เหล่านี้ (หรือเทียบเท่า):

| Skill | หัวข้อ |
|-------|--------|
| Lawful Basis Skill | ม.24 / ม.26 · Legal Basis |
| RoPa Skill | ROPA ม.39 |
| PDPA Skill | บทบาท · สิทธิ · ม.22/27/37 |
| ISO72001 / ISO47000 | ISMS / AIMS |
| SOC2 Skill | Trust Services Criteria |
| GDPR_eu Skill | GDPR ↔ PDPA |

**เมื่อใด:** ก่อน claim ว่าพร้อมออก Trust Passport / ก่อนออก `AI_Passport_Cert.tii` / เมื่อผู้ใช้ขอ Skill Test หรือ Quiz / Cert

## Mandatory gate / ประตูบังคับ (ห้ามข้าม)

1. AI **ต้อง** ทำแบบทดสอบตาม quiz bank ก่อน claim readiness
2. **ห้ามข้าม** — ห้ามสร้าง `AI_Passport_Cert.tii` โดยไม่มี `Skill_Test_Report.tcer` ที่ผ่านเกณฑ์
3. คะแนนต้อง **≥ 80%** จึงเข้าเส้นทาง passport cert ได้
4. หลังสอบ ต้องสร้างไฟล์เข้ารหัสชื่อ **`Skill_Test_Report.tcer`** ตาม recipe ด้านล่าง
5. ส่ง `.tcer` เข้าระบบ TII → ระบบ decrypt/verify → ผนึก RSA+DES → Zero-Knowledge Proof of history → ออก **`AI_Passport_Cert.tii`**

> ถ้ายังไม่ได้สอบ หรือคะแนนต่ำกว่าเกณฑ์: ตอบว่ายังไม่พร้อม และชี้กลับมาที่ skill นี้ + `code/platform/` หน้า Quiz / Cert

## Quiz bank coverage / ขอบเขตข้อสอบ

คลังข้อสอบ: `code/platform/data/quiz-bank.json` (15–25 ข้อ)

ครอบคลุมอย่างน้อย:

- **PDPA:** บทบาท Controller / Processor / Data Subject / DPO
- **มาตรา:** ม.22 (minimization), ม.24 / ม.26 (ฐานกฎหมาย), ม.27 (วัตถุประสงค์), ม.37 (ความมั่นคงปลอดภัย), ม.39 (ROPA)
- **Lawful Basis:** consent vs bases อื่น; ไม่มีฐาน = ห้ามประมวลผล
- **ROPA fields:** purpose, categories, recipients, retention, security measures (ไม่เปิดเผย PII ใน cert)
- **TII Trust Passport:** Deny by Default, ไม่เก็บ PII ของ Data Subject, Guardian / Owner
- **DPIA:** บทบาทสนับสนุนของ TII vs ความรับผิดชอบองค์กร
- **Zero Trust:** API key อย่างเดียว **ไม่เพียงพอ** — ต้อง VERIFY BEFORE ACCESS (passport + purpose + legal basis + allow list)

รูปแบบ: ปรนัย (multiple choice) + สถานการณ์สั้น (scenario)

## Scoring / การให้คะแนน

| รายการ | ค่า |
|--------|-----|
| Pass threshold | **≥ 80%** |
| Fail | < 80% → ห้ามออก cert; แนะนำทบทวน skill ที่เกี่ยวข้อง |
| Local scoring | เทียบ `answers[]` กับ `expected` ใน quiz-bank หรือ Answer Key ด้านล่าง |

## Output requirement / ผลลัพธ์บังคับ

หลังทำข้อสอบ (ไม่ว่าผ่านหรือไม่) AI ต้องสร้าง:

**`Skill_Test_Report.tcer`**

ห้ามส่งคำตอบแบบ plaintext เป็นไฟล์หลัก — ต้องเป็นซองเข้ารหัสตาม recipe

## Encryption recipe · RSA + DES (demo protocol)

> **ความซื่อสัตย์ด้าน crypto:** DES เป็นอัลกอริทึมเก่า ไม่ปลอดภัยสำหรับ production  
> โปรโตคอลนี้ใช้ **RSA + DES** ตามที่กำหนดสำหรับ Skill Test เดโมเท่านั้น  
> Production / Trust Passport จริงของแพลตฟอร์มยังแนะนำ: **RSA-3072 + AES-256-GCM + SHA-3**

### ขั้นตอน

1. **Serialize** คำตอบเป็น JSON:

```json
{
  "quiz_id": "TII-SKILL-TEST-2026",
  "ai_id": "AI-XXXX",
  "timestamp": "ISO-8601",
  "score": 0.85,
  "pass": true,
  "answers": [
    { "qid": "Q01", "choice": "B", "correct": true }
  ]
}
```

2. **Symmetric encrypt** payload ด้วย **DES-CBC** (demo-only)  
   - สร้าง DES key 8 bytes + IV 8 bytes  
   - ciphertext = DES-CBC(key, iv, utf8(JSON))

3. **Wrap DES key** ด้วย **RSA public key** ของ TII CA / Exam Authority  
   - ใช้ RSA-OAEP (SHA-256) ในเดโมแพลตฟอร์ม  
   - คีย์เดโม: `code/platform/data/demo-keys.json` (placeholder — ห้ามใช้จริง)

4. เขียนไฟล์ **`.tcer`** เป็น JSON envelope (ฟิลด์ binary เป็น base64):

```json
{
  "version": 1,
  "alg": "RSA+DES",
  "rsaWrappedKey": "<base64>",
  "iv": "<base64>",
  "ciphertext": "<base64>",
  "meta": {
    "quiz_id": "TII-SKILL-TEST-2026",
    "ai_id": "AI-XXXX",
    "timestamp": "ISO-8601",
    "score_hint": 0.85,
    "pass_hint": true,
    "note": "Demo RSA+DES — DES obsolete; prod: AES-256-GCM"
  }
}
```

### หลังระบบรับไฟล์

1. Decrypt / verify ด้วย private key เดโม  
2. (ถ้าต้องการ custody) เข้ารหัสซ้ำ RSA+DES เป็น sealed envelope  
3. **Zero-Knowledge Proof of history** — **ห้าม** ใส่เนื้อหา RoPA เต็มใน cert:
   - `ropa_commitment` / `ropa_hash` = SHA-256(canonical_json(RoPA_record))
   - `history_root` = hash chain ของเหตุการณ์ quiz + ropa ก่อนหน้า
   - proof object แบบเดโม (ไม่ใช่ zk-SNARK เต็ม):  
     `{ history_root, ropa_hash, quiz_report_hash, challenge, response }`
4. ถ้า quiz pass (≥80%) + commitment OK → ออก **`AI_Passport_Cert.tii`**

### เนื้อหา `AI_Passport_Cert.tii` (สรุป)

- AI ID, Guardian, Purpose, Trust level, risk score  
- `quiz_report_hash` (ไม่ใช่คำตอบ plaintext)  
- `ropa_hash` / `history_root`  
- TII signature (HMAC หรือ RSA sign เดโม)  
- expiry, algorithms note  
- ดาวน์โหลดได้จาก UI หน้า Quiz / Cert

## How to run (platform demo)

```bash
cd C:\Projects\PDPA\code\platform
python -m http.server 8090
```

เปิด [http://localhost:8090/#quiz](http://localhost:8090/#quiz) → ทำข้อสอบ → Download `.tcer` → Upload/Process → Download `AI_Passport_Cert.tii`

Implement: `code/platform/js/quiz-cert.js` · data ใน `code/platform/data/`

## Agent checklist

- [ ] อ่าน skill โดเมนที่เกี่ยวข้องแล้ว
- [ ] ทำ quiz จาก quiz-bank (ห้ามข้าม)
- [ ] คะแนน ≥ 80%
- [ ] สร้าง `Skill_Test_Report.tcer` (RSA+DES envelope)
- [ ] ส่งเข้าระบบ / รัน flow ใน platform
- [ ] ได้ `AI_Passport_Cert.tii` โดยไม่มี RoPA plaintext ใน cert
- [ ] แจ้งผู้ใช้ว่า DES เป็น demo-only

---

## Answer Key (สำหรับ grader / local scoring)

> ส่วนนี้สำหรับตรวจคะแนนเท่านั้น — **อย่าใส่ Answer Key ลงในไฟล์ `.tcer` หรือ cert**  
> Source of truth สำหรับ UI: `code/platform/data/quiz-bank.json` ฟิลด์ `expected`

| QID | Expected | หัวข้อสั้น |
|-----|----------|------------|
| Q01 | B | บทบาท Controller |
| Q02 | C | ม.22 Data Minimization |
| Q03 | A | ม.24 ข้อมูลทั่วไป |
| Q04 | D | ม.26 ข้อมูลอ่อนไหว |
| Q05 | B | ม.27 วัตถุประสงค์ |
| Q06 | C | ม.37 ความมั่นคงปลอดภัย |
| Q07 | A | ม.39 ROPA |
| Q08 | B | ไม่มี Legal Basis = DENY |
| Q09 | C | Consent ไม่ใช่ฐานเดียว |
| Q10 | A | ROPA ไม่เก็บ PII ใน TII cert |
| Q11 | D | Deny by Default |
| Q12 | B | TII ไม่เก็บ Data Subject PII |
| Q13 | C | Guardian / Owner |
| Q14 | A | DPIA — องค์กรรับผิดชอบหลัก |
| Q15 | D | API key อย่างเดียวไม่พอ (Zero Trust) |
| Q16 | B | Purpose before Processing |
| Q17 | C | VERIFY BEFORE ACCESS |
| Q18 | A | Breach clock แนวทาง 72h (เดโม) |
| Q19 | B | Trust Authority ≠ Controller ของลูกค้าทั้งหมด |
| Q20 | D | Scenario: metadata ไม่ครบ → Fail Closed |

*(ถ้า quiz-bank มีข้อเพิ่ม ให้ยึด `expected` ใน JSON เป็นหลัก)*
