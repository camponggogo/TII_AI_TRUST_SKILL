---
name: soc2-skill
description: >-
  SOC 2 Trust Services Criteria overview and mapping hints to TII controls
  (Security, Availability, Confidentiality, Processing Integrity, Privacy). Use
  when aligning Trust Passport / Gate / Audit demos to SOC 2 language.
---

# SOC 2 Skill (Trust Services Criteria · TII)

## When to use

- พูดภาษา **SOC 2** กับลูกค้า/auditor โดยโยงไปยังความสามารถ TII
- แมป Security / Privacy criteria กับ Passport, Gate, Allow List, Audit
- แยก “ช่วยเก็บหลักฐานควบคุม” กับ “ได้ SOC 2 report แล้ว”

## Core idea

SOC 2 เป็นรายงานของ **CPA** ตาม **Trust Services Criteria (TSC)** ของ AICPA — องค์กรแสดงว่า control ด้านบริการมีออกแบบและ (ใน Type II) ทำงานในช่วงเวลา

TII เป็น **Trust Authority platform** — สนับสนุน control และหลักฐาน แต่ **ไม่ใช่ใบ SOC 2**

## Trust Services Criteria (สรุป)

| Criterion | ความหมายสั้น | Hint → TII |
|-----------|--------------|------------|
| **Security** (จำเป็นเสมอ) | ป้องกันการเข้าถึงโดยไม่ได้รับอนุญาต | VERIFY BEFORE ACCESS, Deny by Default, revocation, crypto |
| **Availability** | ระบบใช้ได้ตามข้อตกลง | (องค์กรกำหนด SLA) — TII continuous verify / fail closed |
| **Processing Integrity** | ประมวลผลครบ ถูกต้อง ทันเวลา ตามที่ตกลง | Purpose/scope binding; decision reason codes |
| **Confidentiality** | ข้อมูลลับที่ตกลงไว้ได้รับการคุ้มครอง | Least privilege, field-level deny, no payload logging |
| **Privacy** | ข้อมูลส่วนบุคคลตาม notice/choices ของเอนทิตี | Legal Basis check, consent status, minimization — **คู่กับ PDPA** |

## Mapping hints (ไม่ใช่ control list ทางการ)

```
Security
  - Passport + Cert + proof-of-possession
  - Allow/Deny lists, Zero Trust (API key alone ≠ enough)
  - RSA-3072/ECC · AES-256-GCM · SHA-3

Privacy
  - Purpose + Legal Basis registry
  - Consent validity checks
  - TII stores no Data Subject PII

Confidentiality
  - Scope-bound access
  - Selective disclosure of claims

Processing Integrity
  - Policy version on each decision
  - Tamper-evident audit metadata

Availability
  - Real-time revocation / status checks
  - Fail closed เมื่อ trust metadata ไม่พร้อม
```

## Agent checklist

```
- [ ] ระบุว่า SOC 2 ขอบเขตเป็นขององค์กรลูกค้า/ผู้ให้บริการ — ไม่ใช่ “TII แทน SOC 2”
- [ ] ใช้ภาษา TSC ให้ตรง criterion จริง
- [ ] หลักฐานที่เสนอเป็น metadata/decision logs ที่ลด PII
- [ ] Privacy criterion ต้องสอดคล้อง PDPA (ไทย) ไม่คัดลอก GDPR มาตรามาใส่โดยไม่ตรวจ
- [ ] Crypto messaging ทันสมัย (ไม่แนะนำ RSA-1024/DES)
```

## Cross-links

- `ISO72001 Skill.md` (27001) — มักใช้คู่กันในโปรแกรม security
- `PDPA Skill.md` · `GDPR_eu Skill.md`
- Platform: Dashboard stores yes/no · Verify · Trust
