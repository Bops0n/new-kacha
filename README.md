# 🛍️ Kacha Home (E-Commerce Platform)

**Kacha Home** คือเว็บแอปพลิเคชัน E-Commerce ครบวงจรที่พัฒนาด้วย Next.js (App Router) มาพร้อมกับระบบจัดการสินค้า ตะกร้าสินค้า และระบบหลังบ้าน (Admin Dashboard) สำหรับบริหารจัดการออเดอร์และรายงานยอดขาย เน้นประสิทธิภาพและความสวยงามด้วย DaisyUI และ TailwindCSS

## 🚀 เทคโนโลยีที่ใช้ (Tech Stack)

![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![DaisyUI](https://img.shields.io/badge/DaisyUI-5A0EF8?style=for-the-badge&logo=daisyui&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![NextAuth](https://img.shields.io/badge/NextAuth.js-black?style=for-the-badge&logo=next.js&logoColor=white)

* **Backend Logic:** Next.js Route Handlers (`/api`)
* **Database Driver:** `pg` (node-postgres)
* **Fonts:** Sarabun (Google Fonts)
* **Icons:** Lucide React
* **Styling:** TailwindCSS + DaisyUI

## ✨ ฟีเจอร์หลัก (Key Features)

### 👤 ส่วนสำหรับลูกค้า (Customer)
* **Product Browsing:** เลือกชมสินค้าตามหมวดหมู่และรายการสินค้าแนะนำ
* **Shopping Cart:** ระบบตะกร้าสินค้า
* **Authentication:** สมัครสมาชิกและเข้าสู่ระบบผ่าน NextAuth
* **User Profile:** จัดการข้อมูลส่วนตัวและที่อยู่สำหรับจัดส่ง
* **Order History:** ดูประวัติการสั่งซื้อและสถานะพัสดุ
* **Contact:** ช่องทางติดต่อร้านค้า

### 🛡️ ส่วนสำหรับผู้ดูแลระบบ (Admin)
* **Dashboard:** หน้าสรุปยอดขาย สินค้าขายดี และออเดอร์ล่าสุดแบบ Real-time
* **Product Management:** ระบบจัดการสินค้า เพิ่ม/ลบ/แก้ไข และจัดการสต็อก (Inventory)
* **Order Management:** จัดการสถานะออเดอร์ (Confirm, Ship, Cancel) และตรวจสอบสลิปโอนเงิน
* **User Management:** ดูแลจัดการข้อมูลผู้ใช้งานในระบบ
* **Reports:** รายงานสรุปยอดขายและสินค้าคงคลัง
* **Settings:** ตั้งค่าเว็บไซต์และจัดการสิทธิ์การเข้าถึง

## 📂 โครงสร้างโปรเจค (Project Structure)

```bash
/
├── init.sql            # SQL Script สำหรับสร้าง Database Structure
├── src/
│   ├── app/
│   │   ├── (main)/             # หน้าเว็บฝั่งลูกค้า (User Interface)
│   │   ├── admin/              # หน้าเว็บฝั่งผู้ดูแลระบบ (Admin Dashboard)
│   │   ├── api/                # Backend API Routes
│   │   │   ├── lib/            # Database Connection (db.ts)
│   │   │   └── ...
│   │   ├── components/         # Shared Components
│   │   ├── context/            # React Context
│   │   ├── hooks/              # Custom Hooks
│   │   ├── providers/          # Providers
│   │   └── utils/              # Helper Functions
│   └── ...
└── ...
```

## 🛠️ การติดตั้งและเริ่มต้นใช้งาน (Getting Started)

เพื่อให้คุณสามารถรันโปรเจคนี้บนเครื่อง local ได้ โปรดทำตามขั้นตอนดังนี้:

### 1. Clone Repository
```bash
git clone [https://github.com/your-username/kacha-home.git](https://github.com/your-username/kacha-home.git)
cd kacha-home
```

### 2. ติดตั้ง Dependencies
```bash
npm install
# หรือ
yarn install
```

### 3. ตั้งค่าฐานข้อมูล (Database Setup)
โปรเจคนี้ใช้ PostgreSQL ในการจัดเก็บข้อมูล กรุณาเตรียม Database ให้พร้อมก่อนเริ่มใช้งาน:

1.  สร้าง Database ใหม่ใน PostgreSQL (เช่นชื่อ `kacha_home_db`)
2.  นำเข้าโครงสร้างตารางจากไฟล์ `init.sql` ที่อยู่ใน Root Folder:
    * **ผ่าน Command Line:**
        ```bash
        psql -h localhost -U <username> -d kacha_home_db -f init.sql
        ```
    * **ผ่าน GUI (pgAdmin/DBeaver):**
        * เปิด Tool ของคุณ เชื่อมต่อ Database
        * เปิด Query Tool และ Load ไฟล์ `init.sql`
        * กด Execute เพื่อสร้างตารางทั้งหมด

### 4. ตั้งค่า Environment Variables (.env)
สร้างไฟล์ `.env` ที่ root folder ของโปรเจค และกำหนดค่าตัวแปรระบบให้ตรงกับ Database ที่สร้างไว้:

```env
# --- Database Configuration (PostgreSQL) ---
DB_HOST=localhost
DB_PORT=5432
DB_USER=your_postgres_user
DB_PASS=your_postgres_password
DB_NAME=kacha_home_db

# --- NextAuth Configuration ---
NEXTAUTH_URL=http://localhost:3000
# สร้างรหัสลับด้วยคำสั่ง: openssl rand -base64 32
NEXTAUTH_SECRET=your_super_secret_random_string

# --- Other Settings ---
# ALLOWED_ORIGINS=...
```

### 5. รันโปรเจค (Development Mode)
```bash
npm run dev
```
เปิด browser แล้วไปที่ [http://localhost:3000](http://localhost:3000)

## 🎨 การปรับแต่ง Theme
โปรเจคนี้ใช้ **DaisyUI** โดยมีการกำหนด Theme หลักไว้ใน `src/app/globals.css`:
* **Primary Color:** `#ffa700` (สีส้มทอง)
* **Font:** Sarabun (กำหนดใน `layout.tsx`)

## 🤝 Contributing
ยินดีต้อนรับทุกการ Contribute! หากคุณพบ Bug หรือต้องการเสนอแนะฟีเจอร์ใหม่ๆ:
1. Fork โปรเจคนี้
2. สร้าง Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit การแก้ไข (`git commit -m 'Add some AmazingFeature'`)
4. Push ไปยัง Branch (`git push origin feature/AmazingFeature`)
5. เปิด Pull Request

## 📄 License

Distributed under the MIT License.

---

<p align="center">
  Developed for Kacha Home E-Commerce Project
</p>
