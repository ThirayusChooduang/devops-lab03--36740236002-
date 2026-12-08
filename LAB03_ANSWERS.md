
# Lab 03 คำตอบ

ชื่อ-สกุล: ถิรายุส ชูดวง
รหัสนักศึกษา: 367402360002

## Q0
ผล git version 2.56.1.windows.1

ผล user.email=example@gmail.com
bash: user.name=Thirayus: command not found
bash: user.email=example@gmail.com: command not found


## Q1.1
หลังใช้คำสั่ง patch ค่า b ในไฟล์ calc_restore.py เปลี่ยนจาก 5 เป็น 7

## Q1.2
การเก็บไฟล์หลายเวอร์ชันทำให้ไฟล์ซ้ำและจัดการยาก จึงควรใช้ Git เพื่อจัดการเวอร์ชันของไฟล์

## Q2.1
?? หมายถึงไฟล์ใหม่ที่ Git ยังไม่ติดตาม ส่วน A หมายถึงไฟล์ที่ถูกเพิ่มเข้า Staging Area แล้ว

## Q2.2
git diff ใช้ดูการเปลี่ยนแปลงที่ยังไม่ได้ Stage ส่วน git diff --staged ใช้ดูการเปลี่ยนแปลงที่อยู่ใน Staging Area

## Q2.3
Commit ID เป็นรหัสเฉพาะของแต่ละ Commit ช่วยให้ตรวจสอบประวัติและย้อนกลับไปยังเวอร์ชันที่ต้องการได้

## Q3.1
git restore ใช้ยกเลิกการแก้ไขไฟล์ที่ยังไม่ได้ Commit ส่วน git revert ใช้สร้าง Commit ใหม่เพื่อยกเลิกการเปลี่ยนแปลงที่เคย Commit แล้ว

## Q3.2
git revert จะเก็บประวัติ Commit เดิมไว้ ส่วน git reset --hard สามารถย้อนประวัติและลบการเปลี่ยนแปลงได้

## Q4.1
Fast-forward คือการรวม Branch เมื่อ Branch หลักไม่มีการเปลี่ยนแปลงแยกออกไป ส่วน 3-way merge คือการรวม Branch ที่มีการเปลี่ยนแปลงทั้งสองฝั่ง

## Q4.2
Merge Conflict เกิดจากไฟล์เดียวกันถูกแก้ไขในส่วนที่ขัดแย้งกัน Git จึงไม่สามารถเลือกให้เองได้ ต้องแก้ไขด้วยตนเอง

## Q4.3
CI ช่วยตรวจสอบและทดสอบโค้ดก่อนรวมเข้ากับ Branch หลัก ส่วน CD ช่วยนำโค้ดที่ผ่านการทดสอบไปใช้งาน

## Q5.1
Git ปฏิเสธการ Push เพราะบน GitHub มี Commit ใหม่ที่เครื่องเรายังไม่มี จึงต้อง Pull เพื่อรวมการเปลี่ยนแปลงก่อน Push อีกครั้ง

## Q5.2
การ Clone จะคัดลอก Repository และประวัติ Commit มาไว้ในเครื่อง สามารถ Commit ขณะออฟไลน์ได้ แต่ไม่สามารถ Push หรือ Pull ได้จนกว่าจะเชื่อมต่ออินเทอร์เน็ต

## Q6.1 ผล git log --oneline --graph --all --decorate
*   b589e35 (HEAD -> main, origin/main, origin/HEAD) Merge branch 'main' of https://github.com/ThirayusChooduang/devops-lab03--36740236002-
|\
| * 8a623b4 feat: เพิ่มฟังก์ชัน power (จากเครื่อง B)
* | bd5ee42 docs: ระบุเวอร์ชันล่าสุดใน README (จากเครื่อง A)
|/
*   fa541d7 (tag: v1.1.0) Merge branch 'fix/title'
|\
| * 94f1858 docs: เปลี่ยนชื่อเป็น Simple Calculator
* | 47a5d69 docs: เปลี่ยนชื่อเป็น Python Calculator
|/
*   43b887e Merge branch 'feature/divide'
|\
| * 46b36da feat: เพิ่มฟังก์ชัน divide
* | b8fad9e docs: เพิ่มชื่อผู้จัดทำ
|/
* e528490 feat: เพิ่มฟังก์ชัน multiply พร้อมเทสต์
* 19c2ff4 Revert "refactor: ปรับปรุง subtract"
* 72d0542 refactor: ปรับปรุง subtract
* b53c259 (tag: v1.0.0) docs: เพิ่มวิธีรันเทสต์ใน README
* b5ae388 test: เพิ่ม unit test และ .gitignore
* c575cfb feat: เพิ่มฟังก์ชัน add และ subtract

## Q6.2
Commit ที่ทำให้เทสต์พังในส่วนที่ 3.3 จะถูกตรวจพบเมื่อมีการ Push โค้ดขึ้น GitHub และ GitHub Actions ทำงานรันทดสอบด้วยคำสั่ง python -m unittest ทีมสามารถรู้ได้ว่าใครเป็นผู้ Commit จากชื่อผู้เขียนและ Commit ID ที่แสดงในประวัติ Commit บน GitHub
