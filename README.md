# TH Community Token

หน้าเว็บและไฟล์ยืนยันเหรียญ **TH** บน Pi Testnet ของสมาคมเครือข่าย PI เพื่อพัฒนาชุมชนเศรษฐกิจไทย

## โครงสร้างไฟล์

```
.
├── index.html            # หน้าแนะนำเหรียญและสมาคม
├── logo.png              # โลโก้ (ต้องเพิ่มเอง ขนาดแนะนำ 512x512)
├── vercel.json           # ตั้ง CORS และ Content-Type ให้ pi.toml
├── .nojekyll             # ให้ GitHub Pages เสิร์ฟโฟลเดอร์ .well-known
└── .well-known/
    └── pi.toml           # ไฟล์ยืนยัน SEP-0001
```

## ก่อน deploy ต้องแก้

1. ใน `.well-known/pi.toml` แทน `GXXXX...` (2 จุด: `ACCOUNTS` และ `issuer`) ด้วย Issuer Public Key จริง ต้องเป็นคีย์เดียวกัน
2. แทน `your-domain.vercel.app` ด้วยโดเมนจริง (ใน pi.toml 3 จุด)
3. แก้ `GXXXX...` ใน `index.html` ให้ตรงกัน
4. เพิ่มไฟล์ `logo.png` ไว้ที่ราก repo

## Deploy

### Vercel (แนะนำ)
1. Push โค้ดขึ้น GitHub
2. ที่ vercel.com เลือก Add New > Project แล้ว Import repo นี้
3. Framework Preset เลือก Other แล้วกด Deploy

### GitHub Pages
Settings > Pages > Source เลือก branch `main` โฟลเดอร์ `/ (root)`
(ไฟล์ `.nojekyll` ทำให้ `.well-known` ถูกเสิร์ฟ และ GitHub Pages เปิด CORS ให้อยู่แล้ว)

## ตรวจสอบหลัง deploy

```bash
curl -i https://your-domain.vercel.app/.well-known/pi.toml
```

ควรเห็น status 200 และ header `access-control-allow-origin: *`

> เหรียญนี้ใช้ทดสอบบน Pi Testnet เท่านั้น ไม่มีมูลค่าทางการเงิน และไม่ใช่การชักชวนลงทุน
