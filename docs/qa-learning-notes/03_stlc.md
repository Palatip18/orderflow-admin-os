# 03 — STLC (Software Testing Life Cycle)

> **QA Learning Notes — OrderFlow Admin OS**
> ภาษาหลัก: ภาษาไทย | English: เฉพาะคำศัพท์และการฝึกสัมภาษณ์

---

## 1. ความหมายแบบง่าย

**STLC** ย่อมาจาก **Software Testing Life Cycle**
แปลตรง ๆ คือ **"วงจรชีวิตของการทดสอบซอฟต์แวร์"**

ถ้า SDLC คือ "แผนที่ทั้งหมดของการพัฒนาระบบ"
STLC ก็คือ **ส่วนย่อยที่เน้นเฉพาะขั้นตอนการทดสอบ**

STLC บอกว่า:
- ก่อนเทส ต้องทำอะไรบ้าง?
- ระหว่างเทส ทำยังไง?
- หลังเทส เสร็จ ทำอะไรต่อ?

> เปรียบได้กับ "ขั้นตอนก่อนส่งพัสดุ" — ต้องเช็คของก่อน → หาวิธีส่ง → แพ็คของ → ส่ง → เช็ค tracking → ปิดเคส
> ไม่ใช่แค่ "ส่งของ" อย่างเดียว แต่ต้องมีขั้นตอนรอบด้าน

---

## 2. จำสั้น ๆ

> **STLC = ขั้นตอนการทดสอบตั้งแต่ต้นจนจบ ไม่ใช่แค่ "รันเทส"**
> **SDLC ⊃ STLC** — STLC เป็นส่วนหนึ่งของ SDLC
> **ทุก phase ใน STLC มี Entry Criteria และ Exit Criteria**

---

## 3. SDLC กับ STLC ต่างกันยังไง?

| ประเด็น | SDLC | STLC |
|---|---|---|
| ย่อมาจาก | Software Development Life Cycle | Software Testing Life Cycle |
| ครอบคลุมอะไร | ทั้ง project ตั้งแต่ planning ถึง maintenance | เฉพาะส่วน testing |
| ใครทำ | ทีมพัฒนาทั้งหมด | QA team เป็นหลัก |
| สัมพันธ์กันยังไง | STLC เป็น subset ของ SDLC | STLC อยู่ใน Testing phase ของ SDLC |

---

## 4. คำศัพท์สำคัญ

| คำศัพท์ (English) | ความหมายภาษาไทย |
|---|---|
| STLC | วงจรการทดสอบซอฟต์แวร์ |
| Entry Criteria | เงื่อนไขที่ต้องครบก่อนจะเริ่ม phase นั้นได้ |
| Exit Criteria | เงื่อนไขที่ต้องครบก่อนจะออกจาก phase นั้น |
| Test Plan | เอกสารวางแผนการทดสอบ — ทดสอบอะไร, ยังไง, ใคร, เมื่อไหร่ |
| Test Case | ชุดขั้นตอนทดสอบ — input, action, expected result |
| Test Environment | ระบบที่ใช้ทดสอบ เช่น staging server, test device |
| Test Execution | การรัน test case จริง และบันทึกผล |
| Defect / Bug | ข้อผิดพลาดที่พบระหว่างทดสอบ |
| Test Closure | สรุปผลการทดสอบ เอกสารสิ้นสุด QA cycle |
| Regression Test | ทดสอบซ้ำว่าการแก้ bug ไม่พัง feature อื่น |
| UAT | User Acceptance Testing — การทดสอบโดย user จริงก่อน go-live |
| Sign-off | การยืนยันอย่างเป็นทางการว่าผ่าน QA แล้ว |

---

## 5. STLC Phases (ขั้นตอนการทดสอบ)

### Phase 1 — Requirement Analysis

**ทำอะไร:** QA อ่านและวิเคราะห์ requirement ก่อนที่ใครจะเขียนโค้ด
- เข้าใจว่าระบบต้องทำอะไร
- ระบุว่า requirement ไหนเทสได้, ไหนยังคลุมเครือ
- ถาม "แล้วถ้า...ล่ะ?" — edge cases, negative cases

**Entry Criteria:** มี requirement document หรือ user story
**Exit Criteria:** QA เข้าใจ requirement ครบ และมี list of testable requirements

**OrderFlow ตัวอย่าง:**
> Requirement: "เมื่อลูกค้าถามเลขบัญชีธนาคารซ้ำ ระบบต้องตอบเลขบัญชีอีกครั้ง"
> QA ถาม: "ถ้าถามก่อนมี order ล่ะ? ถ้าถาม 10 ครั้งติดกันล่ะ? ถ้าถามด้วยภาษาอังกฤษล่ะ?"

---

### Phase 2 — Test Planning

**ทำอะไร:** วางแผนการทดสอบทั้งหมด
- กำหนดว่าจะทดสอบอะไรบ้าง (scope)
- กำหนดว่าจะใช้ test type อะไร (functional, regression, UAT)
- กำหนด resources — ใครเทส, ใช้อุปกรณ์อะไร, ใช้เวลากี่วัน
- เขียน Test Plan document

**Entry Criteria:** Requirement Analysis เสร็จสมบูรณ์
**Exit Criteria:** Test Plan ได้รับการ approve จาก stakeholder

**OrderFlow ตัวอย่าง:**
> Test Plan: "ทดสอบ LINE webhook flow ทั้งหมด ได้แก่: order inquiry, variant follow-up, payment instruction, address collection, ready_to_ship — ใช้ real LINE test OA, ทดสอบบน local server ที่ expose ด้วย ngrok"

---

### Phase 3 — Test Case Development

**ทำอะไร:** เขียน test case รายละเอียด
- กำหนด input, action, expected result สำหรับแต่ละ scenario
- รวม positive cases, negative cases, edge cases
- เตรียม test data

**Entry Criteria:** Test Plan เสร็จสมบูรณ์
**Exit Criteria:** Test cases เขียนครบ และได้รับ review

**รูปแบบ Test Case พื้นฐาน:**

| ส่วน | คำอธิบาย | ตัวอย่าง |
|---|---|---|
| Test Case ID | รหัสอ้างอิง | TC-LINE-001 |
| Title | สิ่งที่ทดสอบ | ลูกค้าถามเลขบัญชีซ้ำหลังสร้าง order |
| Precondition | เงื่อนไขก่อนเทส | ลูกค้ามี order ที่ status = reserved_waiting_payment |
| Steps | ขั้นตอน | 1. ส่ง "ขอเลขบัญชี" ใน LINE 2. รอ reply |
| Expected Result | ผลที่ต้องการ | Bot ตอบด้วยเลขบัญชี ธนาคาร และยอดชำระ |
| Actual Result | ผลจริง (กรอกตอนรัน) | — |
| Status | Pass / Fail / Blocked | — |

**OrderFlow ตัวอย่าง:**
> TC-LINE-002: ลูกค้าส่ง "ขาว S" หลังจากถามสินค้า A001
> Expected: Bot เข้าใจว่าเป็น variant follow-up และสร้าง order ได้ ไม่ขึ้น "ไม่เข้าใจข้อความ"

---

### Phase 4 — Test Environment Setup

**ทำอะไร:** เตรียมสภาพแวดล้อมสำหรับการทดสอบ
- ติดตั้งระบบที่จะทดสอบ
- เตรียม test account, test data, test device
- ตรวจว่า environment พร้อมก่อนรัน test

**Entry Criteria:** Test Case Development เสร็จ
**Exit Criteria:** Environment พร้อม, smoke test ผ่าน (ทดสอบเบื้องต้นว่าระบบขึ้นได้)

**OrderFlow ตัวอย่าง:**
> - รัน `next dev` บน localhost
> - ใช้ ngrok expose webhook URL
> - ตั้งค่า LINE OA webhook URL เป็น ngrok URL
> - ตรวจ `.env.local` ว่ามี LINE_CHANNEL_SECRET และ LINE_CHANNEL_ACCESS_TOKEN
> - ทดสอบ smoke test: ส่งข้อความ "test" และดูว่า webhook รับได้

---

### Phase 5 — Test Execution

**ทำอะไร:** รัน test case จริงและบันทึกผล
- ทำตาม steps ที่เขียนไว้ใน test case ทีละขั้น
- บันทึกผลจริงว่าตรงกับ expected result ไหม
- ถ้าไม่ตรง → เขียน bug report และส่งให้ developer แก้
- หลัง developer แก้ → retest
- ก่อนสิ้น Sprint → regression test

**Entry Criteria:** Environment พร้อม, test case เสร็จ
**Exit Criteria:** test case รัน % ที่กำหนด, defect ระดับ critical/high ถูกแก้แล้ว

**OrderFlow ตัวอย่าง — ทดสอบ flow ถามเลขบัญชีซ้ำ:**

| ขั้นตอน | Action | Expected | Actual | Status |
|---|---|---|---|---|
| 1 | ส่ง "สนใจ A001" | Bot ถามสีและไซส์ | Bot ถามสีและไซส์ | ✅ Pass |
| 2 | ส่ง "ขาว S" | Bot สร้าง order + ส่งเลขบัญชี | Bot สร้าง order + ส่งเลขบัญชี | ✅ Pass |
| 3 | ส่ง "ขอเลขบัญชีอีกที" | Bot ตอบเลขบัญชีและยอดซ้ำ | Bot ตอบเลขบัญชีและยอดซ้ำ | ✅ Pass |
| 4 | ส่ง "ขอเลขบัญชี" ก่อนมี order | Bot บอกว่ายังไม่มี order | Bot ตอบเลขบัญชีซ้ำ (ไม่มี order context) | ❌ Fail → Bug |

---

### Phase 6 — Test Closure

**ทำอะไร:** สรุปผลการทดสอบทั้งหมด
- รวม test execution results: กี่ pass, กี่ fail, กี่ blocked
- สรุป defect ที่พบ: กี่อัน fix แล้ว, กี่อันยัง open
- เขียน Test Closure Report
- รับ sign-off จาก stakeholder เพื่อยืนยันว่า QA cycle เสร็จสิ้น

**Entry Criteria:** Test Execution เสร็จตาม exit criteria
**Exit Criteria:** Test Closure Report เสร็จ และได้รับ sign-off

**OrderFlow ตัวอย่าง:**
> Test Closure สำหรับ Sprint 1A LINE Alpha:
> - รัน 8 test cases
> - Pass: 7, Fail: 1 (fixed ใน patch), Blocked: 0
> - Defects พบ 3 รายการ: variant loop, payment instruction missing, selection reset — แก้ครบแล้ว
> - Sprint sign-off: LINE webhook integration พร้อมสำหรับ alpha testing เท่านั้น (ไม่ใช่ production)

---

## 6. มุมมอง QA/UAT

สิ่งที่ QA ต้องเข้าใจเกี่ยวกับ STLC:

- **ทุก phase มี output** — Requirement Analysis → list of testable requirements, Test Planning → Test Plan, Test Case Dev → test case document, Test Execution → result log, Test Closure → report
- **ไม่ข้าม phase** — ถ้าข้าม Requirement Analysis → เขียน test case ผิดทิศ
- **Entry/Exit Criteria** สำคัญมาก — ถ้าไม่มีเงื่อนไขเหล่านี้ ทีมจะไม่รู้ว่าเสร็จแล้วหรือยัง
- **Defect ต้อง retest** — การแก้ bug ต้องตามด้วย regression test เสมอ

---

## 7. คำตอบสัมภาษณ์

### คำถาม: "What is the STLC?"

> **Answer 1:**
> "STLC stands for Software Testing Life Cycle. It is the sequence of activities that a QA team follows during testing, starting from requirement analysis through test planning, test case development, environment setup, test execution, and test closure. Each phase has defined entry and exit criteria."
>
> *(ความหมายภาษาไทย: STLC คือวงจรการทดสอบที่มีขั้นตอนชัดเจน ตั้งแต่วิเคราะห์ requirement → วางแผน → เขียน test case → เตรียม environment → รัน test → ปิด cycle โดยแต่ละ phase มีเงื่อนไขเริ่มและสิ้นสุด)*

### คำถาม: "What is the difference between SDLC and STLC?"

> **Answer 2:**
> "SDLC covers the entire software development process from planning to maintenance. STLC is a subset of SDLC that focuses specifically on the testing activities. SDLC involves all roles — developers, designers, QA, and business stakeholders — while STLC is primarily owned by the QA team."
>
> *(ความหมายภาษาไทย: SDLC ครอบคลุมทั้ง project — STLC เป็นส่วนย่อยของ SDLC เฉพาะส่วนทดสอบ — SDLC มีทุก role, STLC เป็นความรับผิดชอบหลักของ QA)*

### คำถาม: "Can you walk me through a test case you wrote?"

> **Answer 3:**
> "In my portfolio project OrderFlow, I wrote a test case for the scenario where a LINE customer asks for bank account details again after placing an order. The precondition was that the order must be in reserved_waiting_payment status. The steps were: send the product inquiry, confirm the variant, then send a repeat payment request. The expected result was that the bot replies with the bank account number and amount due. I also tested the negative case — requesting payment details before any order existed — and found a defect where the bot responded as if an order existed."
>
> *(ความหมายภาษาไทย: เขียน test case สำหรับ scenario ที่ลูกค้า LINE ถามเลขบัญชีซ้ำ — มี precondition, steps, expected result ชัดเจน และพบ defect ใน negative case)*

---

## 8. ข้อผิดพลาดที่มือใหม่มักเข้าใจผิด

❌ **"STLC คือแค่การรัน test"**
→ ผิด — STLC เริ่มตั้งแต่ Requirement Analysis และจบที่ Test Closure Report ไม่ใช่แค่รัน test

❌ **"STLC กับ SDLC เหมือนกัน"**
→ ผิด — STLC เป็นส่วนย่อยของ SDLC เฉพาะส่วน testing

❌ **"ถ้า test case pass ทั้งหมด แปลว่าระบบไม่มี bug"**
→ ผิด — test case ครอบคลุมแค่ scenario ที่เราคิดได้ ยังมี scenario ที่ไม่ได้เขียน test case

❌ **"Test Closure หมายความว่าจบแล้วไม่ต้องเทสอีก"**
→ ผิด — ถ้ามีการแก้ bug หรือเพิ่ม feature → ต้องเข้า STLC cycle ใหม่ (regression)

❌ **"เขียน test case ได้โดยไม่ต้องอ่าน requirement ก่อน"**
→ ผิด — ถ้าไม่อ่าน requirement → เขียน test case ผิดทิศ → เทสผิดจุด

---

## 9. Ray Review Checklist

- [ ] เรย์อธิบายได้ว่า STLC คืออะไร และต่างจาก SDLC ยังไง
- [ ] เรย์บอก STLC phases ได้ทั้ง 6 phase พร้อม output ของแต่ละ phase
- [ ] เรย์เข้าใจว่า Entry Criteria และ Exit Criteria คืออะไร
- [ ] เรย์เขียน test case อย่างง่ายได้ (มี precondition, steps, expected result)
- [ ] เรย์ยกตัวอย่าง STLC จาก OrderFlow ได้อย่างน้อย 1 phase
- [ ] เรย์อธิบาย scenario "ลูกค้าถามเลขบัญชีซ้ำ" ได้ครบในรูปแบบ test case
- [ ] เรย์ตอบคำถามสัมภาษณ์ข้อ 1 ได้โดยไม่ต้องอ่านจากโน้ต
- [ ] เนื้อหาไม่ overclaim ว่าเป็น production QA cycle จริง

---

*ถัดไป: อ่าน `04_test_pyramid.md` เพื่อเรียนรู้ว่า Unit Test, Integration Test, และ E2E Test ต่างกันยังไง และ QA ควรเริ่มจากชั้นไหน*
