PG HOME — Static HTML for Vercel

วิธี Deploy
1. แตก ZIP แล้วอัปโหลดไฟล์ทั้งหมดภายในโฟลเดอร์ pghome-html-vercel ลงใน GitHub repository (ให้ vercel.json อยู่ระดับบนสุด)
2. เปิด https://vercel.com/new แล้ว Import repository
3. Framework Preset: Other | Root Directory: ./ | Build Command: ว่าง | Output Directory: public | Install Command: ว่าง
4. กด Deploy
5. ตั้งค่าโดเมนจริงใน Project Settings > Domains หากต้องการ

เว็บไซต์ใช้ HTML/CSS/JavaScript เท่านั้น ไม่มี PHP หรือฐานข้อมูล และไม่มีขั้นตอน build
ทุกหน้าที่ให้บริการอยู่ใน public/ โดย URLs หน้ากฎหมายคงเดิมผ่าน cleanUrls
แก้ข้อมูลติดต่อได้ใน public/*.html (ส่วนหัวและท้ายเว็บไซต์ปรากฏแยกกันในทุกหน้า)
รูปภาพจาก CDN ภายนอกและ Google Fonts/Tailwind CDN ยังคงใช้ลิงก์เดิม
แบบฟอร์มติดต่อเปิด WhatsApp ตามเดิม ไม่ได้บันทึกข้อมูลในเซิร์ฟเวอร์
