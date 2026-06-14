# 04 — Test Pyramid (พีระมิดการทดสอบ)

> **QA Learning Notes — OrderFlow Admin OS**
> ภาษาหลัก: ภาษาไทย | English: เฉพาะคำศัพท์และการฝึกสัมภาษณ์

---

## 1. ความหมายแบบง่าย

**Test Pyramid** คือ โมเดลที่บอกว่าระบบควรมีการทดสอบแบบไหนบ้าง และควรมีสัดส่วนเท่าไหร่

รูปร่างเป็น "พีระมิด" เพราะ:
- **ฐาน (ล่างสุด)** = Unit Test — มีมากที่สุด, เร็วที่สุด, ถูกที่สุด
- **กลาง** = Integration Test — มีปานกลาง, เร็วพอสมควร
- **ยอด (บนสุด)** = UI / E2E Test — มีน้อยที่สุด, ช้าที่สุด, แพงที่สุด

```
        ╔═══════════╗
        ║  UI/E2E   ║  ← น้อย, ช้า, แพง
        ╠═══════════╣
        ║Integration║  ← ปานกลาง
        ╠═══════════╣
        ║   Unit    ║  ← เยอะ, เร็ว, ถูก
        ╚═══════════╝
```

> เปรียบได้กับการ "ตรวจคุณภาพสินค้าก่อนส่ง"
> ตรวจชิ้นส่วนแต่ละชิ้น (Unit) → ตรวจว่าชิ้นส่วนประกอบกันได้ (Integration) → ทดสอบว่าใช้งานจริงได้ (E2E)

---

## 2. จำสั้น ๆ

> **Unit Test = เล็ก, เร็ว, มาก, แยกส่วน**
> **Integration Test = เชื่อมหลายส่วน, ทดสอบ flow**
> **E2E Test = เหมือน user จริง, ช้า, ทำน้อย แต่สำคัญ**
>
> **กฎ:** ยิ่งอยู่สูงบนพีระมิด = ยิ่งช้า, ยิ่งแพง, ยิ่งบอกสาเหตุ bug ได้ยาก

---

## 3. คำศัพท์สำคัญ

| คำศัพท์ (English) | ความหมายภาษาไทย |
|---|---|
| Test Pyramid | โมเดลพีระมิดการทดสอบ แสดงสัดส่วนของ test แต่ละประเภท |
| Unit Test | ทดสอบหน่วยเล็กที่สุดของโค้ด เช่น function เดียว |
| Integration Test | ทดสอบว่าหลายส่วนทำงานร่วมกันได้ถูกต้อง |
| E2E Test | End-to-End Test — ทดสอบ flow ทั้งหมดเหมือน user ใช้จริง |
| UI Test | ทดสอบผ่านหน้าจอ browser หรือ app |
| Mocking | จำลอง dependency บางอย่าง เช่น จำลองว่า LINE ตอบแล้ว โดยไม่ต้องส่งจริง |
| Test Coverage | สัดส่วนของโค้ดที่ถูกครอบคลุมด้วย test |
| Regression Test | ทดสอบซ้ำว่าแก้ bug แล้วไม่พัง feature อื่น |
| Flaky Test | Test ที่ result ไม่แน่นอน — บางครั้ง pass บางครั้ง fail โดยไม่มีเหตุผล |
| Automated Test | Test ที่รันด้วย script อัตโนมัติ ไม่ต้องคลิกเอง |
| Manual Test | Test ที่ทำด้วยมือ คลิก ดู ตรวจด้วยตนเอง |

---

## 4. สามชั้นของ Test Pyramid

### ชั้นที่ 1 — Unit Test (ฐานพีระมิด)

**คืออะไร:** ทดสอบ logic เล็ก ๆ ของโค้ด แบบแยกส่วนจาก dependency อื่น

- ทดสอบ function เดียว หรือ method เดียว
- ไม่ต้องเชื่อมต่อ database จริง, server จริง, LINE จริง
- ใช้ mocking แทน dependency ภายนอก
- รันได้เร็วมาก — หลายพัน test ใน ไม่กี่วินาที
- ถ้า test fail → รู้ทันทีว่า logic ตรงไหนผิด

**ข้อดี:** เร็ว, ถูก, แยก bug ได้ชัด
**ข้อเสีย:** ไม่ทดสอบว่าส่วนต่าง ๆ ทำงานร่วมกันได้จริง

**OrderFlow ตัวอย่าง Unit Test:**

| ทดสอบ | Input | Expected |
|---|---|---|
| ตรวจว่า "ขอเลขบัญชี" เป็น keyword ถามเลขบัญชี | `"ขอเลขบัญชี"` | `true` |
| ตรวจว่า "โอนเงินแล้ว" เป็น keyword แจ้งชำระ | `"โอนเงินแล้วนะคะ"` | `true` |
| ตรวจ stock ว่ามีสินค้า A001 สี ขาว ไซส์ S ไหม | `productId: "A001", color: "ขาว", size: "S"` | `true` (มี variant) |
| ตรวจ status transition ถูกไหม | `currentStatus: "paid_waiting_address"` → `"ready_to_ship"` | valid transition |
| ตรวจ normalizeColor — "white" แปลงเป็น "ขาว" | `"white"` | `"ขาว"` |
| ตรวจ normalizeSize — "small" แปลงเป็น "S" | `"small"` | `"S"` |

---

### ชั้นที่ 2 — Integration Test (กลางพีระมิด)

**คืออะไร:** ทดสอบว่าหลายส่วนของระบบทำงานร่วมกันได้ถูกต้อง

- ทดสอบ flow ที่ผ่านหลาย component
- อาจเชื่อมต่อ database จำลอง, API จำลอง, หรือ API จริงบน test environment
- ช้ากว่า Unit Test แต่เร็วกว่า E2E
- บอกได้ว่า "connection ระหว่าง X กับ Y ทำงานถูกไหม"

**ข้อดี:** ทดสอบว่าส่วนต่าง ๆ ประกอบกันได้จริง
**ข้อเสีย:** ถ้า fail → อาจหา root cause ยากกว่า Unit Test เพราะมีหลายส่วน

**OrderFlow ตัวอย่าง Integration Test:**

```
ข้อความลูกค้า LINE
    ↓
webhook รับและ verify signature
    ↓
intent parser แปลงข้อความเป็น intent
    ↓
order reservation สร้าง order ใน memory store
    ↓
payment instruction builder สร้าง reply message
    ↓
LINE API ส่ง reply กลับลูกค้า
```

ทดสอบว่า:
- ข้อความ "สนใจ A001" → intent ถูกต้อง → ถาม variant → รับ "ขาว S" → สร้าง order → ส่ง payment instruction

Integration test จะจับ defect แบบนี้:
- Parser เข้าใจ intent ถูก แต่ order store บันทึกผิด
- Order สร้างถูก แต่ payment message format ผิด
- Payment message ถูก แต่ LINE reply token หมดอายุ

---

### ชั้นที่ 3 — UI / E2E Test (ยอดพีระมิด)

**คืออะไร:** ทดสอบ flow ทั้งหมดเหมือนกับ user ใช้งานจริง ผ่าน browser หรือ app

- ทดสอบตั้งแต่ต้นจนจบ — เปิด browser → คลิก → กรอก → ส่ง → เห็นผล
- ไม่สนใจว่า code ข้างในทำงานยังไง — สนใจแค่ว่า user เห็นอะไร
- ช้าที่สุด เพราะต้องรอ browser render, network, database จริง
- แพงที่สุดในแง่ maintenance เพราะถ้า UI เปลี่ยน → test อาจ fail

**ข้อดี:** ทดสอบ user experience จริง ครอบคลุมทุก layer
**ข้อเสีย:** ช้า, flaky ง่าย, ถ้า fail หา root cause ยาก, maintain ยาก

**OrderFlow ตัวอย่าง E2E Test:**

```
จำลอง user flow ใน /simulator:
1. เปิด /simulator → สร้าง "customer inquiry" event
2. เปิด /inbox → เห็นข้อความลูกค้าปรากฏ
3. เปิด /orders → เห็น order ใหม่สร้างขึ้น (reserved_waiting_payment)
4. เปิด /simulator → trigger "payment_verified_mock"
5. เปิด /orders → เห็น order เปลี่ยนเป็น paid_waiting_address
6. เปิด /simulator → trigger "address_received"
7. เปิด /orders → เห็น order เปลี่ยนเป็น ready_to_ship
8. เปิด /dashboard → เห็น metrics อัปเดต
```

นี่คือ E2E test ที่ทดสอบ user experience จาก inbox → order → status update → dashboard

---

## 5. เปรียบเทียบสามชั้น

| ประเด็น | Unit Test | Integration Test | E2E / UI Test |
|---|---|---|---|
| ความเร็ว | เร็วมาก (ms) | ปานกลาง (s) | ช้า (นาที) |
| ราคา | ถูก | ปานกลาง | แพง |
| จำนวนที่ควรมี | เยอะที่สุด | ปานกลาง | น้อย |
| หา root cause | ง่าย | ปานกลาง | ยาก |
| Flaky risk | ต่ำ | ปานกลาง | สูง |
| ครอบคลุม | logic เดียว | หลาย component | ทั้ง system |
| ตัวอย่าง OrderFlow | normalizeColor, keyword detect | webhook → parser → order | simulator → inbox → orders → dashboard |

---

## 6. ทำไม Unit Test ต้องเยอะกว่า E2E Test?

เพราะ:

1. **Unit Test เร็วกว่ามาก** — รัน 1,000 unit tests ใน 1 วินาที แต่รัน 1 E2E test อาจใช้ 30 วินาที
2. **Unit Test หา bug ได้ง่ายกว่า** — รู้ทันทีว่า function ไหนผิด, E2E บอกแค่ว่า "flow พัง" แต่ไม่รู้เพราะอะไร
3. **Unit Test maintain ง่ายกว่า** — ถ้า UI เปลี่ยน E2E test อาจ fail ทั้งหมด แต่ Unit Test ไม่ได้รับผล
4. **E2E Test แพงและ flaky** — หน้าจอ load ช้า, network ไม่เสถียร → E2E fail โดยไม่มีบั๊กจริง

> **Anti-pattern ที่ควรหลีกเลี่ยง: "Ice Cream Cone"**
> มี E2E Test เยอะ, Integration Test ปานกลาง, Unit Test น้อย — ตรงข้ามกับ pyramid
> ผลคือ: test suite ช้า, flaky, maintain ยาก, หา bug ยาก

---

## 7. QA มือใหม่ควรเริ่มจากชั้นไหน?

สำหรับ transition QA ที่กำลังเรียนรู้:

**เริ่มจาก Manual Testing (สิ่งที่ทำได้ทันที):**
- เรียนเขียน test case ก่อน — ไม่ต้องเขียนโค้ด
- ทำ manual E2E test — คลิก ดู ตรวจเอง
- เขียน bug report — บันทึกผลและรายงาน defect

**เรียนรู้ Unit/Integration Test:**
- เข้าใจ concept ว่า unit test test อะไร
- อ่าน test code ที่มีอยู่แล้วใน project
- ถ้ามีเวลา ลองเขียน unit test อย่างง่าย

**สำหรับ OrderFlow capstone:**
- ชั้น Unit และ Integration ยังไม่ได้เขียน automated test จริง (เป็น MVP portfolio ไม่มี test suite)
- ชั้น E2E ทำแบบ manual — คลิกทดสอบด้วยตัวเองและบันทึกผล
- การทำ manual test อย่างมีระบบ (test case, test log) คือ QA skill ที่สำคัญกว่าการเขียน automated test สำหรับ junior transition

---

## 8. มุมมอง QA/UAT

QA ควรรู้จัก Test Pyramid เพื่อ:

- **สื่อสารกับ developer** ได้ว่าต้องการ test แบบไหนเพิ่ม
- **ประเมิน test coverage** — ถ้า project มีแต่ E2E test แต่ไม่มี unit test → risk สูง
- **ตั้งความคาดหวังที่ถูกต้อง** — UAT เป็น E2E test ชั้นบน ไม่ใช่แทน unit test ได้
- **เลือก test type ให้เหมาะงาน** — bug ใน logic → unit test, bug ใน flow → integration หรือ E2E

---

## 9. คำตอบสัมภาษณ์

### คำถาม: "What is the Test Pyramid?"

> **Answer 1:**
> "The Test Pyramid is a model that describes three layers of testing: Unit Tests at the base, Integration Tests in the middle, and UI or E2E Tests at the top. The idea is to have more unit tests because they are fast and cheap, fewer integration tests, and even fewer E2E tests because they are slow, expensive, and harder to maintain."
>
> *(ความหมายภาษาไทย: Test Pyramid คือโมเดล 3 ชั้น — Unit (ล่าง, เยอะ, เร็ว, ถูก), Integration (กลาง), E2E (บน, น้อย, ช้า, แพง) — เน้นมี unit test เยอะเพราะคุ้มค่าที่สุด)*

### คำถาม: "What is the difference between Unit Test and E2E Test?"

> **Answer 2:**
> "A unit test tests a single small piece of logic in isolation, such as a function that validates a keyword or normalizes a color value. An E2E test simulates an entire user journey from start to finish, such as a customer sending a LINE message, an order being created, and the dashboard updating. Unit tests are fast and pinpoint bugs precisely, while E2E tests are slow but confirm the full user experience works."
>
> *(ความหมายภาษาไทย: Unit test ทดสอบ logic เล็ก ๆ แยกส่วน เช่น function เดียว — E2E test ทดสอบ flow ทั้งหมดเหมือน user จริง — Unit เร็วและหา bug ง่าย, E2E ช้าแต่ยืนยัน user experience)*

### คำถาม: "Where does manual testing fit in the Test Pyramid?"

> **Answer 3:**
> "Manual testing is most commonly applied at the top layer — exploratory testing, UAT, and E2E verification. However, manual testing is also used at the integration level when automated tests are not yet in place. For a junior QA role, strong manual test case writing and execution, combined with clear defect reporting, is often more valuable than automated test coding skills."
>
> *(ความหมายภาษาไทย: Manual testing ส่วนใหญ่อยู่ชั้นบน — exploratory, UAT, E2E — แต่ก็ใช้ชั้น integration ได้ถ้ายังไม่มี automation สำหรับ junior QA การเขียน test case และ bug report ที่ดีมีคุณค่ามากกว่า automation coding)*

---

## 10. ข้อผิดพลาดที่มือใหม่มักเข้าใจผิด

❌ **"E2E Test ดีกว่า Unit Test เพราะทดสอบครบกว่า"**
→ ผิด — E2E ครอบคลุมกว่า แต่ช้า, แพง, flaky, และหา root cause ยาก ไม่ควรใช้แทน unit test

❌ **"ถ้ามีแค่ manual test ไม่ถือว่าเป็น QA จริง"**
→ ผิด — manual testing ที่มีระบบ (test case, bug report, test log) เป็น QA skill ที่มีคุณค่ามากสำหรับ junior และ mid-level

❌ **"Unit test เป็นหน้าที่ developer ไม่ใช่ QA"**
→ ขึ้นอยู่กับทีม — บางทีม QA เขียน unit test ด้วย บางทีม developer เป็นคนเขียน แต่ QA ต้องเข้าใจว่า unit test คืออะไร

❌ **"Test Pyramid ต้องทำทุกชั้นเสมอ"**
→ ขึ้นอยู่กับ project — MVP หรือ prototype อาจมีแค่ manual E2E test ก่อน แล้วเพิ่ม unit test ทีหลัง

❌ **"Flaky test แปลว่าระบบมีปัญหา"**
→ ไม่เสมอไป — Flaky test อาจเกิดจาก test เองไม่เสถียร เช่น รอ network ช้าไป ไม่ใช่ระบบพัง

---

## 11. Ray Review Checklist

- [ ] เรย์วาดรูป Test Pyramid ได้และอธิบายแต่ละชั้นได้
- [ ] เรย์บอกความแตกต่างระหว่าง Unit, Integration, และ E2E ได้อย่างน้อย 2 ด้าน
- [ ] เรย์ยกตัวอย่าง Unit Test จาก OrderFlow ได้อย่างน้อย 2 ตัวอย่าง
- [ ] เรย์อธิบาย Integration Test flow ของ OrderFlow ได้ (message → parser → order → reply)
- [ ] เรย์อธิบาย E2E flow ใน /simulator → /orders → /dashboard ได้
- [ ] เรย์เข้าใจว่าทำไม Unit Test ต้องมีมากกว่า E2E Test
- [ ] เรย์เข้าใจว่า Manual Testing อยู่ที่ชั้นไหนของ pyramid
- [ ] เรย์ตอบคำถามสัมภาษณ์ข้อ 1 ได้โดยไม่ต้องอ่านจากโน้ต
- [ ] เนื้อหาไม่ overclaim ว่ามี automated test suite จริงใน OrderFlow

---

*โน้ตชุดนี้ครบแล้ว 4 หัวข้อ ถัดไป: `05_test_cases.md` — การเขียน Test Case อย่างมีระบบ*
