# แก้ไขปัญหาที่พบบ่อย (Troubleshooting)

## 🔴 Flash ไม่ติด / ไม่เจอ Port

### อาการ: "Failed to connect to ESP32-S3"

**สาเหตุและวิธีแก้:**

1. **เสียบสายผิดช่อง** ⚠️ **พบบ่อยที่สุด**
   - ESP32-S3 มี 2 ช่อง USB
   - ต้องเสียบช่อง **USB** (หรือ USB-SERIAL/JTAG)
   - ❌ ไม่ใช่ช่อง COM/UART

2. **สาย USB เป็นแค่สายชาร์จ**
   - ต้องใช้สาย USB ที่รองรับ **Data** (ไม่ใช่สายชาร์จธรรมดา)
   - ลองเปลี่ยนสายดู

3. **ยังไม่ลง Driver**
   - Windows: ลง [CP210x Driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
   - รีสตาร์ทคอมพิวเตอร์หลังลง

4. **เข้า Boot Mode ด้วยตนเอง**
   ```
   1. กดปุ่ม BOOT ค้างไว้
   2. กดปุ่ม RST (RESET) 1 ครั้ง  
   3. ปล่อยปุ่ม BOOT
   4. ลอง Flash ใหม่
   ```

---

## 🔴 WiFi เชื่อมต่อไม่ได้

### อาการ: วนลูปเชื่อมต่อ WiFi ไม่สำเร็จ

**สาเหตุ:**
1. **WiFi เป็น 5GHz** - ESP32-S3 รองรับแค่ 2.4GHz
2. **ชื่อ/รหัสผิด** - ตัวพิมพ์เล็ก/ใหญ่สำคัญ
3. **WiFi มีตัวอักษรพิเศษ** - ลองเปลี่ยนชื่อ WiFi ให้ง่ายขึ้น

**วิธีแก้:**
```
mimi> wifi_set ชื่อใหม่ รหัสใหม่
mimi> restart
```

---

## 🔴 Telegram Bot ไม่ตอบ

### อาการ: ส่งข้อความใน Telegram แต่ bot ไม่ตอบ

**ตรวจสอบ:**
1. **Token ถูกต้องไหม**
   ```
   mimi> config_show
   ```
   ดูว่า Telegram Token ตรงกับที่ได้จาก @BotFather

2. **Bot ถูก Block ไหม**
   - ไปที่ Telegram > Bot > /start
   - ลอง Block แล้ว Unblock ใหม่

3. **API Key หมด**
   - เช็คที่ https://console.anthropic.com/
   - ดูว่ามี credit เหลือไหม

---

## 🔴 "Rate limit exceeded"

### อาการ: AI ตอบช้า หรือขึ้นข้อความ rate limit

**วิธีแก้:**
- รอสักพักแล้วลองใหม่ (ประมาณ 1-2 นาที)
- เติมเงินเพิ่มใน Anthropic Console
- หรือเปลี่ยนไปใช้ OpenAI:
  ```
  mimi> set_model_provider openai
  mimi> set_api_key sk-xxxxxxxx
  ```

---

## 🔴 Build ไม่ผ่าน

### อาการ: `idf.py build` ขึ้น error

**วิธีแก้:**
1. **Clean แล้ว build ใหม่**
   ```bash
   idf.py fullclean
   idf.py build
   ```

2. **เช็ค ESP-IDF version**
   ```bash
   idf.py --version
   ```
   ต้องเป็น v5.5 ขึ้นไป

3. **ลอง clone ใหม่**
   ```bash
   cd ~
   rm -rf mimiclaw
   git clone https://github.com/memovai/mimiclaw.git
   ```

---

## 🔴 Permission Denied (Linux/Mac)

### อาการ: "Permission denied: '/dev/ttyACM0'"

**วิธีแก้:**
```bash
sudo usermod -a -G dialout $USER
# หรือ
sudo chmod 666 /dev/ttyACM0

# แล้ว logout/login ใหม่
```

---

## 🔴 Monitor ขึ้นตัวอักษรกำลัง

### อาการ: ดู log แล้วอ่านไม่ออก

**สาเหตุ:** Baud rate ไม่ตรงกัน

**วิธีแก้:**
```bash
idf.py monitor -b 115200
```

---

## 🔴 Out of Memory

### อาการ: เครื่องค้าง หรือ restart เอง

**วิธีแก้:**
1. เช็ค heap:
   ```
   mimi> heap_info
   ```

2. ลบ session เก่า:
   ```
   mimi> session_clear 12345
   ```

3. หรือ restart:
   ```
   mimi> restart
   ```

---

## 💡 Tips ทั่วไป

- **พบปัญหา -> ลอง restart ก่อนเสมอ**
- **อ่าน log ให้ละเอียด** - มักบอกสาเหตุชัดเจน
- **Google error message** - ชุมชน ESP32 ใหญ่มาก
- **ถามใน Discord** - https://discord.gg/r8ZxSvB8Yr
