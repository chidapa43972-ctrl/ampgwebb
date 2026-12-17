# คู่มือ Deploy ALMONDPROGRESS ไป Vercel (ฟรี)

## สถาปัตยกรรมที่ใช้
- Frontend: React + TypeScript + Vite บน Vercel
- Authentication: Firebase Authentication (Google Sign-In)
- Database: Firebase Cloud Firestore (ใช้โปรเจกต์และข้อมูลเดิม)
- รูปภาพเริ่มต้น: เก็บใน `public/seed-images` และถูก build ไปกับเว็บไซต์

> โปรเจกต์นี้มีระบบ Admin ที่เชื่อม Firebase Firestore อยู่แล้ว จึงคง Firebase ไว้เพื่อไม่ต้องย้ายข้อมูลเดิมไปฐานข้อมูลใหม่ในขั้นตอนนี้ ไม่จำเป็นต้องกรอก Supabase keys สำหรับการ Deploy เส้นทางนี้

## 1. สร้าง GitHub repository
1. สมัคร/เข้าสู่ระบบที่ https://github.com
2. กด New repository
3. ตั้งชื่อ `almondprogress-fanbase`
4. เลือก Private หรือ Public ตามต้องการ
5. อย่าเพิ่ม README, .gitignore หรือ License ซ้ำ เพราะโปรเจกต์มีไฟล์เหล่านี้แล้ว
6. อัปโหลดโฟลเดอร์โปรเจกต์นี้ขึ้น repository (แตก ZIP ก่อน ไม่ใช่อัปโหลด ZIP เป็นไฟล์เดียว)

## 2. Import เข้า Vercel
1. สมัคร/เข้าสู่ระบบ https://vercel.com ด้วย GitHub
2. กด Add New → Project
3. เลือก repository `almondprogress-fanbase` แล้วกด Import
4. ตรวจสอบค่า:
   - Framework Preset: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`
5. กด Deploy

ไฟล์ `vercel.json` ในโปรเจกต์ตั้งค่า build, output และ SPA rewrite ไว้ให้แล้ว เพื่อให้ URL อย่าง `/en/profile` และ `/th/schedule` เปิดตรงได้หลัง refresh

## 3. ตั้งค่า Firebase Authentication สำหรับ URL ใหม่
หลัง Deploy สำเร็จ Vercel จะแสดง URL เช่น `almondprogress-fanbase.vercel.app`
1. เปิด https://console.firebase.google.com/ และเลือกโปรเจกต์ `sharp-photon-d6t0w`
2. ไปที่ Authentication → Settings → Authorized domains
3. เพิ่ม hostname ที่ Vercel สร้างให้ (ไม่ต้องใส่ `https://` หรือ path)
4. ไปที่ Authentication → Sign-in method และตรวจสอบว่า Google provider เปิดใช้งานอยู่
5. ถ้ามีการตั้งค่า OAuth consent / Authorized domains เพิ่มเติม ให้ตรวจสอบโดเมนที่เกี่ยวข้องด้วย

## 4. ตรวจสอบ Firestore
1. ใน Firebase Console เปิด Firestore Database
2. ตรวจสอบว่ามี database ID ตามที่โปรเจกต์กำหนด: `ai-studio-almondprogressof-8e2ae8b8-709c-4288-8468-1430a82973f8`
3. ตรวจสอบว่า Firestore Security Rules ที่ใช้จริงตรงกับไฟล์ `firestore.rules` ใน repository
4. ห้ามตั้ง rules เป็น public read/write (`allow read, write: if true`)
5. ระบบ Admin อนุญาตบัญชีที่ยืนยันอีเมลแล้วและตรงกับอีเมล bootstrap ที่ระบุในโค้ด หรือ UID ที่มี role `admin` ใน collection `admins`

## 5. ทดสอบหลัง Deploy
- เปิด `/en` และ `/th`
- เปิด URL ย่อยโดยตรง เช่น `/en/profile`, `/th/schedule`, `/en/fan-meeting` แล้ว refresh
- ตรวจสอบรูปภาพจาก `public/seed-images`
- เปิด `/en/admin` หรือ `/th/admin` แล้วทดสอบ Google Sign-In ด้วยบัญชีผู้ดูแลที่ได้รับอนุญาต
- ทดลองแก้ไขข้อมูลทดสอบ 1 รายการ กดบันทึก แล้ว refresh หน้าเว็บเพื่อยืนยันว่าข้อมูลอยู่ใน Firestore จริง
- อย่าทดลองกด “กู้คืนข้อมูลต้นฉบับ” บนข้อมูลจริง เพราะเป็นการเขียนชุดข้อมูลตั้งต้นทับข้อมูลใน CMS

## ข้อควรทราบ
- Vercel Hobby เป็นแผนฟรีสำหรับการใช้งานส่วนบุคคล/ไม่ใช่เชิงพาณิชย์ตามข้อกำหนดของ Vercel และมีโควตาการใช้งาน
- Firebase มีโควตาฟรีตามผลิตภัณฑ์และการตั้งค่าบัญชี หากเกินโควตาอาจต้องหยุดใช้หรืออัปเกรด ควรตรวจสอบ Billing และ Usage ใน Firebase Console
- ไฟล์นี้ไม่มี service-account key หรือ secret ฝังไว้ และไม่ควรนำ secret ดังกล่าวไปใส่ใน frontend หรือ GitHub
- อย่าลบโปรเจกต์ Firebase เดิม เพราะ Firestore เดิมเป็นฐานข้อมูลของระบบ Admin
