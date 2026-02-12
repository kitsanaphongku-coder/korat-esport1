# ⚡ Quick Start Guide

## สำหรับ Developer

### 1. Clone & Install
\`\`\`bash
git clone <your-repo>
cd esport-registration
npm install
\`\`\`

### 2. Setup Firebase
1. สร้าง Firebase Project
2. เปิด Authentication (Email/Password)
3. เปิด Firestore Database
4. เปิด Storage
5. Copy Firebase Config

### 3. Environment Variables
\`\`\`bash
cp .env.local.example .env.local
# แก้ไข .env.local ใส่ Firebase Config
\`\`\`

### 4. Run
\`\`\`bash
npm run dev
\`\`\`

### 5. Deploy to Vercel
\`\`\`bash
git push
# Auto deploy! 🚀
\`\`\`

---

## สำหรับ Admin

### ปิดรับสมัคร
ใน Vercel → Project Settings → Environment Variables:
- แก้ \`NEXT_PUBLIC_REGISTRATION_OPEN\` = \`false\`
- Redeploy

### ดูข้อมูลทีมที่ลงทะเบียน
ใน Firebase Console → Firestore Database → registrations

### ล็อคทีม (ไม่ให้แก้ไข)
ใน Firestore → registrations → เลือกทีม → \`isLocked\` = \`true\`

---

## สำหรับผู้ใช้งาน

### ลงทะเบียนทีม (ROV)
1. สร้างบัญชี/Login
2. เลือก ROV
3. กรอก:
   - ชื่อทีม ✅
   - นักกีฬา 5 คน (ชื่อ + บัตรประชาชน) ✅
   - ตัวสำรอง 2 คน (optional)
   - ผู้จัดการ/หัวหน้า/โค้ช (optional)
4. บันทึก → รับ QR Code

### เก็บ QR Code
- ดาวน์โหลดจาก Dashboard
- นำไปใช้วันแข่งขัน

---

## 📊 ข้อมูลเกม

| เกม | ผู้เล่นหลัก | สำรอง | แพลตฟอร์ม |
|-----|------------|-------|-----------|
| ROV | 5 (✅) | 2 | Mobile |
| Free Fire | 4 (✅) | - | Mobile |
| SF6 | 1 (✅) | - | PS5 |
| Tekken | 1 (✅) | - | PS5 |
| eFootball | 1 (✅) | - | Mobile |

✅ = บังคับ

---

## 🎨 Color Scheme
- Primary: \`#FF6B00\` (Orange)
- Dark: \`#1A1A1A\`
- Accent: \`#CC5500\`

---

ดูรายละเอียดเพิ่มเติม: [README.md](./README.md) | [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)
