Project Context: PHQ-9 Student Support System
1. ข้อมูลภาพรวม (Project Overview)
ชื่อโปรเจค: ระบบสนับสนุนดูแลช่วยเหลือนักเรียน (PHQ-9 Student Support System)

วัตถุประสงค์: จัดการข้อมูลพื้นฐานนักเรียน ประเมินสุขภาพจิต (PHQ-9), บันทึกการติดตามเคส (Case Log), และจัดทำรายงานผลการดูแลช่วยเหลือนักเรียน

กลุ่มเป้าหมาย: นักจิตวิทยาประจำเขตพื้นที่การศึกษา (เป็นผู้ใช้งานฝั่งเข้าสู่ระบบ/Login เพียงกลุ่มเดียว ไม่มีนักเรียน Login) และนักเรียน/บุคคลทั่วไป (เข้าทำแบบประเมิน PHQ-9 และดู Dashboard สถิติภาพรวมโดยไม่ต้องเข้าสู่ระบบ)

2. สภาพแวดล้อมทางเทคนิค (Target System Information)
ข้อมูลนี้อ้างอิงจากเซิร์ฟเวอร์หลักที่ต้องนำงานไปขึ้น (Production) เพื่อให้ AI เขียนโค้ดที่รองรับเวอร์ชันปัจจุบัน:

OS: Ubuntu 24.04

Web Server: Nginx 1.28.0

Language: PHP 8.4.14 (พร้อม Extension: mysqli, curl, mbstring, pdo_mysql)

Database: MariaDB 10.11.14

Database Management: phpMyAdmin 5.2.3

3. โครงสร้างโครงสร้างพื้นฐาน (Infrastructure & Docker)
โปรเจคนี้พัฒนาผ่าน Docker โดยมีการตั้งค่าดังนี้:

Services:

web: Nginx (Forward PHP requests to app)

app: PHP 8.4-FPM (Workdir: /var/www/html)

db: MariaDB 10.11

phpmyadmin: พอร์ต 8080 สำหรับจัดการฐานข้อมูล

Network Alias: PHP เชื่อมต่อฐานข้อมูลผ่าน Hostname db

4. โครงสร้างฐานข้อมูล (Database Schema)
อ้างอิงจากไฟล์ schema.sql:

Database Name: sesa_db

Table สำคัญ:

student_data: ข้อมูลพื้นฐานนักเรียน (PID, ชื่อ, ชั้นเรียน)

add_caselog: บันทึกรายละเอียดการติดตามเคสรายบุคคล

users: ข้อมูลผู้ใช้งานระบบและระดับสิทธิ์

closure_report: รายงานการปิดเคส

Character Set: utf8mb4_unicode_ci (รองรับภาษาไทย)

5. โครงสร้างไฟล์และโฟลเดอร์ (Project Structure)
/app: โค้ดหลักของระบบ (Logic, Config, Core)

/public: ส่วนหน้าเว็บที่เข้าถึงได้จากภายนอก (Web Root)

/nginx: ไฟล์ตั้งค่า Nginx Server Block

/db: ไฟล์ SQL สำหรับ Initial ฐานข้อมูล

/backup: ไฟล์สำรองข้อมูลของโปรเจค

/.agents/skills: ชุด AI Agent Skills ของโปรเจค (57 skills)

AGENTS.md: กฎการทำงานและข้อบังคับของ AI Agent สำหรับโปรเจคนี้

6. ข้อกำหนดการพัฒนา (Development Standards)
Database Access: ใช้ PDO ในการเชื่อมต่อ (ผ่านไฟล์ app/core/Database.php)

Error Handling: ในช่วงพัฒนาต้องแสดง Error ทั้งหมดเพื่อตรวจสอบ Compatibility กับ PHP 8.4

Naming Convention: ชื่อไฟล์และ Class ควรเป็น Case-sensitive ตามมาตรฐาน Linux (Docker)

7. สภาพแวดล้อมการทำงานและการซิงค์ (Workflow & Sync Environment)
Source of Truth: ใช้ GitHub repository `Aathis99/phq` เป็นศูนย์กลางให้โครงสร้างไฟล์ตรงกันทั้งบน Git, โฟลเดอร์ทำงานบนเครื่อง Windows (ไดรฟ์ `D:\`), และเซิร์ฟเวอร์จริง (เชื่อมต่อผ่าน VS Code Remote-SSH และ WinSCP)

ข้อจำกัดของ Remote AI Agent: การสนทนาบน Remote Cloud Agent รันอยู่บน Linux VM แยกจากเครื่องผู้ใช้ จึงไม่สามารถเข้าถึงไดรฟ์ `D:\`, WinSCP หรือ VS Code Remote-SSH บนเครื่องผู้ใช้โดยตรงได้ การรับส่งไฟล์ให้ทำผ่าน GitHub (`commit`/`push`/`pull`) และหากต้องตรวจสอบสถานะเซิร์ฟเวอร์ให้ส่งคำสั่งให้ผู้ใช้รันฝั่งเครื่อง/SSH

AI Agent Skills ที่ติดตั้งในโปรเจค (`.agents/skills/` และติดตั้งส่วนกลางใน Antigravity):
- `multica-ai/andrej-karpathy-skills` (1 skill): `karpathy-guidelines`
- `mattpocock/skills` (27 skills จาก `plugin.json`): Engineering 20 ตัว + Productivity 7 ตัว
- `obra/superpowers` (15 skills): กระบวนการวางแผน, debugging, TDD, review และ verification
- `DietrichGebert/ponytail` (7 skills): `ponytail` และชุดคำสั่ง review/audit
- `nextlevelbuilder/ui-ux-pro-max-skill` (7 skills): `ui-ux-pro-max`, `ui-styling`, `design`, `design-system`, `brand`, `banner-design`, `slides`

8. กฎความปลอดภัยของโค้ดสำหรับ AI Agent (Agent Guardrails)
อ้างอิงกฎหลักจาก `AGENTS.md`:
- ห้ามแตะต้องหรือแก้ไข Code Logic ของระบบ (`app/`, `public/`, `nginx/`, `db/`, `schema.sql`, `Dockerfile`, `docker-compose.yml`) จนกว่าผู้ใช้จะสั่งให้แก้ไขโดยตรง
- หากเป็นงานตรวจสอบ วิเคราะห์ วางแผน จัดการเอกสาร หรือจัดการสกิล ให้ทำงานแบบ Read-only ต่อโค้ดระบบ และเสนอแนวทางก่อนลงมือแก้โค้ดทุกครั้ง