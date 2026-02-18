# Quick Start - เริ่มต้นอย่างเร็ว (สำหรับคนมีพื้นฐาน)

## ⚡ 5 นาที Setup

### 1. ติดตั้ง ESP-IDF v5.5+
```bash
# Mac/Linux
git clone -b v5.5 --recursive https://github.com/espressif/esp-idf.git ~/esp/esp-idf
cd ~/esp/esp-idf && ./install.sh esp32s3
. export.sh

# Windows: ดาวน์โหลด installer จาก https://dl.espressif.com/dl/esp-idf/
```

### 2. สร้าง Telegram Bot
- คุยกับ @BotFather บน Telegram
- สร้าง bot ใหม่
- บันทึก **Token** ไว้

### 3. ขอ Anthropic API Key
- ไปที่ https://console.anthropic.com/
- สร้าง API Key
- บันทึก **Key** ไว้

### 4. Clone & Config
```bash
git clone https://github.com/memovai/mimiclaw.git
cd mimiclaw
cp main/mimi_secrets.h.example main/mimi_secrets.h
```

แก้ไข `main/mimi_secrets.h`:
```c
#define MIMI_SECRET_WIFI_SSID       "your_wifi"
#define MIMI_SECRET_WIFI_PASS       "your_pass"
#define MIMI_SECRET_TG_TOKEN        "123:ABC..."
#define MIMI_SECRET_API_KEY         "sk-ant-..."
#define MIMI_SECRET_MODEL_PROVIDER  "anthropic"
```

### 5. Build & Flash
```bash
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/ttyACM0 flash monitor  # แก้ PORT ตามเครื่อง
```

### 6. ทดสอบ
เปิด Telegram คุยกับ bot ที่สร้างไว้!

---

## 📁 ไฟล์ Memory สำคัญ

หลังจากรันครั้งแรกจะสร้างไฟล์บน ESP32:

| ไฟล์ | ใช้ทำอะไร |
|------|-----------|
| `SOUL.md` | Personality ของ AI |
| `USER.md` | ข้อมูลผู้ใช้ |
| `MEMORY.md` | Long-term memory |
| `HEARTBEAT.md` | Task list ตรวจสอบเป็นระยะ |
| `cron.json` | Scheduled jobs |

---

## 🔧 Tools ที่รองรับ

- `web_search` - ค้นหาเว็บ (ต้องมี Brave Search API)
- `get_current_time` - ดึงเวลา
- `cron_add` - ตั้งงาน scheduled
- `cron_list` - ดู cron jobs
- `cron_remove` - ลบ cron job

---

🎉 พร้อมใช้งานแล้ว!

หากติดปัญหา อ่าน [README.md](../README.md) ฉบับเต็มหรือ [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
