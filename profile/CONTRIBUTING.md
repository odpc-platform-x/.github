<!-- CONTRIBUTING.md -->

# แนวทางการมีส่วนร่วมและข้อกำหนดการพัฒนา (Contribution Guidelines)

เพื่อให้การพัฒนาระบบเป็นไปอย่างมีมาตรฐานและมีความมั่นคงปลอดภัยสูงสุด ผู้มีส่วนร่วมในโครงการกรุณาปฏิบัติตามแนวทางดังต่อไปนี้:

## 1. ความปลอดภัยและการคุ้มครองข้อมูล (Security & Data Privacy)
* **ความมั่นคงปลอดภัยของข้อมูล:** ห้าม Hardcode ข้อมูลสำคัญ เช่น API Key, Password, Secret Key หรือ Credentials ใดๆ ลงใน Source Code โดยเด็ดขาด ให้จัดการผ่าน Environment Variables (`.env`) หรือ Secret Management เท่านั้น
* **การคุ้มครองข้อมูลส่วนบุคคล (PDPA):** ห้ามนำข้อมูลจริงของประชาชนหรือผู้ใช้งานในระบบ Production มาใช้ในการพัฒนาหรือทดสอบ (Dev/Test) ให้ใช้ข้อมูลจำลอง (Mock Data) ที่ไม่มีข้อมูลชี้ตัวบุคคลได้เท่านั้น
* **การตรวจสอบช่องโหว่:** โค้ดทุกชุดต้องผ่านการสแกนความปลอดภัย (SAST/DAST) และไม่มีช่องโหว่ความปลอดภัยระดับ High หรือ Critical ก่อนทำการรวมโค้ด

## 2. กระบวนการทำงานและการบริหาร Branch (Git Workflow)
* **โครงสร้าง Branch หลัก:**
  * `main` / `production`: สำหรับ Source Code ที่ผ่านการทดสอบและพร้อมขึ้นใช้งานจริง
  * `develop`: Branch หลักสำหรับการรวมโค้ดเพื่อทดสอบในระบบ Staging/Dev
* **การตั้งชื่อ Branch พัฒนา:**
  * ให้สร้าง Branch แยกตามประเภทงาน โดยใช้วิธีการตั้งชื่อ ดังตัวอย่าง:
    * `feature/GOV-101-user-authentication`
    * `fix/GOV-205-pdf-export-bug`

## 3. รูปแบบ Commit Message (Commit Conventions)
ใช้รูปแบบ Conventional Commits พร้อมระบุเลข Task/Issue ของหน่วยงาน เพื่อความสะดวกในการตรวจสอบย้อนหลัง (Audit Log):
* `feat`: เพิ่มฟีเจอร์ใหม่ (เช่น `feat(auth): [GOV-101] add NDID login verification`)
* `fix`: แก้ไข Bug (เช่น `fix(report): [GOV-205] fix pdf encoding issue`)
* `docs`: แก้ไขเอกสาร (เช่น `docs(api): update OpenAPI specification`)
* `refactor`: ปรับปรุงโครงสร้างโค้ดโดยไม่เปลี่ยนพฤติกรรมของระบบ
* `sec`: การปรับปรุงหรือแก้ช่องโหว่ด้านความปลอดภัย

## 4. มาตรฐานโค้ดและการทดสอบ (Code Quality & Testing)
* **Coding Standards:** ต้องผ่านการตรวจ Formatting และ Linter ตามที่โครงการกำหนดก่อน Commit ทุกครั้ง
* **Automated Testing:** 
  * ฟังก์ชันหรือ API ที่สร้างใหม่ต้องมี Unit Test หรือ Integration Test ควบคู่เสมอ
  * โค้ดต้องผ่าน Test Suite ทั้งหมด และรักษา Code Coverage ให้เป็นไปตามมาตรฐานที่กำหนด

## 5. การส่ง Pull Request / Merge Request (PR/MR)
1. อัปเดต Branch ของตนเองให้ตรงกับ `develop` ล่าสุดเสมอเพื่อลด Merge Conflict
2. สร้าง PR/MR เข้าสู่ Branch `develop` พร้อมระบุรายละเอียดใน PR Template:
   * **วัตถุประสงค์ (Objective):** อธิบายสั้นๆ ว่า PR นี้ทำอะไร
   * **เลขที่งาน (Issue ID):** อ้างอิงลิงก์จากระบบติดตามงาน (เช่น Jira, Redmine)
   * **รายการที่เปลี่ยนแปลง (Changes):** สรุปสิ่งที่แก้ไขหรือเพิ่มเข้ามา
   * **ขั้นตอนการทดสอบ (How to test):** ระบุวิธีสอบทานโค้ดและผลการทดสอบ
3. **Code Review:** ต้องได้รับการตรวจสอบและ Approve จาก Reviewer หรือ Team Lead อย่างน้อย 1–2 คน จึงจะสามารถ Merge ได้
