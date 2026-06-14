# QA Learning Notes — OrderFlow Admin OS

> **โน้ตเรียนรู้ QA/UAT สำหรับ Ray**
> ภาษาหลัก: ภาษาไทย | English: เฉพาะคำศัพท์เทคนิคและการฝึกสัมภาษณ์
> อัปเดตล่าสุด: 2026-06-14

---

## จุดประสงค์ของโน้ตชุดนี้

โน้ตชุดนี้สร้างขึ้นเพื่อ:

- **เรียนรู้ QA/UAT concepts** ด้วยตัวเอง ในภาษาที่อ่านเข้าใจได้ง่าย
- **เชื่อมประสบการณ์ Operations** ของ Ray กับงาน QA/UAT/BA อย่างซื่อสัตย์
- **ใช้ OrderFlow เป็นตัวอย่างจริง** แทนที่จะเรียนแบบนามธรรม
- **เตรียมตอบสัมภาษณ์** ด้วยภาษาอังกฤษที่เหมาะสมกับระดับ junior transition

> **หมายเหตุสำคัญ:** โน้ตชุดนี้เป็น learning evidence และ portfolio ส่วนตัว
> ไม่ใช่การอ้างว่า Ray เป็น QA professional ในระดับ production จริง

---

## วิธีใช้โน้ตชุดนี้

ทำตามขั้นตอนนี้สำหรับแต่ละหัวข้อ:

```
1. เรียน concept        → อ่านหัวข้อ "ความหมายแบบง่าย" ก่อน
2. จำสั้น ๆ            → อ่าน "จำสั้น ๆ" เพื่อให้ติดในหัว
3. ดูตัวอย่าง           → อ่านตัวอย่างจาก OrderFlow
4. ทำความเข้าใจ QA      → อ่าน "มุมมอง QA/UAT"
5. ฝึกสัมภาษณ์          → ฝึกพูดคำตอบภาษาอังกฤษออกเสียง
6. ตรวจตัวเอง           → ทำ Ray Review Checklist ทุกครั้ง
```

---

## โฟลเดอร์นี้เชื่อมกับ QA/UAT Capstone ยังไง?

```
docs/
├── qa-capstone/          ← หลักฐาน QA/UAT portfolio (formal evidence pack)
│   ├── README.md
│   └── 01_sdlc_mapping.md
│
└── qa-learning-notes/    ← โน้ตเรียนรู้ (learning notes ภาษาไทย)
    ├── README.md         ← ไฟล์นี้
    ├── 01_sdlc.md
    ├── 02_waterfall_agile_scrum.md
    ├── 03_stlc.md
    └── 04_test_pyramid.md
```

- **`qa-capstone/`** = เอกสาร formal สำหรับ portfolio และ interview evidence
- **`qa-learning-notes/`** = โน้ตส่วนตัวสำหรับเรียนรู้และทำความเข้าใจ concept ก่อน

---

## รายชื่อไฟล์ในโน้ตชุดนี้

| ไฟล์ | หัวข้อ | สถานะ |
|---|---|---|
| `README.md` | คู่มือใช้งานโน้ตชุดนี้ | ✅ เสร็จแล้ว |
| `01_sdlc.md` | SDLC — วงจรการพัฒนาระบบ | ✅ เสร็จแล้ว |
| `02_waterfall_agile_scrum.md` | Waterfall, Agile, Scrum | ✅ เสร็จแล้ว |
| `03_stlc.md` | STLC — วงจรการทดสอบระบบ | ✅ เสร็จแล้ว |
| `04_test_pyramid.md` | Test Pyramid — ระดับของการทดสอบ | ✅ เสร็จแล้ว |
| `05_test_cases.md` | การเขียน Test Case | 🔲 วางแผนไว้ |
| `06_bug_report.md` | การเขียน Bug Report / Defect Report | 🔲 วางแผนไว้ |
| `07_uat.md` | UAT — User Acceptance Testing | 🔲 วางแผนไว้ |
| `08_interview_prep.md` | รวมคำถามและคำตอบสัมภาษณ์ | 🔲 วางแผนไว้ |

---

## ประสบการณ์ของ Ray ที่เชื่อมกับ QA/UAT

| ประสบการณ์ที่มีจริง | เทียบกับงาน QA/UAT |
|---|---|
| ตรวจสอบกระบวนการชำระเงินว่าถูกต้องไหม | Functional Test Execution |
| หาจุดที่ขั้นตอนหายไปหรือทำผิดลำดับ | Defect Detection & Reporting |
| ตรวจว่าพนักงานทำตาม SOP ครบถ้วนไหม | UAT Script Execution |
| เขียน SOP และคู่มือสำหรับทีมใหม่ | Test Case & Acceptance Criteria Writing |
| Sign-off งานในฐานะ Supervisor | Test Sign-off & QA Approval |
| Escalate เคส risk พร้อมหลักฐาน | Bug Report with Evidence |

---

## Ray Review Checklist (สำหรับทุกไฟล์ในโฟลเดอร์นี้)

ก่อน commit หรือหลังอ่านแต่ละไฟล์ ให้ตรวจสอบ:

- [ ] เรย์อธิบายหัวข้อนี้ด้วยภาษาตัวเองได้ โดยไม่ต้องเปิดดู
- [ ] เรย์ยกตัวอย่างจาก OrderFlow ได้อย่างน้อย 1 ตัวอย่าง
- [ ] เรย์เข้าใจว่าหัวข้อนี้เกี่ยวกับงาน QA/UAT ยังไง
- [ ] เรย์ตอบคำถามสัมภาษณ์พื้นฐานเกี่ยวกับหัวข้อนี้ได้
- [ ] เนื้อหาไม่ overclaim ประสบการณ์ production จริง

---

*โน้ตชุดนี้เป็นส่วนหนึ่งของ QA/UAT learning capstone ของ Ray สำหรับ portfolio และการเตรียมตัวสมัครงาน QA/UAT/BA*
