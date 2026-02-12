# 🚀 คู่มือการ Deploy ไป Vercel แบบละเอียด

## ขั้นตอนที่ 1: เตรียม Firebase Project

### 1.1 สร้าง Firebase Project
1. ไปที่ https://console.firebase.google.com/
2. คลิก "Add project" หรือ "เพิ่มโปรเจ็กต์"
3. ตั้งชื่อโปรเจ็กต์ เช่น "esport-tournament"
4. ปิด Google Analytics (ถ้าไม่ต้องการ)
5. คลิก "Create project"

### 1.2 เปิดใช้งาน Authentication
1. ในเมนูซ้าย เลือก "Build" → "Authentication"
2. คลิก "Get started"
3. เลือก "Email/Password"
4. เปิด "Email/Password" (ปุ่มแรก)
5. คลิก "Save"

### 1.3 สร้าง Firestore Database
1. ในเมนูซ้าย เลือก "Build" → "Firestore Database"
2. คลิก "Create database"
3. เลือก "Start in test mode"
4. เลือก Location: asia-southeast1 (Singapore)
5. คลิก "Enable"

### 1.4 ตั้งค่า Firestore Rules
ไปที่แท็บ "Rules" และใส่:

\`\`\`javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Registration documents
    match /registrations/{document} {
      // Anyone authenticated can read
      allow read: if request.auth != null;
      
      // Can write only if:
      // - User is authenticated
      // - User owns the document
      // - Document is not locked
      allow write: if request.auth != null 
        && request.auth.uid == resource.data.userId
        && resource.data.isLocked == false;
      
      // Can create if authenticated
      allow create: if request.auth != null;
    }
  }
}
\`\`\`

คลิก "Publish"

### 1.5 เปิดใช้งาน Storage
1. ในเมนูซ้าย เลือก "Build" → "Storage"
2. คลิก "Get started"
3. เลือก "Start in test mode"
4. เลือก Location เดียวกับ Firestore
5. คลิก "Done"

### 1.6 ตั้งค่า Storage Rules
ไปที่แท็บ "Rules" และใส่:

\`\`\`javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /documents/{userId}/{allPaths=**} {
      // Users can read their own documents
      allow read: if request.auth != null;
      
      // Users can upload to their own folder
      allow write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
\`\`\`

คลิก "Publish"

### 1.7 รับ Firebase Config
1. ไปที่ Project Settings (ไอคอนเฟือง)
2. เลื่อนลงไปที่ "Your apps"
3. คลิก "Web" icon (</>)
4. ตั้งชื่อ App เช่น "E-Sport Web"
5. ไม่ต้องติ๊ก "Firebase Hosting"
6. คลิก "Register app"
7. คัดลอกค่าใน \`firebaseConfig\`:

\`\`\`javascript
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
\`\`\`

เก็บค่าเหล่านี้ไว้

---

## ขั้นตอนที่ 2: เตรียม GitHub Repository

### 2.1 สร้าง GitHub Repository
1. ไปที่ https://github.com/new
2. ตั้งชื่อ repository เช่น "esport-registration"
3. เลือก "Public" หรือ "Private"
4. **ไม่ต้อง** เติม README, .gitignore (มีอยู่แล้ว)
5. คลิก "Create repository"

### 2.2 Push Code ขึ้น GitHub

เปิด Terminal/Command Prompt ในโฟลเดอร์โปรเจค:

\`\`\`bash
# Initialize git (ถ้ายังไม่ได้ทำ)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: E-Sport Registration System"

# Add remote (แทนที่ YOUR_USERNAME และ YOUR_REPO)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Push
git branch -M main
git push -u origin main
\`\`\`

---

## ขั้นตอนที่ 3: Deploy ไป Vercel

### 3.1 สร้างบัญชี Vercel
1. ไปที่ https://vercel.com/signup
2. เลือก "Continue with GitHub"
3. Authorize Vercel เข้าถึง GitHub

### 3.2 Import Project
1. หลังจาก Login แล้ว คลิก "Add New..." → "Project"
2. เลือก Repository ที่สร้างไว้
3. คลิก "Import"

### 3.3 Configure Project
1. **Framework Preset**: Next.js (ควรเลือกอัตโนมัติ)
2. **Root Directory**: ./ (ค่า default)
3. **Build Command**: npm run build (ค่า default)
4. **Output Directory**: .next (ค่า default)

### 3.4 เพิ่ม Environment Variables
ในหน้า Configure Project คลิก "Environment Variables"

เพิ่มตัวแปรทั้งหมดจาก Firebase Config:

| Name | Value |
|------|-------|
| \`NEXT_PUBLIC_FIREBASE_API_KEY\` | (จาก apiKey) |
| \`NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN\` | (จาก authDomain) |
| \`NEXT_PUBLIC_FIREBASE_PROJECT_ID\` | (จาก projectId) |
| \`NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET\` | (จาก storageBucket) |
| \`NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID\` | (จาก messagingSenderId) |
| \`NEXT_PUBLIC_FIREBASE_APP_ID\` | (จาก appId) |
| \`NEXT_PUBLIC_REGISTRATION_OPEN\` | \`true\` |

**สำคัญ**: กด "Add" ทุกครั้งที่เพิ่มตัวแปรแต่ละตัว

### 3.5 Deploy
1. ตรวจสอบ Environment Variables ให้ครบ
2. คลิก "Deploy"
3. รอประมาณ 1-3 นาที

---

## ขั้นตอนที่ 4: ตรวจสอบและทดสอบ

### 4.1 เข้าเว็บไซต์
1. หลัง Deploy สำเร็จ Vercel จะให้ URL เช่น:
   - \`https://your-project.vercel.app\`
2. คลิกเข้าไป

### 4.2 ทดสอบระบบ
1. **ทดสอบสร้างบัญชี**:
   - คลิก "สร้างบัญชีใหม่"
   - กรอกอีเมลและรหัสผ่าน
   - ตรวจสอบว่าสร้างสำเร็จ

2. **ทดสอบลงทะเบียนทีม**:
   - เลือกเกม เช่น ROV
   - กรอกชื่อทีมและข้อมูลนักกีฬา 5 คน
   - ทดสอบอัพโหลดไฟล์
   - บันทึก

3. **ทดสอบ QR Code**:
   - ตรวจสอบว่ามี QR Code แสดง
   - ลองดาวน์โหลด

### 4.3 ถ้ามีปัญหา
ตรวจสอบ:
1. **Vercel Deployment Logs**: ดูว่า build ผ่านไหม
2. **Browser Console** (F12): ดู error
3. **Firebase Console**: ดูว่ามีข้อมูลเข้าไปไหม

---

## การอัพเดทโค้ด

### ถ้าแก้ไขโค้ดและต้องการ deploy ใหม่:

\`\`\`bash
git add .
git commit -m "คำอธิบายการแก้ไข"
git push
\`\`\`

Vercel จะ auto-deploy ให้อัตโนมัติ!

---

## การปิดรับสมัคร

### วิธีที่ 1: ผ่าน Vercel Dashboard
1. ไปที่ Project Settings → Environment Variables
2. แก้ไข \`NEXT_PUBLIC_REGISTRATION_OPEN\` เป็น \`false\`
3. Redeploy (ไปที่ Deployments → คลิก ... → Redeploy)

### วิธีที่ 2: ผ่านโค้ด
1. แก้ไข \`.env.local\`:
   \`\`\`
   NEXT_PUBLIC_REGISTRATION_OPEN=false
   \`\`\`
2. Push ขึ้น GitHub:
   \`\`\`bash
   git add .
   git commit -m "Close registration"
   git push
   \`\`\`

---

## Custom Domain (ถ้าต้องการ)

1. ซื้อโดเมนจาก Namecheap, GoDaddy, etc.
2. ไปที่ Vercel → Project Settings → Domains
3. เพิ่มโดเมน
4. ตั้งค่า DNS ตามที่ Vercel บอก

---

## 💡 Tips

- ใช้ Incognito Mode ในการทดสอบ (ไม่มี cache)
- เช็ค Vercel Dashboard เป็นประจำ
- Backup Firebase data เป็นระยะ
- ตั้ง Budget Alerts ใน Firebase (ป้องกันค่าใช้จ่ายเกิน)

---

## 🆘 Troubleshooting

### Error: "Firebase configuration error"
→ ตรวจสอบ Environment Variables ใน Vercel

### Error: "Permission denied"
→ ตรวจสอบ Firestore/Storage Rules

### ไม่มี QR Code แสดง
→ ตรวจสอบว่าบันทึกข้อมูลสำเร็จ และ reload หน้า

### อัพโหลดไฟล์ไม่ได้
→ ตรวจสอบ Storage Rules และขนาดไฟล์

---

**เรียบร้อย! 🎉**

ระบบพร้อมใช้งานแล้ว ให้นักกีฬาเข้ามาลงทะเบียนได้เลย!
