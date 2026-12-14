# MT5 Backtest Comparison Dashboard

เว็บสรุปและเปรียบเทียบผล Backtest ของพอร์ต EA ทั้งหมด (**242 ชุด**) แบบ Standalone (ไม่ต้องรัน Python Backend หรือ MT5)

## ไฟล์ในโปรเจกต์
- `index.html` — หน้า Dashboard เปรียบเทียบผล Backtest (ปฏิทินรายวัน/รายเดือน, ตารางเปรียบเทียบ, สลับแสดงผล ฿ บาท / USD / USC)
- `all_scenarios_data.json` — ข้อมูลผลเทส Backtest ทั้งหมด

## วิธีเปิดใช้งานออนไลน์ (GitHub Pages)
1. ไปที่ **Settings → Pages** ของ Repository นี้
2. ที่หัวข้อ **Build and deployment** เลือก:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
3. กด **Save** แล้วรอ 1–2 นาที จะได้ลิงก์เว็บใช้งานถาวร

## วิธีเปิดบนเครื่องตัวเอง
```bash
python -m http.server 8091
```
แล้วเปิด http://localhost:8091/
