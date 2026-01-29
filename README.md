# SWEDUT - HR Management App - Flutter & Firebase

แอปพลิเคชันบริหารจัดการพนักงานที่พัฒนาด้วย Flutter และ Firebase

## ✨ ฟีเจอร์หลัก

### 👤 ระบบผู้ใช้
- สมัครสมาชิก / เข้าสู่ระบบด้วย Email & Password
- แยกบทบาทผู้ใช้: Admin / HR, Manager, Employee
- แก้ไขโปรไฟล์พนักงาน

### ⏰ ระบบลงเวลา (Attendance)
- เช็กอิน / เช็กเอาต์ผ่านมือถือ
- บันทึกวัน เวลา และสถานะ (ตรงเวลา / สาย)
- บันทึกพิกัด GPS และรูปถ่าย

### 📝 ระบบลางาน
- ขอลางาน (ลาป่วย / ลากิจ / ลาพักร้อน)
- แนบเอกสารประกอบ
- ระบบอนุมัติ (Manager / HR)
- ดูประวัติการลา

### 📅 ตารางงาน / กะงาน
- กำหนดเวลาทำงานรายวัน / รายสัปดาห์
- มองเห็นตารางงานของตัวเอง
- Admin จัดการกะได้

### 📊 รายงาน
- รายงานการเข้างานรายเดือน
- สรุปวันลา
- Export เป็น PDF / CSV

## 🚀 เริ่มใช้งาน

### ข้อกำหนดเบื้องต้น

1. **ติดตั้ง Flutter**
   ```bash
   # ดาวน์โหลดและติดตั้ง Flutter จาก
   # https://flutter.dev/docs/get-started/install
   ```

2. **ติดตั้ง Firebase CLI**
   ```bash
   npm install -g firebase-tools
   ```

3. **สร้างโปรเจค Firebase**
   - เข้า [Firebase Console](https://console.firebase.google.com/)
   - สร้างโปรเจคใหม่
   - เปิดใช้งาน Authentication และ Firestore

### การติดตั้งและรันโปรเจค

1. **โคลนหรือดาวน์โหลดโปรเจค**
   ```bash
   cd path/to/your/projects
   # โปรเจคอยู่ที่ SWEDUT-Flutter
   ```

2. **ติดตั้ง Dependencies**
   ```bash
   flutter pub get
   ```

3. **กำหนดค่า Firebase**
   ```bash
   # ติดตั้ง FlutterFire CLI
   dart pub global activate flutterfire_cli

   # กำหนดค่า Firebase
   flutterfire configure --project swedut-hr
   ```

4. **อัพเดท Firebase Configuration**
   - แทนที่ค่าใน `lib/firebase_options.dart` ด้วยข้อมูลจาก Firebase Console

5. **รันแอป**
   ```bash
   flutter run
   ```

## 📱 บัญชีทดสอบ

| บทบาท | อีเมล | รหัสผ่าน |
|--------|--------|----------|
| Admin | admin@swedut.com | admin123 |
| Manager | manager@swedut.com | manager123 |
| Employee | employee@swedut.com | employee123 |

## 🏗️ โครงสร้างโปรเจค

```
SWEDUT-Flutter/
├── lib/
│   ├── main.dart                 # จุดเริ่มต้นของแอป
│   ├── firebase_options.dart     # การกำหนดค่า Firebase
│   ├── models/                   # Data Models
│   │   ├── user_model.dart
│   │   ├── attendance_model.dart
│   │   ├── leave_model.dart
│   │   └── schedule_model.dart
│   ├── services/                 # Business Logic Services
│   │   ├── auth_service.dart
│   │   └── firestore_service.dart
│   ├── screens/                  # UI Screens
│   │   ├── auth/
│   │   │   ├── login_screen.dart
│   │   │   └── register_screen.dart
│   │   └── main/
│   │       ├── admin/
│   │       ├── manager/
│   │       └── employee/
│   ├── utils/                    # Utilities
│   └── widgets/                  # Reusable Widgets
├── pubspec.yaml                  # Dependencies และ config
└── README.md                     # คำแนะนำการใช้งาน
```

## 🛠️ เทคโนโลยีที่ใช้

- **Flutter** - UI Framework
- **Dart** - Programming Language
- **Firebase Authentication** - User Authentication
- **Cloud Firestore** - Database
- **Firebase Storage** - File Storage
- **Provider** - State Management

## 📋 สถานะการพัฒนา

- ✅ ตั้งค่าโปรเจค Flutter
- ✅ กำหนดค่า Firebase
- ✅ สร้างระบบ Authentication
- ✅ สร้าง Data Models
- ✅ สร้าง UI พื้นฐานสำหรับทุกบทบาท
- 🔄 ระบบลงเวลา (Attendance)
- 🔄 ระบบลางาน
- 🔄 ระบบตารางงาน
- 🔄 ระบบรายงาน

## 🤝 การมีส่วนร่วม

1. Fork โปรเจค
2. สร้าง Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit การเปลี่ยนแปลง (`git commit -m 'Add some AmazingFeature'`)
4. Push ไป Branch (`git push origin feature/AmazingFeature`)
5. เปิด Pull Request

## 📄 ใบอนุญาต

โปรเจคนี้ใช้ใบอนุญาต MIT - ดูไฟล์ [LICENSE](LICENSE) สำหรับรายละเอียด

## 📞 ติดต่อ

หากมีคำถามหรือปัญหา สามารถติดต่อได้ที่:
- Email: your-email@example.com
- GitHub Issues: [สร้าง Issue ใหม่](https://github.com/your-username/hr-management-app/issues)

---

พัฒนาโดย Flutter & Firebase ❤️