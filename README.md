# Pixel Rail Rush

เกมวิ่งพิกเซล 3 เลน เล่นบนเว็บ และติดตั้งเป็นแอปได้ (PWA)

## ไฟล์ในโปรเจกต์
- `index.html` ตัวเกมทั้งหมด
- `manifest.webmanifest` ชื่อและไอคอนของแอป
- `sw.js` ทำให้เล่นออฟไลน์ได้
- `icons/` ไอคอนแอป

## ขั้นที่ 1: อัปโหลดขึ้น GitHub
1. แตกไฟล์ zip
2. สร้าง repository ใหม่บน github.com (เลือก Public)
3. กด **uploading an existing file** แล้วลากไฟล์และโฟลเดอร์ `icons` ที่อยู่ *ข้างใน* โฟลเดอร์ `pixel-rail-rush` ไปวาง (`index.html` ต้องอยู่ชั้นนอกสุดของ repository)
4. กด **Commit changes**

## ขั้นที่ 2: เปิดเว็บด้วย GitHub Pages
1. ไปที่ **Settings > Pages**
2. Source เลือก **Deploy from a branch**
3. Branch เลือก `main` และ `/ (root)` แล้วกด **Save**
4. รอสักครู่ จะได้ลิงก์ `https://ชื่อผู้ใช้.github.io/ชื่อ-repo/`

## ขั้นที่ 3: ติดตั้งเป็นแอป
- **Android (Chrome):** เปิดลิงก์ > เมนู ⋮ > ติดตั้งแอป หรือ เพิ่มลงในหน้าจอหลัก
- **iPhone (Safari):** เปิดลิงก์ > ปุ่มแชร์ > เพิ่มไปยังหน้าจอโฮม
- **ต้องการไฟล์ APK / ลง Play Store:** เอาลิงก์ไปวางที่ https://www.pwabuilder.com แล้วเลือกแพ็กเกจ Android

## สร้างไฟล์ APK ด้วย GitHub Actions
1. อัปโหลดไฟล์เกมขึ้น repository ให้ครบก่อน
2. กด **Add file > Create new file** ตั้งชื่อ `.github/workflows/build-apk.yml` แล้ววางเนื้อหาจากไฟล์ `build-apk.yml` กด **Commit changes** (ถ้ามีไฟล์นี้อยู่แล้วให้ข้าม)
3. ไปที่แท็บ **Actions** รอจนขึ้นเครื่องหมายถูกสีเขียว
4. กดเข้าไปในรอบนั้น เลื่อนลงไปที่ **Artifacts** ดาวน์โหลด `PixelRailRush-APK` แล้วแตก zip

APK นี้เป็นแบบ debug สำหรับลงเครื่องเอง ก่อนลงเวอร์ชันใหม่ต้องถอนแอปเก่าออก (ข้อมูลในเกมจะหาย) ส่วน Play Store ต้องใช้ไฟล์ AAB ที่เซ็นด้วยกุญแจของคุณเอง

## แก้เกมภายหลัง
แก้ `index.html` แล้วอัปโหลดทับได้เลย ผู้เล่นที่ออนไลน์จะได้เวอร์ชันใหม่ตอนเปิดครั้งถัดไป
