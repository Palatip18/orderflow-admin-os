# 01 — SDLC (Software Development Life Cycle)

> **QA Learning Notes — OrderFlow Admin OS**
> ภาษาหลัก: ภาษาไทย | English: เฉพาะคำศัพท์และการฝึกสัมภาษณ์

---

## 1. ความหมายแบบง่าย

**SDLC** ย่อมาจาก **Software Development Life Cycle**
แปลตรง ๆ คือ **"วงจรชีวิตของการพัฒนาซอฟต์แวร์"**

พูดง่าย ๆ คือ — การสร้างซอฟต์แวร์ไม่ใช่แค่นั่งเขียนโค้ดอย่างเดียว
ต้องผ่านขั้นตอนที่มีลำดับชัดเจน ตั้งแต่คิด → วางแผน → สร้าง → ทดสอบ → ใช้งาน → แก้ไข

SDLC ช่วยให้ทีมรู้ว่า:
- ตอนนี้อยู่ขั้นตอนไหน?
- ใครรับผิดชอบอะไร?
- QA เข้ามาช่วยตรงไหนบ้าง?

> เปรียบได้กับการ "เปิดร้านใหม่" — ต้องมีขั้นตอนชัดเจน: คิดธุรกิจ → หาทำเล → ตกแต่ง → ทดสอบเปิดร้าน → เปิดจริง → รับ feedback และปรับปรุง

---

## 2. จำสั้น ๆ

> **SDLC = แผนที่ของการพัฒนาซอฟต์แวร์**
> ทุก phase มีหน้าที่ และ QA ต้องรู้ว่าตัวเองอยู่ phase ไหนเสมอ
> ถ้าไม่รู้ phase → ทำงานผิดจุด → พลาด defect ที่สำคัญ

---

## 3. คำศัพท์สำคัญ

| คำศัพท์ (English) | ความหมายภาษาไทย |
|---|---|
| SDLC | วงจรการพัฒนาซอฟต์แวร์ทั้งหมด ตั้งแต่ต้นจนจบ |
| Phase | ขั้นตอนแต่ละช่วงใน SDLC |
| Requirement | สิ่งที่ระบบต้องทำ — มาจากลูกค้าหรือ business |
| Stakeholder | ผู้มีส่วนได้ส่วนเสียกับโปรเจกต์ เช่น เจ้าของธุรกิจ ผู้ใช้งาน ทีมพัฒนา |
| Deployment | การนำซอฟต์แวร์ขึ้น server จริงให้ใช้งานได้ |
| Maintenance | การดูแล แก้บั๊ก ปรับปรุงหลังจาก deploy แล้ว |
| STLC | Software Testing Life Cycle — วงจรการทดสอบ (ดูไฟล์ 03) |
| Defect / Bug | ข้อผิดพลาดที่พบในระบบ |
| Sign-off | การอนุมัติ/ยืนยันว่าผ่านแล้ว พร้อมไป phase ถัดไป |

---

## 4. ตัวอย่างจาก OrderFlow

OrderFlow ถูกสร้างแบบ Sprint ซึ่งเป็น Agile แต่ SDLC phases ยังมีครบ เพียงแต่วนซ้ำในแต่ละ Sprint:

| SDLC Phase | ตัวอย่างใน OrderFlow |
|---|---|
| **Planning** | กำหนด scope: "MVP สำหรับร้านค้าออนไลน์ไทย ไม่มี database จริง ไม่มี payment จริง" |
| **Requirement Analysis** | กำหนดว่า "เมื่อลูกค้าส่งข้อความ LINE ระบบต้องแปลงเป็น order ได้" |
| **Design** | ออกแบบ flow: message → parser → order → LINE reply, ออกแบบหน้า `/orders`, `/inbox` |
| **Implementation** | เขียนโค้ด webhook route, intent parser, LINE reply logic |
| **Testing & Integration** | ทดสอบ LINE จริงบน test OA, ทดสอบ variant parsing, ทดสอบ payment flow |
| **Maintenance** | แก้ bug: order status ไม่อัปเดต, selection reset ทุก 3 วินาที, conversation loop |

### ตัวอย่างเฉพาะสำหรับ QA ใน OrderFlow

**Phase: Requirement Analysis**
> requirement คือ "ลูกค้าถามเลขบัญชีซ้ำ ระบบต้องตอบได้"
> QA ถามเพิ่ม: "ถ้าถามก่อนสร้าง order ล่ะ? ถ้าถาม 3 ครั้งในแถวล่ะ?"

**Phase: Testing & Integration**
> ทดสอบว่าเมื่อลูกค้าส่ง "ขาว S" หลังจากถามสินค้า A001
> ระบบต้องจำ context ของ order ก่อนหน้าได้ ไม่ขึ้น "ไม่เข้าใจข้อความ"

**Phase: Maintenance**
> หลังแก้บั๊ก "selection reset" ใน `/orders` ต้องตรวจซ้ำว่า filter tab, polling, และ LINE order ยังทำงานถูกต้อง

---

## 5. มุมมอง QA/UAT

QA ใน SDLC ไม่ได้ทำงานแค่ใน "Testing phase" เท่านั้น — QA เกี่ยวข้องทุก phase:

| Phase | QA ต้องทำอะไร |
|---|---|
| Planning | เข้าใจ scope และ flag ความเสี่ยงตั้งแต่ต้น |
| Requirement Analysis | อ่าน requirement และถามว่า "แล้วถ้า...ล่ะ?" (edge cases) |
| Design | ตรวจว่า design เทสได้จริงไหม? มี error path ไหม? |
| Implementation | เตรียม test case, เตรียม test data ล่วงหน้า |
| Testing & Integration | รัน test case, เขียน bug report, retest หลังแก้ |
| Maintenance | regression test — ตรวจว่าแก้อันหนึ่งไม่พังอีกอัน |

> **สิ่งสำคัญ:** QA ที่ดีไม่รอให้ developer เสร็จก่อนค่อยเริ่มทำงาน
> QA เริ่มเตรียมตั้งแต่ requirement phase แล้ว

---

## 6. คำตอบสัมภาษณ์

### คำถาม: "What is the SDLC?"

> **Answer 1:**
> "SDLC stands for Software Development Life Cycle. It is a structured process that guides a software project from planning through requirements, design, development, testing, and maintenance. QA is involved at every phase, not only during testing."
>
> *(ความหมายภาษาไทย: SDLC คือกระบวนการที่มีโครงสร้าง ตั้งแต่วางแผน → requirements → ออกแบบ → พัฒนา → ทดสอบ → maintenance และ QA มีส่วนร่วมทุก phase ไม่ใช่แค่ตอนทดสอบ)*

### คำถาม: "Where does QA fit in the SDLC?"

> **Answer 2:**
> "QA fits into every phase of the SDLC. In the requirements phase, QA reviews acceptance criteria and identifies edge cases. During design, QA checks for testability. During development, QA prepares test cases. In testing, QA executes and reports defects. In maintenance, QA runs regression tests after every fix."
>
> *(ความหมายภาษาไทย: QA มีส่วนร่วมทุก phase — ตรวจ requirement, ตรวจ design, เตรียม test case, รัน test, เขียน bug report, และ regression test หลังแก้ bug)*

### คำถาม: "Can you give an example of SDLC from your experience?"

> **Answer 3:**
> "In my portfolio project OrderFlow, I can trace each SDLC phase clearly. In planning, we defined scope as a simulated order management MVP with no real database or payment. In requirements, we defined how a LINE message should be parsed into an order. In testing, we validated the full order flow from message intake to payment instruction using a real LINE test account."
>
> *(ความหมายภาษาไทย: ใน OrderFlow เห็น SDLC ชัดเจน — Planning กำหนด scope, Requirements ระบุว่าข้อความ LINE ต้องแปลงเป็น order, Testing ทดสอบ flow จริงผ่าน LINE test account)*

---

## 7. ข้อผิดพลาดที่มือใหม่มักเข้าใจผิด

❌ **"QA ทำงานแค่ตอน Testing phase"**
→ ผิด — QA ต้องเริ่มตั้งแต่ Requirement phase เพื่อเข้าใจ requirement ก่อนเขียน test case

❌ **"SDLC กับ STLC เหมือนกัน"**
→ ผิด — SDLC คือ cycle ทั้งหมดของการพัฒนา, STLC คือ cycle ของการทดสอบโดยเฉพาะ (เป็น subset ของ SDLC)

❌ **"ถ้า developer เทสเสร็จแล้ว QA ไม่ต้องเทสซ้ำ"**
→ ผิด — QA เทสจากมุมมอง user และ business rule ไม่ใช่มุมมอง developer

❌ **"Maintenance phase ไม่ต้องเทสอะไร"**
→ ผิด — ทุกครั้งที่แก้ bug ต้อง regression test เสมอ เพราะแก้อันหนึ่งอาจพังอีกอัน

❌ **"SDLC ต้องทำตามลำดับเสมอ"**
→ ขึ้นอยู่กับ model ที่ใช้ — Waterfall ทำตามลำดับ, Agile วน loop สั้น ๆ ซ้ำ ๆ (ดูไฟล์ 02)

---

## 8. Ray Review Checklist

- [ ] เรย์อธิบายได้ว่า SDLC คืออะไร โดยไม่ต้องเปิดดูโน้ต
- [ ] เรย์บอกได้ว่า SDLC มีกี่ phase และแต่ละ phase ทำอะไร
- [ ] เรย์ยกตัวอย่างจาก OrderFlow ได้อย่างน้อย 1 phase
- [ ] เรย์อธิบายได้ว่า QA มีส่วนร่วมใน SDLC ยังไง ไม่ใช่แค่ phase testing
- [ ] เรย์บอกได้ว่า SDLC กับ STLC ต่างกันยังไง (อย่างน้อยแบบสั้น ๆ)
- [ ] เรย์ตอบคำถามสัมภาษณ์ข้อ 1 ได้โดยไม่ต้องอ่านจากโน้ต
- [ ] เนื้อหาไม่ overclaim ว่าเป็น production QA engineer จริง

---

*ถัดไป: อ่าน `02_waterfall_agile_scrum.md` เพื่อเรียนรู้ว่า Agile และ Scrum คืออะไร และ QA ทำงานใน Scrum ยังไง*
