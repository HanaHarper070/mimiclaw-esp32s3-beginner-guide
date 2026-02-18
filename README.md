# คู่มือสร้าง MimiClaw บน ESP32-S3 ฉบับมือใหม่

> **สำหรับคนที่ไม่มีพื้นฐานโปรแกรมมิ่งเลย** - ทำตามทีละขั้นตอน ทำได้แน่นอน! 🤖

---

## 📋 สารบัญ

1. [MimiClaw คืออะไร?](#1-mimiclaw-คืออะไร)
2. [อุปกรณ์ที่ต้องเตรียม](#2-อุปกรณ์ที่ต้องเตรียม)
3. [ขั้นตอนการติดตั้ง ESP-IDF](#3-ขั้นตอนการติดตั้ง-esp-idf)
4. [สร้าง Telegram Bot](#4-สร้าง-telegram-bot)
5. [ขอ API Key จาก Anthropic](#5-ขอ-api-key-จาก-anthropic)
6. [ดาวน์โหลดและตั้งค่า MimiClaw](#6-ดาวน์โหลดและตั้งค่า-mimiclaw)
7. [Flash เข้าสู่ ESP32-S3](#7-flash-เข้าสู่-esp32-s3)
8. [ทดสอบและใช้งาน](#8-ทดสอบและใช้งาน)
9. [แก้ไขปัญหาที่พบบ่อย](#9-แก้ไขปัญหาที่พบบ่อย)
10. [เทคนิคและเคล็ดลับ](#10-เทคนิคและเคล็ดลับ)

---

## 1. MimiClaw คืออะไร?

**MimiClaw** คือ AI Assistant ที่รันบน ESP32-S3 (ชิปราคาประมาณ $5 หรือ 200 บาท) 

### ✨ จุดเด่น:
- ❌ ไม่ต้องใช้ Linux
- ❌ ไม่ต้องใช้ Node.js  
- ❌ ไม่ต้องใช้ Raspberry Pi
- ❌ ไม่ต้องใช้ VPS
- ✅ ใช้ **Pure C** รันบน ESP32-S3 โดยตรง
- ✅ คุยผ่าน **Telegram** ได้เลย
- ✅ จำ memory ได้ (เก็บบน flash)
- ✅ ใช้ไฟแค่ **0.5W** (เล่น USB ธรรมดา)

### 🔧 ทำงานยังไง?
1. คุณส่งข้อความใน Telegram
2. ESP32-S3 รับข้อความผ่าน WiFi
3. ส่งให้ LLM (Claude/GPT) คิด
4. ได้ผลลัพธ์กลับมาตอบใน Telegram

---

## 2. อุปกรณ์ที่ต้องเตรียม

### 🛒 ซื้ออุปกรณ์ (ทั้งหมด ~500-800 บาท)

| อุปกรณ์ | ราคาประมาณ | หาซื้อที่ไหน |
|---------|------------|---------------|
| **ESP32-S3 Dev Board** (16MB Flash + 8MB PSRAM) | 200-400 บาท | Lazada, Shopee, AliExpress |
| **สาย USB Type-C** (Data ได้) | 50-100 บาท | ร้านคอมทั่วไป |
| **Adapter USB** (ถ้าใช้ Desktop) | 0 บาท | ต่อตรงได้ |

### ⚠️ สำคัญมาก!
**ต้องเป็น ESP32-S3 ที่มี:**
- ✅ 16MB Flash
- ✅ 8MB PSRAM
- ✅ มี 2 ช่อง USB (USB + COM)

**แนะนำรุ่น:**
- Xiaozhi AI Board (ราคาดี คุณภาพดี)
- ESP32-S3-DevKitC-1
- หรือ ESP32-S3 ที่มี PSRAM 8MB

### 📱 สิ่งที่ต้องมีอื่นๆ:
- คอมพิวเตอร์ (Windows/Mac/Linux)
- โทรศัพท์มือถือ (มี Telegram)
- WiFi (2.4GHz)

---

## 3. ขั้นตอนการติดตั้ง ESP-IDF

ESP-IDF คือชุดเครื่องมือสำหรับพัฒนาบน ESP32 ของบริษัท Espressif

### 🖥️ Windows

#### ขั้นตอนที่ 1: ดาวน์โหลด ESP-IDF Installer
1. เข้าไปที่: https://dl.espressif.com/dl/esp-idf/
2. เลื่อนลงมาหา **"ESP-IDF Tools Installer"**
3. ดาวน์โหลด **"esp-idf-tools-setup-online-2.24.exe"** (หรือเวอร์ชั่นล่าสุด)
4. ดับเบิ้ลคลิกติดตั้ง

#### ขั้นตอนที่ 2: ติดตั้ง
1. เปิดไฟล์ที่ดาวน์โหลดมา
2. กด "Next" ไปเรื่อยๆ
3. เลือก **"ESP-IDF v5.5"** (หรือเวอร์ชั่นใหม่กว่า)
4. เลือกติดตั้ง Python และ Git ด้วย (ถ้ายังไม่มี)
5. รอติดตั้งเสร็จ (ใช้เวลาประมาณ 10-20 นาที)
6. เสร็จแล้วจะมี **"ESP-IDF 5.5 CMD"** ติดตั้งมาให้

#### ขั้นตอนที่ 3: ทดสอบ
1. เปิด **"ESP-IDF 5.5 CMD"** จาก Start Menu
2. พิมพ์: `idf.py --version`
3. ถ้าขึ้น version แสดงว่าสำเร็จ! ✅

### 🍎 macOS

#### ขั้นตอนที่ 1: ติดตั้ง Homebrew (ถ้ายังไม่มี)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### ขั้นตอนที่ 2: ติดตั้ง Python และ Git
```bash
brew install python git
```

#### ขั้นตอนที่ 3: ติดตั้ง ESP-IDF
```bash
mkdir -p ~/esp
cd ~/esp
git clone -b v5.5 --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh esp32s3
```

#### ขั้นตอนที่ 4: ตั้งค่า Environment
เพิ่มในไฟล์ `~/.zshrc` หรือ `~/.bash_profile`:
```bash
alias get_idf='. $HOME/esp/esp-idf/export.sh'
```

จากนั้นรัน:
```bash
source ~/.zshrc
```

#### ขั้นตอนที่ 5: ทดสอบ
```bash
get_idf
idf.py --version
```

### 🐧 Linux (Ubuntu/Debian)

#### ขั้นตอนที่ 1: ติดตั้ง Dependencies
```bash
sudo apt update
sudo apt install git wget flex bison gperf python3 python3-pip python3-venv cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
cd
python3 -m pip install --user virtualenv
export PATH="$HOME/.local/bin:$PATH"
```

#### ขั้นตอนที่ 2: ติดตั้ง ESP-IDF
```bash
mkdir -p ~/esp
cd ~/esp
git clone -b v5.5 --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh esp32s3
```

#### ขั้นตอนที่ 3: ตั้งค่า Environment
เพิ่มในไฟล์ `~/.bashrc`:
```bash
alias get_idf='. $HOME/esp/esp-idf/export.sh'
```

จากนั้นรัน:
```bash
source ~/.bashrc
```

#### ขั้นตอนที่ 4: ทดสอบ
```bash
get_idf
idf.py --version
```

---

## 4. สร้าง Telegram Bot

### 📱 ขั้นตอนที่ 1: เปิด Telegram
1. เปิดแอพ Telegram ในมือถือ
2. ค้นหา **"@BotFather"**

### 🤖 ขั้นตอนที่ 2: สร้าง Bot
1. พิมพ์ `/newbot`
2. BotFather จะถามชื่อ bot (ชื่อที่แสดง) พิมพ์ชื่อที่ต้องการ
3. BotFather ถาม username (ต้องลงท้ายด้วย bot เช่น mymimiclaw_bot) 
4. ถ้าสร้างสำเร็จจะได้ **Token** มา เช่น:
```
123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

### 💾 ขั้นตอนที่ 3: บันทึก Token
1. **ก็อปปี้ Token นี้ไว้** ⚠️ **สำคัญมาก!**
2. อย่าให้ใครเห็น Token นี้
3. บันทึกลง Notepad หรือไฟล์ข้อความ

---

## 5. ขอ API Key จาก Anthropic

MimiClaw รองรับทั้ง **Anthropic (Claude)** และ **OpenAI (GPT)** แต่เราจะใช้ Anthropic ก่อน

### 🔑 ขั้นตอนที่ 1: สมัคร Anthropic
1. เข้าไปที่: https://console.anthropic.com/
2. คลิก "Get API Keys"
3. สมัครบัญชีด้วย email
4. ยืนยัน email

### 💳 ขั้นตอนที่ 2: เติมเงิน (ถ้าจำเป็น)
- Anthropic ให้เครดิตทดลองฟรี $5
- ถ้าหมดต้องเติมเงิน (เริ่มต้นประมาณ $5-10)

### 🔐 ขั้นตอนที่ 3: สร้าง API Key
1. ไปที่เมนู "API Keys"
2. คลิก "Create Key"
3. ตั้งชื่อ key (เช่น "MimiClaw")
4. กด "Create"
5. **ก็อปปี้ Key ที่ขึ้นมา** ⚠️ **จะแสดงแค่ครั้งเดียว!**

Token จะมีรูปแบบประมาณนี้:
```
sk-ant-api03-xxxxx
```

### 💾 ขั้นตอนที่ 4: บันทึกไว้
- ก็อปปี้ API Key บันทึกไว้ในไฟล์เดียวกับ Telegram Token

---

## 6. ดาวน์โหลดและตั้งค่า MimiClaw

### 📥 ขั้นตอนที่ 1: Clone MimiClaw
เปิด Terminal/Command Prompt พิมพ์:
```bash
cd ~
git clone https://github.com/memovai/mimiclaw.git
cd mimiclaw
```

### ⚙️ ขั้นตอนที่ 2: สร้างไฟล์ config
1. สำเนาไฟล์ตัวอย่าง:
```bash
cp main/mimi_secrets.h.example main/mimi_secrets.h
```

2. เปิดไฟล์ `main/mimi_secrets.h` ด้วย Editor (VSCode, Notepad++, หรือ Text Editor อะไรก็ได้)

### 📝 ขั้นตอนที่ 3: แก้ไขการตั้งค่า
แก้ไขตามนี้:

```c
#define MIMI_SECRET_WIFI_SSID       "ชื่อWiFiของคุณ"
#define MIMI_SECRET_WIFI_PASS       "รหัสผ่านWiFi"
#define MIMI_SECRET_TG_TOKEN        "123456:ABC-DEF..."  // Telegram Token
#define MIMI_SECRET_API_KEY         "sk-ant-api03-..."   // Anthropic API Key
#define MIMI_SECRET_MODEL_PROVIDER  "anthropic"          // ใช้ anthropic
```

**ตัวอย่างที่ถูกต้อง:**
```c
#define MIMI_SECRET_WIFI_SSID       "MyHomeWiFi"
#define MIMI_SECRET_WIFI_PASS       "password123"
#define MIMI_SECRET_TG_TOKEN        "123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZ"
#define MIMI_SECRET_API_KEY         "sk-ant-api03-xxxxxxxxxxxxxxxxxxxxxx"
#define MIMI_SECRET_MODEL_PROVIDER  "anthropic"
```

### 💡 Optional Settings (ถ้าต้องการ)
```c
#define MIMI_SECRET_SEARCH_KEY      ""  // Brave Search API (ถ้ามี)
#define MIMI_SECRET_PROXY_HOST      ""  // Proxy (ถ้าต้องใช้)
#define MIMI_SECRET_PROXY_PORT      ""  // Proxy Port
```

**บันทึกไฟล์** (Ctrl+S หรือ Cmd+S)

---

## 7. Flash เข้าสู่ ESP32-S3

### ⚠️ สำคัญมาก: เสียบสายถูกช่อง!
บอร์ด ESP32-S3 ส่วนใหญ่จะมี **2 ช่อง USB**:
- **USB** (หรือ USB-SERIAL/JTAG) ← **ต้องเสียบช่องนี้!**
- **COM** (หรือ UART) ← ไม่ใช่ช่องนี้

ดูรูปประกอบในโฟลเดอร์ `images/` ของ repo นี้

### 🧹 ขั้นตอนที่ 1: Clean Build
```bash
idf.py fullclean
```

### 🏗️ ขั้นตอนที่ 2: Build
```bash
idf.py set-target esp32s3
idf.py build
```
- ใช้เวลาประมาณ 5-10 นาทีครั้งแรก

### 🔍 ขั้นตอนที่ 3: หา Serial Port

**Windows:**
1. เปิด Device Manager
2. ดู Ports (COM & LPT)
3. จะเห็น "Silicon Labs CP210x" หรือ "USB Serial Port (COMxx)"
4. จด COM port เช่น `COM3`

**macOS:**
```bash
ls /dev/cu.usb*
```
จะเห็น `/dev/cu.usbmodem11401` หรืออะไรคล้ายๆ

**Linux:**
```bash
ls /dev/ttyACM*
```
จะเห็น `/dev/ttyACM0`

### ⚡ ขั้นตอนที่ 4: Flash

**Windows:**
```bash
idf.py -p COM3 flash
```

**macOS:**
```bash
idf.py -p /dev/cu.usbmodem11401 flash
```

**Linux:**
```bash
idf.py -p /dev/ttyACM0 flash
```

### 🖥️ ขั้นตอนที่ 5: Monitor (ดู log)
```bash
idf.py monitor
```

หรือ flash + monitor รวดเดียว:
```bash
idf.py -p PORT flash monitor
```

ถ้าสำเร็จจะเห็นข้อความประมาณนี้:
```
I (0) MimiClaw: Starting up...
I (0) MimiClaw: WiFi connected!
I (0) MimiClaw: Telegram bot ready.
```

---

## 8. ทดสอบและใช้งาน

### 📱 ขั้นตอนที่ 1: เริ่มคุยกับ Bot
1. เปิด Telegram
2. ค้นหา username ที่สร้างไว้ (เช่น @mymimiclaw_bot)
3. กด "Start"
4. พิมพ์ "สวัสดี" หรืออะไรก็ได้

### 💬 ขั้นตอนที่ 2: ลองคุย
ลองถามอะไรก็ได้:
- "สวัสดี คุณเป็นใคร"
- "วันนี้อากาศเป็นอย่างไร" (ถ้าตั้ง Brave Search API)
- "ช่วยตั้งชื่อให้ฉันหน่อย"

### 📝 ขั้นตอนที่ 3: ดู CLI Commands (ผ่าน Serial Monitor)

ใน Serial Monitor พิมพ์:
```
mimi> help
```

คำสั่งที่ใช้บ่อย:
| คำสั่ง | ทำอะไร |
|--------|--------|
| `mimi> wifi_status` | เช็คสถานะ WiFi |
| `mimi> memory_read` | อ่าน memory |
| `mimi> session_list` | ดูรายการ session |
| `mimi> heap_info` | เช็ค RAM ที่เหลือ |
| `mimi> config_show` | ดู config ทั้งหมด |
| `mimi> restart` | restart เครื่อง |

### 🔧 ขั้นตอนที่ 4: ปรับแต่ง Personality

แก้ไขไฟล์ `SOUL.md` ผ่าน Serial:
```
mimi> memory_write "SOUL.md" "คุณคือผู้ช่วย AI ที่ชื่อว่า..."
```

หรือแก้ใน Telegram โดยบอก bot ว่าให้จำ...

---

## 9. แก้ไขปัญหาที่พบบ่อย

### ❌ "Permission denied" (Linux/Mac)
**วิธีแก้:**
```bash
sudo usermod -a -G dialout $USER
```
แล้ว logout/login ใหม่

### ❌ "Failed to connect to ESP32-S3"
**ตรวจสอบ:**
- ✅ เสียบสายถูกช่อง USB (ไม่ใช่ COM)?
- ✅ สาย USB เป็นแบบ data (ไม่ใช่แค่ charge)?
- ✅ ลง driver Silicon Labs CP210x หรือยัง?

### ❌ "idf.py command not found"
**วิธีแก้:**
- Windows: เปิด "ESP-IDF CMD" ที่ติดตั้งมา
- Mac/Linux: รัน `get_idf` ก่อน

### ❌ WiFi เชื่อมต่อไม่ได้
**ตรวจสอบ:**
- ✅ ชื่อ WiFi และรหัสถูกต้อง?
- ✅ WiFi เป็น 2.4GHz (ESP32-S3 ไม่รองรับ 5GHz)?
- ✅ ตัวพิมพ์เล็ก/ใหญ่ถูกต้อง?

### ❌ "Rate limit exceeded" จาก Anthropic
**วิธีแก้:**
- รอสักพักแล้วลองใหม่
- เติมเงินเพิ่มใน Anthropic Console

### ❌ Flash ไม่สำเร็จ
**ลอง:**
1. กดปุ่ม **BOOT** ค้างไว้
2. กดปุ่ม **RST** (RESET) 1 ครั้ง
3. ปล่อยปุ่ม BOOT
4. ลอง flash ใหม่

---

## 10. เทคนิคและเคล็ดลับ

### 🎯 เทคนิคที่ 1: ใช้ OTA Update
หลังจาก flash ครั้งแรกสำเร็จ สามารถอัพเดท firmware ผ่าน WiFi ได้โดยไม่ต้องเสียบสาย USB!

### 💾 เทคนิคที่ 2: Backup Memory
Memory ทั้งหมดเก็บอยู่บน SPIFFS สามารถดึงออกมา backup ได้:
```bash
idf.py -p PORT flash monitor
mimi> memory_read
```

### 🔌 เทคนิคที่ 3: ใช้ Power Bank
MimiClaw กินไฟแค่ 0.5W สามารถรันด้วย Power Bank USB ธรรมดาได้นาน 20+ ชั่วโมง!

### 🌐 เทคนิคที่ 4: ตั้ง Brave Search API
ถ้าอยากให้ AI ค้นหาข้อมูลออนไลน์ได้:
1. สมัครที่ https://brave.com/search/api/
2. เอา API key ใส่ใน `mimi_secrets.h`
3. Flash ใหม่

### 🔄 เทคนิคที่ 5: Cron Jobs
MimiClaw สามารถตั้งงาน scheduled ได้ ลองบอก AI ว่า:
> "ช่วยตั้งให้เตือนฉันทุกวันเวลา 8 โมงเช้า"

### 🛠️ เทคนิคที่ 6: แก้ไข Config ผ่าน Serial
ไม่ต้อง flash ใหม่ทุกครั้ง แก้ผ่าน CLI ได้:
```
mimi> wifi_set NewSSID NewPassword
mimi> set_api_key sk-ant-xxx
mimi> set_tg_token 123:xxx
```

### 📦 เทคนิคที่ 7: สร้าง Multiple Instances
สามารถสร้าง MimiClaw หลายตัวได้โดย:
1. สร้าง Telegram bot ใหม่
2. ใช้ API key เดียวกันได้
3. Flash ลง ESP32-S3 อีกตัว

### 🔒 เทคนิคที่ 8: Security
- อย่า commit `mimi_secrets.h` ขึ้น Git!
- ใช้ `.gitignore` ไฟล์ที่มี secrets
- API key สามารถ revoke ได้ใน Anthropic Console

### 📚 เทคนิคที่ 9: ศึกษาเพิ่มเติม
- อ่าน docs ใน `docs/ARCHITECTURE.md` ของ MimiClaw repo
- เข้า Discord: https://discord.gg/r8ZxSvB8Yr
- ติดตาม Twitter/X: @ssslvky

### 🚀 เทคนิคที่ 10: ต่อยอด
เมื่อชำนาญแล้ว สามารถ:
- แก้ไขโค้ดเพิ่ม features เอง
- ต่อเซนเซอร์ต่างๆ (DHT22, BME280, etc.)
- ควบคุม GPIO ผ่าน AI commands
- สร้าง automation ในบ้าน

---

## 🎉 สรุป

ยินดีด้วยค่ะ! ตอนนี้คุณมี AI Assistant ส่วนตัวบน ESP32-S3 แล้ว! 🐙

**สิ่งที่ทำได้ตอนนี้:**
- ✅ คุยกับ AI ผ่าน Telegram
- ✅ AI จำข้อมูลได้
- ✅ ตั้งงาน scheduled ได้
- ✅ ค้นหาข้อมูลออนไลน์ได้ (ถ้าตั้ง Search API)

**ขั้นต่อไป:**
- 🔧 ลองเล่นคุยกับ AI ดู
- 📝 แก้ไข personality ใน SOUL.md
- 🔌 ต่อเซนเซอร์เพิ่ม
- 🛠️ แก้ไขโค้ดเพิ่ม features ที่ต้องการ

---

## 📞 ต้องการความช่วยเหลือ?

- **GitHub Issues:** https://github.com/memovai/mimiclaw/issues
- **Discord:** https://discord.gg/r8ZxSvB8Yr
- **DeepWiki:** https://deepwiki.com/memovai/mimiclaw

---

*สร้างโดย: Saru (AI Assistant) สำหรับ HanaHarper070*  
*Repo: https://github.com/HanaHarper070/mimiclaw-esp32s3-beginner-guide*
