# 🔌 DummyJSON - E-Commerce API Automated Testing (Postman)

โปรเจกต์ทดสอบ REST API ระบบ E-Commerce ([DummyJSON](https://dummyjson.com/)) ด้วย **Postman** พร้อมสคริปต์ตรวจสอบผลลัพธ์อัตโนมัติ (Automated Assertions) ทั้งฝั่ง Positive และ Negative Test Cases

## 🛠️ Tech Stack
- **Tool:** Postman
- **Scripting:** JavaScript (Postman Sandbox / Chai Assertion Library)
- **API Standard:** RESTful API (JSON)

## 📋 Test Coverage (4 Endpoints / 9 Assertions)
- **TC_API_001 (`GET /products`):** ตรวจสอบสถานะ `200 OK`, โครงสร้าง Array ของรายการสินค้า และเวลาตอบสนอง (`< 2000ms`)
- **TC_API_002 (`GET /products/99999`):** Negative Test ตรวจสอบสถานะ `404 Not Found` และข้อความแจ้งเตือนเมื่อไม่พบสินค้า
- **TC_API_003 (`POST /products/add`):** ตรวจสอบการสร้างสินค้าใหม่, สถานะ `201 Created`, ความถูกต้องของชื่อสินค้าและ ID ที่ระบบสร้างให้
- **TC_API_004 (`POST /auth/login`):** ตรวจสอบการเข้าสู่ระบบ, สถานะ `200 OK` และการได้รับ `accessToken` กลับมาอย่างถูกต้อง

## 🚀 How to Run
1. ดาวน์โหลดไฟล์ `.json` จาก Repository นี้
2. เปิดโปรแกรม **Postman** > กด **Import** > เลือกไฟล์ `.json` ที่ดาวน์โหลดมา
3. คลิกขวาที่ Collection > เลือก **Run** เพื่อรันทดสอบทั้งหมดผ่าน Collection Runner
