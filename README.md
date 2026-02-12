# 🎮 E-Sport Tournament Registration System

ระบบลงทะเบียนแข่งขัน E-Sport แบบครบวงจร พร้อมระบบ Authentication, อัพโหลดเอกสาร และ QR Code

## ✨ Features

- 🎯 **5 เกมแข่งขัน**: ROV, Free Fire, SF6, Tekken, eFootball
- 🔐 **ระบบ Login/Register**: ใช้ Firebase Authentication
- 📋 **ลงทะเบียนทีม**: กรอกข้อมูลนักกีฬา พร้อมระบุตำแหน่ง
- 📄 **อัพโหลดเอกสาร**: สำเนาบัตรประชาชน และใบอนุญาตผู้ปกครอง
- 🔒 **ระบบล็อค**: เมื่อปิดรับสมัคร แก้ไขไม่ได้
- 📱 **QR Code**: สำหรับลงทะเบียนวันแข่งขัน
- 🎨 **UI สวยงาม**: โทนสีส้ม-ดำ แบบสปอร์ตและโมเดิร์น

## 📦 Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Database**: Firebase Firestore
- **Storage**: Firebase Storage
- **Auth**: Firebase Authentication
- **Deployment**: Vercel

## 🚀 Setup Instructions

### 1. Clone Repository

\`\`\`bash
git clone <your-repo-url>
cd esport-registration
\`\`\`

### 2. Install Dependencies

\`\`\`bash
npm install
\`\`\`

### 3. Firebase Setup

1. ไปที่ [Firebase Console](https://console.firebase.google.com/)
2. สร้างโปรเจคใหม่
3. เปิดใช้งาน:
   - **Authentication** → Email/Password
   - **Firestore Database** → เริ่มต้นในโหมด Test
   - **Storage** → เริ่มต้นในโหมด Test

4. ไปที่ Project Settings → General → Your apps
5. เพิ่ม Web App และคัดลอก Firebase Config

### 4. Environment Variables

สร้างไฟล์ \`.env.local\`:

\`\`\`bash
cp .env.local.example .env.local
\`\`\`

แก้ไขไฟล์ \`.env.local\` และใส่ค่าจาก Firebase Config:

\`\`\`env
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
NEXT_PUBLIC_REGISTRATION_OPEN=true
\`\`\`

### 5. Firestore Security Rules

ไปที่ Firebase Console → Firestore Database → Rules และใส่:

\`\`\`javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /registrations/{document} {
      allow read: if request.auth != null;
      allow write: if request.auth != null 
        && request.auth.uid == resource.data.userId
        && resource.data.isLocked == false;
      allow create: if request.auth != null;
    }
  }
}
\`\`\`

### 6. Storage Security Rules

ไปที่ Firebase Console → Storage → Rules และใส่:

\`\`\`javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /documents/{userId}/{allPaths=**} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
\`\`\`

### 7. Run Development Server

\`\`\`bash
npm run dev
\`\`\`

เปิดเบราว์เซอร์ที่ [http://localhost:3000](http://localhost:3000)

## 🌐 Deploy to Vercel

### Method 1: Via GitHub

1. Push โค้ดขึ้น GitHub
2. ไปที่ [Vercel Dashboard](https://vercel.com)
3. คลิก "Import Project"
4. เลือก Repository
5. เพิ่ม Environment Variables (จาก .env.local)
6. คลิก "Deploy"

### Method 2: Via Vercel CLI

\`\`\`bash
npm i -g vercel
vercel login
vercel
\`\`\`

ตั้งค่า Environment Variables:

\`\`\`bash
vercel env add NEXT_PUBLIC_FIREBASE_API_KEY
vercel env add NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN
# ... เพิ่มตัวแปรอื่นๆ
\`\`\`

## 📋 Usage

### การลงทะเบียนทีม (ROV)

1. **สร้างบัญชี/เข้าสู่ระบบ**
2. **เลือกเกม ROV**
3. **กรอกข้อมูลทีม**:
   - ชื่อทีม (บังคับ)
   - นักกีฬาหลัก 5 คน (บังคับ) - ต้องกรอกชื่อและอัพโหลดสำเนาบัตรประชาชน
   - ตัวสำรอง 2 คน (ไม่บังคับ)
   - ผู้จัดการทีม (ไม่บังคับ)
   - หัวหน้าทีม (ไม่บังคับ)
   - โค้ช (ไม่บังคับ)
4. **อัพโหลดเอกสาร**:
   - สำเนาบัตรประชาชน (ทุกคน - บังคับ)
   - ใบขออนุญาตผู้ปกครอง (ถ้าอายุต่ำกว่า 18 ปี)
5. **บันทึกข้อมูล**
6. **ได้รับ QR Code** สำหรับลงทะเบียนวันแข่ง

### การจัดการทีม

- ดูข้อมูลทีมทั้งหมดใน Dashboard
- แก้ไขข้อมูลได้ (ถ้ายังไม่ถูกล็อค)
- ดาวน์โหลด QR Code

### การปิดรับสมัคร

แก้ไข \`.env.local\`:

\`\`\`env
NEXT_PUBLIC_REGISTRATION_OPEN=false
\`\`\`

หรือสำหรับ Production บน Vercel:
1. ไปที่ Project Settings → Environment Variables
2. แก้ไข \`NEXT_PUBLIC_REGISTRATION_OPEN\` เป็น \`false\`
3. Redeploy

## 🎮 Game Configurations

| เกม | ผู้เล่นหลัก | ตัวสำรอง | แพลตฟอร์ม |
|-----|------------|----------|-----------|
| ROV | 5 | 2 | Mobile |
| Free Fire | 4 | 0 | Mobile |
| SF6 | 1 | 0 | PS5 |
| Tekken | 1 | 0 | PS5 |
| eFootball | 1 | 0 | Mobile |

## 🎨 Design System

- **Primary Color**: Orange (#FF6B00)
- **Secondary Color**: Dark (#1A1A1A)
- **Fonts**: 
  - Display: Chakra Petch
  - Body: Sarabun
- **Animations**: Glow effects, Slide-in, Hover transitions

## 📱 Responsive Design

- ✅ Mobile (320px+)
- ✅ Tablet (768px+)
- ✅ Desktop (1024px+)

## 🔧 Troubleshooting

### Firebase Connection Error
- ตรวจสอบ Environment Variables
- ตรวจสอบ Firebase Config

### Upload Error
- ตรวจสอบ Storage Rules
- ตรวจสอบขนาดไฟล์ (ควรไม่เกิน 5MB)

### Authentication Error
- ตรวจสอบว่าเปิด Email/Password Authentication
- Clear cookies และ try again

## 📄 License

MIT License

## 👨‍💻 Support

หากมีปัญหาหรือข้อสงสัย:
1. เช็ค Firebase Console logs
2. เช็ค Browser Console
3. เช็ค Vercel deployment logs

---

Made with ❤️ for E-Sport Community
