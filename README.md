# Restaurant Review Website

## รายละเอียดโปรเจค
โปรเจคนี้เป็นเว็บแอปพลิเคชันนำเสนอข้อมูลเกี่ยวกับ React Hooks โดยใช้ React.js ของร้านอาหาร พัฒนาในรูปแบบ Single Page Application (SPA) เพื่อให้ผู้ใช้สามารถเรียนรู้การใช้งาน Hooks ได้อย่างเข้าใจง่ายและโต้ตอบได้แบบเรียลไทม์

## เทคโนโลยีที่ใช้
- Frontend: React 18 + Vite
- Backend: Node.js + Express
- Database: JSON File Storage

## Features ที่ทำได้
### Required Features (70 คะแนน)
- [x] แสดงรายการร้านอาหาร
- [x] ค้นหาร้าน
- [x] กรองตามหมวด/rating/ราคา
- [x] ดูรายละเอียดร้าน
- [x] เพิ่มรีวิว
- [x] Validation
- [x] อัพเดท rating อัตโนมัติ

### Bonus Features (ถ้ามี)
- [ ] Sort restaurants
- [ ] Responsive design
- [ ] Animations

## วิธีติดตั้งและรัน

### Backend
\`\`\`bash
cd backend
npm install
cp .env.example .env
npm run dev
\`\`\`

### Frontend
\`\`\`bash
cd frontend
npm install
npm run dev
\`\`\`

## API Endpoints
- GET `/api/restaurants` - ดึงรายการร้านทั้งหมด
- GET `/api/restaurants/:id` - ดึงร้านตาม ID
- POST `/api/reviews` - เพิ่มรีวิว
- GET `/api/stats` - ดึงสถิติ

## Screenshots
### หน้าแรก
![Home](screenshots/image-1.png)

### รายละเอียดร้าน
![Detail](screenshots/image-2.png)

### ฟอร์มรีวิว
![Review](screenshots/image-3.png)

![Review](screenshots/image-4.png)

## ผู้พัฒนา
- พิชิรกร ชาติปิระ
- 67543210004-7

## License
MIT License