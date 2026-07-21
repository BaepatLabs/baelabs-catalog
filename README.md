# BaeLabs Catalog (public)

ข้อมูล card สาธารณะสำหรับหน้า BaeLabs — ตัดความเห็นเชิงกลยุทธ์ภายในออกแล้ว
เหลือ ชื่อ + เครดิต + license + ลิงก์ + สถานะ + คำอธิบายกลาง ๆ

## 3 สถานะ
- 🔖 **bookmark** — จับตา ประเมินแล้ว ยังไม่ใช้จริง
- 🟢 **use** — ใช้จริงแล้ว (ของคนอื่น + เครดิต)
- 🔨 **create** — สร้างเอง

## หมายเหตุการ์ด
- ฟิลด์ `author` = แสดง **สีส้ม** บนการ์ด (เครดิตเจ้าของ)
- `kind: external` = ของคนอื่น (bookmark/use) · `kind: own` = ของเรา (create)
- ข้อมูล machine-readable อยู่ใน `catalog.json`

_source of truth ภายใน (พร้อม verdict เต็ม) อยู่ที่ repo private `BaepatLabs/baelabs-bookmarks`_
