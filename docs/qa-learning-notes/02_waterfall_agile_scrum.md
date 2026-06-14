# 02 — Waterfall, Agile, และ Scrum

> **QA Learning Notes — OrderFlow Admin OS**
> ภาษาหลัก: ภาษาไทย | English: เฉพาะคำศัพท์และการฝึกสัมภาษณ์

---

## 1. ความหมายแบบง่าย

### Waterfall คืออะไร?

**Waterfall** คือ model การพัฒนาซอฟต์แวร์ที่ทำทีละ phase อย่างเป็นลำดับ
เหมือน "น้ำตก" — ไหลจากบนลงล่าง ย้อนกลับไม่ได้

```
Planning → Requirement → Design → Development → Testing → Deployment
```

- phase ก่อนหน้าต้องเสร็จ 100% ก่อนถึงจะไป phase ถัดไปได้
- ถ้าพบ bug ใน Testing phase และ root cause อยู่ใน Requirement — ต้องย้อนกลับไปแก้ไกลมาก
- เหมาะกับโปรเจกต์ที่ requirement ชัดเจน ไม่เปลี่ยนบ่อย เช่น ระบบ banking, ระบบราชการ

> เปรียบได้กับ "สร้างบ้าน" — วาง foundation ก่อน แล้วค่อยสร้างผนัง ค่อยทำหลังคา ไม่สามารถทำพร้อมกันได้

---

### Agile คืออะไร?

**Agile** คือ แนวคิด (mindset) หรือ philosophy ของการพัฒนาซอฟต์แวร์
ไม่ใช่ tool หรือ method เฉพาะ แต่เป็นชุดค่านิยม:

- ส่งงานที่ใช้ได้จริงบ่อย ๆ ดีกว่ารอส่งครั้งเดียวครบสมบูรณ์
- รับ feedback จาก customer เร็ว ๆ และปรับได้
- ทีมสื่อสารตรงดีกว่าเอกสารหนา ๆ
- ตอบสนองต่อการเปลี่ยนแปลงได้ดีกว่า Waterfall

> เปรียบได้กับ "ร้านอาหาร" ที่ส่งจานแรกก่อน แล้วรับ feedback จากลูกค้าว่าชอบไหม เค็มไปไหม แล้วค่อยปรับก่อนส่งจานต่อ

Agile ไม่ได้บอกวิธีทำ — แต่ Scrum, Kanban, XP (Extreme Programming) เป็น framework ที่นำ Agile มาใช้จริง

---

### Scrum คืออะไร?

**Scrum** คือ framework (โครงสร้างการทำงาน) ที่นำ Agile มาใช้ในทีมจริง
ทำงานเป็น **Sprint** — ช่วงเวลาสั้น ๆ (มักเป็น 1–4 สัปดาห์) ที่ทีม deliver งานชิ้นหนึ่ง

Scrum ประกอบด้วย:
- **Roles** — ใครทำอะไร
- **Events** — ประชุมและกิจกรรมอะไรบ้าง
- **Artifacts** — เอกสารหรือ output อะไรบ้าง

---

## 2. จำสั้น ๆ

> **Waterfall = ทำทีละขั้น, ย้อนกลับยาก, requirement ต้องชัดก่อน**
> **Agile = mindset, ส่งบ่อย ๆ, รับ feedback เร็ว, ยืดหยุ่น**
> **Scrum = วิธีทำ Agile จริง ๆ โดยแบ่งงานเป็น Sprint สั้น ๆ**

---

## 3. คำศัพท์สำคัญ

| คำศัพท์ (English) | ความหมายภาษาไทย |
|---|---|
| Waterfall | model พัฒนาแบบเรียงลำดับ ทำครบก่อนไปต่อ |
| Agile | แนวคิดการพัฒนาแบบยืดหยุ่น ส่งงานบ่อย รับ feedback |
| Scrum | framework สำหรับทำ Agile จริง ๆ ในทีม |
| Sprint | ช่วงเวลาทำงานสั้น ๆ (1–4 สัปดาห์) ใน Scrum |
| Sprint Planning | ประชุมวางแผนว่า Sprint นี้จะทำอะไร |
| Daily Scrum / Standup | ประชุมสั้น ๆ ทุกวัน — เมื่อวานทำอะไร, วันนี้จะทำอะไร, ติดอะไร |
| Sprint Review | ประชุมแสดงผลงานสิ้น Sprint ให้ stakeholder ดู |
| Sprint Retrospective | ประชุมทบทวน — Sprint นี้ดีตรงไหน แย่ตรงไหน ปรับอะไรได้ |
| Product Backlog | รายการงานทั้งหมดที่ต้องทำ (เรียงลำดับความสำคัญ) |
| Sprint Backlog | งานที่เลือกมาทำใน Sprint นี้ |
| Velocity | ความเร็วของทีม วัดจากปริมาณงานที่ทำเสร็จใน 1 Sprint |
| Increment | ชิ้นงานที่ได้จาก Sprint ที่ทดสอบแล้วและพร้อมใช้งาน |

---

## 4. Scrum Roles (บทบาทใน Scrum)

### Product Owner
- เป็นตัวแทนของ business / customer
- จัดลำดับความสำคัญของ Product Backlog
- ตัดสินใจว่าทำอะไรก่อน อะไรหลัง
- อนุมัติหรือปฏิเสธงานที่ทีม deliver

### Scrum Master
- ดูแลให้กระบวนการ Scrum ทำงานได้ถูกต้อง
- ไม่ใช่ "หัวหน้า" — แต่เป็น "facilitator" ช่วยให้ทีมทำงานได้ราบรื่น
- แก้ปัญหา blocker ที่ทีมติด

### Development Team
- นักพัฒนา, designer, QA — ทุกคนที่ช่วย deliver งาน
- ใน Scrum ทีมพัฒนาต้อง self-organize ได้

### QA Tester
- รับผิดชอบคุณภาพงานใน Sprint
- เขียน test case, รัน test, รายงาน defect
- ทำ regression test ก่อน Sprint สิ้นสุด

### Stakeholder
- ผู้มีส่วนได้เสีย — เจ้าของธุรกิจ, ลูกค้า, ผู้ใช้งาน
- เข้าร่วม Sprint Review เพื่อดูผลงานและให้ feedback

---

## 5. Scrum Events (กิจกรรมใน Scrum)

### Sprint Planning
- ทำตอนเริ่ม Sprint ใหม่
- ทีมเลือกงานจาก Product Backlog มาทำใน Sprint นี้
- กำหนด Sprint Goal — Sprint นี้จะ deliver อะไร?
- QA มีส่วน: ตรวจ requirement ของงานแต่ละชิ้น ถามเรื่อง edge case

### Daily Scrum / Daily Standup
- ประชุมสั้น ๆ ทุกวัน ไม่เกิน 15 นาที
- แต่ละคนตอบ 3 ข้อ:
  1. เมื่อวานทำอะไรสำเร็จ?
  2. วันนี้จะทำอะไร?
  3. มีอะไรติดขัดไหม?
- QA มีส่วน: แจ้งว่า test ไหนผ่าน ไหนไม่ผ่าน มี blocker ไหม

### Sprint Review
- ทำตอนสิ้น Sprint
- ทีม demo งานที่เสร็จให้ stakeholder ดู
- รับ feedback และปรับ backlog
- QA มีส่วน: ยืนยันว่างานที่ demo นั้นผ่าน test แล้ว

### Sprint Retrospective
- ทำหลัง Sprint Review
- ทีมพูดถึง: ทำได้ดีอะไร, แย่อะไร, จะปรับอะไรใน Sprint หน้า
- QA มีส่วน: ให้ feedback เรื่อง test process, บอก defect ที่เกิดซ้ำ

---

## 6. Waterfall กับ Agile ต่างกันยังไง?

| ประเด็น | Waterfall | Agile |
|---|---|---|
| ลำดับการทำงาน | ทำทีละ phase ตามลำดับ | วนซ้ำเป็น Sprint สั้น ๆ |
| Requirement เปลี่ยนได้ไหม | ยาก — ต้องวางแผนใหม่ | ยืดหยุ่น — ปรับได้ทุก Sprint |
| Feedback | รับ feedback ช้า (ตอนสิ้นโปรเจกต์) | รับ feedback เร็ว (สิ้น Sprint) |
| Risk | ถ้าพบ bug ช้า ต้นทุนสูงมาก | พบ bug เร็ว แก้ได้ทัน Sprint ถัดไป |
| เหมาะกับ | requirement ชัด ไม่เปลี่ยน | requirement เปลี่ยนบ่อย ต้องการ feedback |
| QA เข้าเมื่อไหร่ | ส่วนใหญ่ตอน Testing phase | ทุก Sprint ตั้งแต่ต้น |

---

## 7. Agile กับ Scrum ต่างกันยังไง?

| | Agile | Scrum |
|---|---|---|
| คืออะไร | Mindset / Philosophy | Framework / วิธีทำจริง |
| ใช้งานยังไง | เป็นหลักคิด ไม่มี tool เฉพาะ | มี roles, events, artifacts ชัดเจน |
| เปรียบได้กับ | "เชื่อในการทำงานแบบยืดหยุ่น" | "ใช้ Scrum board, Sprint, Standup" |

> Agile = แนวคิด | Scrum = วิธีปฏิบัติ
> ทุก Scrum ใช้ Agile แต่ไม่ใช่ทุก Agile ใช้ Scrum

---

## 8. ตัวอย่างจาก OrderFlow (solo AI-assisted capstone)

OrderFlow ถูกสร้างในรูปแบบ Sprint แบบ Agile แต่เป็น solo capstone project ดังนั้น roles จะแตกต่างจาก Scrum ทีมจริง:

| Scrum Role | ใน OrderFlow capstone |
|---|---|
| **Stakeholder** | Ray — เจ้าของโปรเจกต์และผู้กำหนดทิศทาง |
| **Product Owner** | Ray — ตัดสินใจ scope, priority, และ acceptance criteria |
| **QA Learner** | Ray — เรียน QA concept และฝึกเขียน test case/evidence |
| **QA/Product Coach** | ChatGPT — ช่วยคิด concept, ตั้งคำถาม, แนะนำแนวทาง |
| **Delivery Assistant** | Antigravity — ช่วย implement code และ documentation |
| **Development Team** | AI tools — ช่วย deliver feature ตาม scope ที่ Ray กำหนด |
| **Product** | OrderFlow Admin OS — ระบบจำลองที่ใช้ฝึก QA |

> **หมายเหตุสำคัญ:** AI tools เป็นเพียง "ผู้ช่วย" — Ray เป็นผู้ตัดสินใจ scope, approve changes, และเป็นเจ้าของ learning process ทั้งหมด
> ไม่ใช่ "ทีม Scrum จริง" — เป็น solo learning capstone ที่จำลองโครงสร้าง Scrum

### Sprint ที่ทำไปแล้วใน OrderFlow

| Sprint | Sprint Goal | ผล |
|---|---|---|
| Sprint 0A | สร้าง MVP: inbox, orders, dashboard, simulator, notifications | ✅ Done |
| Sprint 0B | Integration patch + bug fixes + automation flow | ✅ Done |
| Sprint 1A | LINE Messaging API alpha integration + payment flow | ✅ Done |
| QA Capstone | เรียน QA/UAT concepts และสร้าง evidence pack | 🔄 In Progress |

---

## 9. มุมมอง QA/UAT

ใน Scrum QA ต้องทำงานตลอดทุก Sprint ไม่ใช่รอ developer เสร็จก่อน:

- **Sprint Planning:** ถาม requirement ให้ชัด เข้าใจ acceptance criteria
- **ระหว่าง Sprint:** เขียน test case, เตรียม test data, เทส feature ที่เสร็จแล้ว
- **Sprint Review:** ยืนยันว่างานผ่าน test ก่อน demo
- **Retrospective:** feedback เรื่อง defect ที่เกิดซ้ำหรือ test process ที่ควรปรับ

QA ใน Agile ต้องพร้อม:
- เปลี่ยน test case เมื่อ requirement เปลี่ยน
- Retest เร็ว เพราะ fix มาเร็ว
- สื่อสารกับ developer โดยตรง ไม่ผ่านเอกสารหนา ๆ

---

## 10. คำตอบสัมภาษณ์

### คำถาม: "What is the difference between Waterfall and Agile?"

> **Answer 1:**
> "Waterfall follows a strict sequential process where each phase must be completed before moving to the next. Agile is an iterative approach where teams deliver working software in short cycles called sprints and continuously receive feedback. Agile allows requirements to change; Waterfall does not."
>
> *(ความหมายภาษาไทย: Waterfall ทำทีละ phase ตามลำดับ เปลี่ยน requirement ยาก — Agile วนซ้ำเป็น Sprint สั้น ๆ รับ feedback เร็ว และปรับได้)*

### คำถาม: "What is Scrum and how does QA fit in it?"

> **Answer 2:**
> "Scrum is an Agile framework where work is done in time-boxed sprints, usually one to four weeks. QA participates throughout the sprint — reviewing requirements during sprint planning, writing and executing test cases during the sprint, and running regression tests before the sprint review. QA does not wait until the end to start testing."
>
> *(ความหมายภาษาไทย: Scrum เป็น framework ที่แบ่งงานเป็น Sprint สั้น ๆ — QA ทำงานตลอด Sprint ตั้งแต่ดู requirement ไปจนถึง regression test ก่อน Sprint สิ้นสุด)*

### คำถาม: "Have you worked in an Agile environment?"

> **Answer 3:**
> "In my portfolio project OrderFlow, I applied Agile principles by working in defined sprints with clear sprint goals and scope boundaries. Each sprint had its own requirements, delivery, and review cycle. As the QA learner in this solo capstone, I practiced reviewing acceptance criteria, identifying edge cases, and validating fixes across sprints."
>
> *(ความหมายภาษาไทย: ใน OrderFlow ทำงานแบบ Agile Sprint มี goal ชัดเจน ทุก Sprint มี requirement, delivery, และ review — ฝึก QA role ตลอด: ดู acceptance criteria, หา edge case, ทดสอบ fixes)*

---

## 11. ข้อผิดพลาดที่มือใหม่มักเข้าใจผิด

❌ **"Agile กับ Scrum คือสิ่งเดียวกัน"**
→ ผิด — Agile คือ mindset, Scrum คือ framework ที่ใช้ทำ Agile จริง

❌ **"Scrum Master คือหัวหน้าทีม"**
→ ผิด — Scrum Master ไม่มีอำนาจสั่งงาน เป็นแค่ facilitator ช่วยให้ทีมทำงานได้ราบรื่น

❌ **"QA ต้องรอ developer เสร็จก่อนถึงจะเริ่มได้"**
→ ผิด — QA เริ่มเขียน test case และเตรียม test data ตั้งแต่ต้น Sprint

❌ **"Sprint Review คือการ present ให้ดูสวยงาม"**
→ ผิด — Sprint Review คือการ demo งานจริงที่ใช้งานได้ และรับ feedback ตรง ๆ จาก stakeholder

❌ **"Waterfall ไม่มีที่ใช้แล้ว"**
→ ผิด — หลายองค์กร เช่น ภาครัฐ, ธนาคาร ยังใช้ Waterfall เพราะ requirement ชัดเจนและต้องการเอกสารครบถ้วน

---

## 12. Ray Review Checklist

- [ ] เรย์อธิบายได้ว่า Waterfall, Agile, Scrum ต่างกันยังไง
- [ ] เรย์บอกได้ว่า Agile กับ Scrum ต่างกันยังไง (mindset vs framework)
- [ ] เรย์บอก Scrum events ได้ทั้ง 4 อย่าง พร้อมอธิบายว่า QA ทำอะไรในแต่ละ event
- [ ] เรย์เข้าใจว่า QA ทำงานตลอด Sprint ไม่ใช่แค่ตอนท้าย
- [ ] เรย์ยกตัวอย่าง Sprint ใน OrderFlow ได้อย่างน้อย 1 Sprint
- [ ] เรย์อธิบายได้ว่า role ของ AI tools ใน OrderFlow capstone คืออะไร โดยไม่ overclaim ว่าเป็น "ทีม Scrum จริง"
- [ ] เรย์ตอบคำถามสัมภาษณ์ข้อ 1 ได้โดยไม่ต้องอ่านจากโน้ต

---

*ถัดไป: อ่าน `03_stlc.md` เพื่อเรียนรู้ว่า STLC คืออะไร และ QA ทำงานในวงจรการทดสอบยังไง*
