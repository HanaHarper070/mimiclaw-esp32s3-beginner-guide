# Cheat Sheet - คำสั่งที่ใช้บ่อย

## ESP-IDF Commands

```bash
# เข้าสู่ ESP-IDF Environment
get_idf                    # (Mac/Linux)
# หรือเปิด "ESP-IDF CMD"   # (Windows)

# Clean build
idf.py fullclean

# ตั้งค่า target
idf.py set-target esp32s3

# Build
idf.py build

# Flash (แก้ PORT ตามเครื่อง)
idf.py -p COM3 flash                    # Windows
idf.py -p /dev/cu.usbmodem11401 flash   # macOS
idf.py -p /dev/ttyACM0 flash            # Linux

# Monitor (ดู log)
idf.py monitor

# Flash + Monitor
idf.py -p PORT flash monitor
```

## MimiClaw CLI Commands

เชื่อมต่อผ่าน Serial Monitor แล้วพิมพ์:

```
mimi> help                     # แสดงคำสั่งทั้งหมด
mimi> wifi_status             # เช็คสถานะ WiFi
mimi> wifi_set SSID PASS      # เปลี่ยน WiFi
mimi> set_tg_token TOKEN      # เปลี่ยน Telegram Token
mimi> set_api_key KEY         # เปลี่ยน API Key
mimi> set_model_provider anthropic/openai  # สลับ provider
mimi> memory_read             # อ่าน memory
mimi> memory_write "content"  # เขียน memory
mimi> session_list            # ดูรายการ sessions
mimi> session_clear 12345     # ลบ session
mimi> heap_info               # เช็ค RAM
mimi> config_show             # ดู config ทั้งหมด
mimi> config_reset            # reset config
mimi> restart                 # restart เครื่อง
```

## Git Commands

```bash
# Clone MimiClaw
git clone https://github.com/memovai/mimiclaw.git

# Update โค้ดใหม่
git pull origin main

# ดู status
git status
```

## หา Serial Port

**Windows:**
```cmd
# Device Manager > Ports (COM & LPT)
# หรือ
mode COM3:
```

**macOS:**
```bash
ls /dev/cu.usb*
ls /dev/tty.usb*
```

**Linux:**
```bash
ls /dev/ttyACM*
ls /dev/ttyUSB*
```

## แก้ปัญหาเบื้องต้น

```bash
# Permission denied (Linux/Mac)
sudo usermod -a -G dialout $USER

# Driver ไม่เจอ (Windows)
# ดาวน์โหลด CP210x driver จาก:
# https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers

# Flash ไม่ติด (เข้า Boot Mode ด้วยมือ)
# 1. กด BOOT ค้างไว้
# 2. กด RST 1 ครั้ง
# 3. ปล่อย BOOT
# 4. ลอง flash ใหม่
```
