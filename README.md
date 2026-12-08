# OneBox Migrate CLI
<p align="center">
  <img src="images/logo.png" alt="โลโก้" width="200">
</p>

OneBox Migrate CLI เป็น command-line tool ที่ออกแบบมาเพื่ออำนวยความสะดวกในการถ่ายโอนไฟล์จำนวนมากไปยัง OneBox คู่มือนี้จะช่วยให้คุณดาวน์โหลด ติดตั้ง และใช้งาน OneBox Migrate CLI ได้อย่างมีประสิทธิภาพ


## สารบัญ
- [การติดตั้งบน Windows](#การติดตั้งบน-windows)
- [เริ่มต้นใช้งาน (Setup)](#เริ่มต้นใช้งาน-setup)
- [ใช้งานแบบง่ายด้วยไฟล์ .bat](#ใช้งานแบบง่ายด้วยไฟล์-bat)
- [ตั้งให้รันอัตโนมัติ (Task Scheduler)](#ตั้งให้รันอัตโนมัติ-task-scheduler)
- [คำสั่ง push](#คำสั่ง-push)
- [คำสั่งอื่น](#คำสั่งอื่น)
- [การแจ้งเตือนทางอีเมล (Alert)](#การแจ้งเตือนทางอีเมล-alert)
- [ปัญหาที่พบบ่อย (Troubleshooting)](#ปัญหาที่พบบ่อย-troubleshooting)


## การติดตั้งบน Windows

### 1. ดาวน์โหลด

สำหรับผู้ใช้งาน OneBox ทั้ง STD และ Dedicated

| ต้องการ | ดาวน์โหลด |
|---|---|
| อัปไฟล์จากเครื่องขึ้น OneBox | [migrate_cli.zip](https://github.com/thanaponrodphai/onebox-migrate-cli/releases/download/v2.1.1/migrate_cli.zip) |
| ดึงไฟล์จาก OneBox ลงเครื่อง | [recover_cli.zip](https://github.com/thanaponrodphai/onebox-migrate-cli/releases/download/v2.1.1/recover_cli.zip) |

### 2. แตกไฟล์

แตก zip ไว้ในโฟลเดอร์ที่ต้องการ (ควรเป็นไดรฟ์ในเครื่องที่มีพื้นที่ว่าง เช่น `D:\onebox-migrate`)

`migrate_cli.zip`

| ไฟล์ | ใช้ทำอะไร |
|---|---|
| `migrate.exe` | ตัวโปรแกรม |
| `folders.txt` | **ไฟล์ที่ต้องแก้** ใส่โฟลเดอร์ที่ต้องการอัป |
| `migrate.bat` | อัปโหลดครั้งแรก |
| `recheck.bat` | รอบปกติ อัปไฟล์ใหม่และไฟล์ที่แก้ไข |
| `verify.bat` | ตรวจสอบอย่างเดียว ออกรายงาน CSV ไม่อัปโหลด |
| `onebox-run.bat` | ตัวกลางที่ bat ข้างบนเรียกใช้ ไม่ต้องแก้ |

`recover_cli.zip`

| ไฟล์ | ใช้ทำอะไร |
|---|---|
| `migrate.exe` | ตัวโปรแกรม |
| `recover.txt` | **ไฟล์ที่ต้องแก้** ใส่โฟลเดอร์ในเครื่องและโฟลเดอร์บน OneBox |
| `recover.bat` | ดึงไฟล์จาก OneBox ลงเครื่อง ตาม `recover.txt` |
| `onebox-run.bat` | ตัวกลางที่ `recover.bat` เรียกใช้ ไม่ต้องแก้ |

ไฟล์ทั้งหมดต้องอยู่โฟลเดอร์เดียวกัน


## เริ่มต้นใช้งาน (Setup)

ทำครั้งเดียวต่อเครื่องต่อผู้ใช้ Windows เปิด Command Prompt หรือ PowerShell ในโฟลเดอร์ที่แตกไฟล์ไว้
(ใน PowerShell ให้พิมพ์ `.\migrate` แทน `migrate`)

### ขั้นตอนที่ 1 — ตั้งค่า domain

```
migrate set-domain
```

ใส่ domain ของ OneBox (ต้องขึ้นต้นด้วย `http://` หรือ `https://` ห้ามเว้นว่าง) ดูค่าที่ตั้งไว้ด้วย `migrate domain`

### ขั้นตอนที่ 2 — login ด้วย token

```
migrate login-token
```

ต้องตั้ง domain ก่อน ไม่งั้นจะขึ้น `Please Enter Domain` เมื่อถาม `Enter Token:` ให้ใส่ token ที่ได้จากระบบ OneBox

### ขั้นตอนที่ 3 — เลือกบัญชี

```
migrate select-account
migrate account-info
```

เลือกบัญชี Personal หรือ Organization แล้วใช้ `account-info` ตรวจว่าเลือกถูกบัญชี

### ขั้นตอนที่ 4 — ตรวจการเชื่อมต่อ

```
migrate test-network
```

ทุกรายการควรขึ้น ✅ ก่อนเริ่มอัปโหลดจำนวนมาก


## ใช้งานแบบง่ายด้วยไฟล์ .bat

### 1. แก้ `folders.txt`

ใส่โฟลเดอร์บรรทัดละ 1 โฟลเดอร์ บรรทัดที่ขึ้นต้นด้วย `#` จะไม่ถูกอ่าน เซฟเป็น UTF-8

```
D:\Data
D:\Data|Branch\Data
D:\|Scan
\\server\share\Scan|Branch\Scan
E:\Department\*|Branch\Department
```

| รูปแบบ | ความหมาย |
|---|---|
| `D:\Data` | อัปโฟลเดอร์นี้ |
| `D:\Data\|Branch\Data` | ส่วนหลัง `\|` คือโฟลเดอร์ที่จะวางนำหน้าบน OneBox |
| `D:\\|Scan` | ทั้งไดรฟ์ **ต้องใส่โฟลเดอร์นำหน้าเสมอ** ถ้าไม่ใส่บรรทัดนั้นจะถูกข้าม (`SKIPPED`) |
| `\\server\share\Scan` | ไดรฟ์ network ใส่เป็น UNC ได้เลย ไม่ต้อง map |
| `E:\Department\*` | แยกทำทีละโฟลเดอร์ย่อยชั้นแรก (ไฟล์ที่อยู่ตรงใน `E:\Department` จะไม่ถูกอัป) |

ปลายทางบน OneBox คือ **โฟลเดอร์นำหน้า + path ต้นทางที่ตัดอักษรไดรฟ์ (หรือ `\\server\share`) ออก** เช่น `D:\Data\HR` กับโฟลเดอร์นำหน้า `Branch` จะได้ `Branch/Data/HR`

ห้ามเว้นวรรครอบ `|` และใช้โฟลเดอร์นำหน้าเดิมตลอด ถ้าเปลี่ยนจะถือเป็นปลายทางใหม่และอัปซ้ำ

### 2. อัปโหลดครั้งแรก — `migrate.bat`

> ⚠️ ใช้กับโฟลเดอร์ที่**ยังไม่เคยขึ้น OneBox** เท่านั้น ถ้ามีผู้ใช้ทำงานกับโฟลเดอร์นั้นบน OneBox แล้ว การรัน migrate ซ้ำอาจ**ลบไฟล์บน OneBox ถาวร** แล้วอัปไฟล์จากเครื่องแทน ให้ใช้ `recheck.bat`

### 3. รอบปกติ — `recheck.bat`

อัปเฉพาะไฟล์ใหม่และไฟล์ที่แก้ไข ไฟล์เดิมบน OneBox ถูกเก็บเป็นเวอร์ชันก่อนหน้า ไฟล์ที่มีเฉพาะบน OneBox ไม่ถูกแตะต้อง

> ⚠️ recheck ยึดไฟล์ในเครื่องเป็นหลัก เมื่อผู้ใช้ย้ายไปทำงานบน OneBox แล้ว ให้**หยุดรัน** ไม่งั้นไฟล์เก่าในเครื่องอาจขึ้นไปเป็นเวอร์ชันปัจจุบัน

### 4. ตรวจสอบ — `verify.bat`

ไม่อัปโหลด ไม่สร้างโฟลเดอร์ ผลเป็นไฟล์ CSV ใน `logs\verify_<วันเวลา>\`

### 5. ดึงไฟล์จาก OneBox ลงเครื่อง — `recover.bat`

ใช้ไฟล์ตั้งค่าแยกคือ `recover.txt` บรรทัดละ 1 โฟลเดอร์ รูปแบบ `โฟลเดอร์ในเครื่อง|โฟลเดอร์บน OneBox` ต้องมีทั้งสองฝั่ง

```
D:\Backup\Scan|Branch\Scan
E:\|Branch
```

| รูปแบบ | ความหมาย |
|---|---|
| `D:\Backup\Scan\|Branch\Scan` | ดึง `Branch/Scan` บน OneBox ลง `D:\Backup\Scan` |
| `E:\\|Branch` | ดึงทั้ง `Branch` ลงไดรฟ์ `E:` |
| `E:\OneBox-All\|/` | ดึงทุกอย่างบน OneBox ของบัญชีนี้ (`/` = ระดับบนสุด) ดูให้แน่ว่าไดรฟ์ปลายทางมีพื้นที่พอ |

- ไฟล์ที่ในเครื่องไม่มี → ดาวน์โหลดลงมา
- ไฟล์ที่มีอยู่แล้วแต่ไม่ตรงกับ OneBox → **เขียนทับ**ด้วยไฟล์จาก OneBox
- ไม่ลบไฟล์ในเครื่อง และไม่แก้อะไรบน OneBox
- ไดรฟ์ปลายทางไม่มี (เช่น external ไม่ได้เสียบ) → บรรทัดนั้นถูกข้าม
- บรรทัดที่ไม่มีโฟลเดอร์ OneBox → ถูกข้าม กันดึงทั้งบัญชีลงมาโดยไม่ตั้งใจ
- รูปแบบ `*` ใช้ไม่ได้ใน `recover.txt`

> ⚠️ ถ้ายังมีคนแก้ไฟล์ในเครื่องอยู่ การดึงลงจะเขียนทับงานนั้น และห้ามตั้ง `recheck.bat` กับ `recover.bat` บนโฟลเดอร์เดียวกัน

### ผลการทำงานและ log

- log อยู่ใน `logs\` ชื่อ `<โหมด>_<วันเวลา>.log`
- หน้าจอแสดง `=== โฟลเดอร์ ===` แล้วเงียบจนกว่าโฟลเดอร์นั้นจะเสร็จ (`done` หรือ `FAILED`) เพราะรายละเอียดถูกเขียนลง log
- ดูความคืบหน้าแบบสดด้วย PowerShell:
  ```
  Get-ChildItem .\logs\*.log | Sort LastWriteTime | Select -Last 1 | Get-Content -Wait -Tail 20
  ```
- อย่าคลิกในหน้าต่าง Command Prompt ขณะรัน (ดู [Troubleshooting](#ปัญหาที่พบบ่อย-troubleshooting))
- หลังอัปครั้งแรกแล้ว **ไม่ควรเปลี่ยนวิธีเขียน path เดิม** ใน `folders.txt` (เช่นจาก `M:\` เป็น UNC) เพราะ recheck จำประวัติตาม path ถ้าเปลี่ยนจะต้องตรวจใหม่ทั้งหมด


## ตั้งให้รันอัตโนมัติ (Task Scheduler)

1. Create Task → แท็บ **General**: ใช้ **ผู้ใช้ Windows คนเดียวกับที่ login โปรแกรมไว้** เลือก `Run whether user is logged on or not`
2. แท็บ **Triggers**: ตั้งเวลาที่ต้องการ
3. แท็บ **Actions**: Program = path ของ `recheck.bat`, Arguments = `/quiet`
4. แท็บ **Settings**: `If the task is already running` → **Do not start a new instance** และไม่ต้องติ๊ก `Stop the task if it runs longer than`

> task แบบไม่ต้อง login จะมองไม่เห็นไดรฟ์ที่ผู้ใช้ map ไว้ ให้ใส่ path แบบ `\\server\share` ใน `folders.txt`


## คำสั่ง push

ใช้เมื่อต้องการกำหนดค่าเองมากกว่าไฟล์ .bat

```
migrate push -p <pattern> --path <โฟลเดอร์> --chunk-dir <โฟลเดอร์ชั่วคราว> [flags]
```

> ถ้า path ลงท้ายด้วย `\` และอยู่ในเครื่องหมายคำพูด ต้องเขียนสองตัว เช่น `--path="D:\\"`

### pattern

| pattern | ทำอะไร |
|---|---|
| `migrate` | อัปโหลดครั้งแรก ตรวจซ้ำจากชื่อไฟล์และเวลาแก้ไข |
| `recheck-migrate` | เทียบไฟล์ในเครื่องกับ OneBox ด้วย md5 ทีละโฟลเดอร์ สร้างโฟลเดอร์ที่ขาด อัปไฟล์ที่ขาดหรือเปลี่ยน |
| `recover-migrate` | ดาวน์โหลดจาก OneBox ลงเครื่อง (ทางเดียว ไม่ลบไฟล์ในเครื่อง) |

### flags

| Flag | ค่าเริ่มต้น | คำอธิบาย |
|---|---|---|
| `-p, --pattern` | — | **(จำเป็น)** ตามตารางข้างบน |
| `--path` | — | โฟลเดอร์ต้นทาง (หรือปลายทางในเครื่องสำหรับ `recover-migrate`) |
| `--chunk-dir` | — | **(จำเป็นสำหรับการอัปโหลด)** โฟลเดอร์เก็บไฟล์ชั่วคราว ต้องมีพื้นที่ว่างพอ ไฟล์ใหญ่ใช้ได้หลาย GB ต่อ thread |
| `--thread` | 0 | จำนวนไฟล์ที่ทำพร้อมกัน (migrate: 0 = 10) ลดลงถ้าพื้นที่หรือ RAM จำกัด |
| `--dest-prefix` | — | โฟลเดอร์ที่วางนำหน้าปลายทางบน OneBox |
| `--box-path` | — | กำหนดโฟลเดอร์บน OneBox ที่ตรงกับ `--path` โดยตรง (`/` = ระดับบนสุด) |
| `--department-name` | — | ทำงานภายใต้โฟลเดอร์ของแผนกบน OneBox |
| `--duplicate-mode` | `replace` | recheck: `replace` \| `version` \| `copy` — recover: `replace` \| `copy` |
| `--check-mtime` | ปิด | recheck: ข้ามไฟล์ที่เวลาแก้ไขและขนาดตรงกับประวัติในเครื่อง เร็วขึ้นมาก |
| `--folder-workers` | 3 | recheck: จำนวนโฟลเดอร์ที่ตรวจพร้อมกัน ลดลงถ้าไดรฟ์ network ช้า |
| `--days` | 0 | recheck: เฉพาะไฟล์ที่แก้ไขใน N วัน (ไฟล์ที่ copy เข้ามาใหม่แต่เวลาแก้ไขเก่าจะไม่ถูกตรวจ) |
| `--verify-report` | — | recheck: ตรวจอย่างเดียว เขียนผลเป็น CSV ที่ระบุ |
| `--watchdog-minutes` | 10 | ถ้าไม่มีความคืบหน้านานเท่านี้ จะบันทึกสถานะการทำงานลง log |
| `--stall-abort-minutes` | 30 | ถ้าไม่มีความคืบหน้านานเท่านี้ จะหยุดโปรแกรม (0 = ปิด) |
| `--push-log` | ปิด | ส่งสรุปผลของรอบไปบันทึกที่ log server |
| `--db-path` | — | ใช้ database คนละไฟล์จากค่าเริ่มต้น |

### duplicate-mode

| ค่า | recheck-migrate | recover-migrate |
|---|---|---|
| `replace` | ไฟล์บนเครื่องเป็นตัวปัจจุบัน ของเดิมบน OneBox ถูกย้ายไปสำรอง | **เขียนทับไฟล์ในเครื่อง** |
| `version` | เก็บเป็นเวอร์ชันใหม่ของไฟล์เดิม (แนะนำ) | ใช้ไม่ได้ |
| `copy` | สร้างไฟล์สำเนาแยก | เก็บไฟล์ในเครื่องไว้ ดาวน์โหลดเป็นชื่อต่อท้ายวันเวลา |

### ตัวอย่าง

อัปครั้งแรก:
```
migrate push -p migrate --path="D:\data" --chunk-dir="D:\chunk" --thread=5
```

รอบปกติ:
```
migrate push -p recheck-migrate --path="D:\data" --chunk-dir="D:\chunk" --duplicate-mode=version --check-mtime
```

ตรวจเต็มรูปแบบ (ไม่ใส่ `--check-mtime`) ควรรันเป็นระยะ เพราะโหมดเร็วจะไม่เห็นกรณีโฟลเดอร์หรือไฟล์ถูกลบบน OneBox

ตรวจอย่างเดียว ออกรายงาน:
```
migrate push -p recheck-migrate --path="D:\data" --chunk-dir="D:\chunk" --verify-report="D:\report\data.csv"
```

ดาวน์โหลดจาก OneBox:
```
migrate push -p recover-migrate --path="E:\backup\data" --box-path="data" --duplicate-mode=copy --thread=5
```

> `recover-migrate` ค่าเริ่มต้นคือ `replace` ซึ่งเขียนทับไฟล์ในเครื่อง ถ้าไม่แน่ใจให้ใส่ `--duplicate-mode=copy`

### สถานะในรายงาน verify

| status | ความหมาย |
|---|---|
| `OK` | มีบน OneBox และเนื้อหาตรงกัน |
| `OK_UNCHANGED` | (เมื่อใช้ `--check-mtime`) ไฟล์ไม่เปลี่ยนตั้งแต่อัปสำเร็จ อิงประวัติในเครื่อง ไม่ได้ถาม OneBox |
| `MISSING_OR_DIFFERENT` | ไม่มีบน OneBox หรือเนื้อหาไม่ตรง (รวมกรณีมีผู้แก้ไขไฟล์บน OneBox) |
| `FOLDER_MISSING` | ไม่พบโฟลเดอร์บน OneBox |
| `UNREADABLE` | อ่านไฟล์หรือโฟลเดอร์ในเครื่องไม่ได้ |
| `CHECK_ERROR` | ตรวจกับ server ไม่สำเร็จ |
| `SKIPPED` | ไฟล์ระบบที่ไม่อัปโหลด เช่น `Thumbs.db` |


## คำสั่งอื่น

| คำสั่ง | ทำอะไร |
|---|---|
| `migrate version` | แสดงเวอร์ชัน เช่น `OneBox: 2.1.1 ENV: PRD` |
| `migrate show-paths` | แสดงตำแหน่งไฟล์ database และ log ของโปรแกรม |
| `migrate set-domain` / `migrate domain` | ตั้งค่า / แสดง domain |
| `migrate login-token` | login ด้วย token |
| `migrate logout` | ล้างข้อมูล session, บัญชี, alert และ domain ในเครื่อง ต้องตั้งค่าใหม่ทั้งหมด |
| `migrate select-account` / `migrate account-info` | เลือก / ดูบัญชีและพื้นที่จัดเก็บ |
| `migrate test-network` | ตรวจการเชื่อมต่อ |
| `migrate alert` | ตั้งค่าการแจ้งเตือนทางอีเมล |
| `migrate clear-log` | ล้างประวัติในเครื่อง (ไม่กระทบไฟล์บน OneBox) |

### clear-log

```
migrate clear-log --files --folders --path "D:\data"
```

| Flag | คำอธิบาย |
|---|---|
| `--files` | ประวัติอัปโหลดระดับไฟล์ |
| `--folders` | ประวัติการสร้างโฟลเดอร์ |
| `--recover` | ประวัติการดาวน์โหลด |
| `--path` | ล้างเฉพาะรายการที่ตรงกับ path ที่ระบุ |
| `--dest-prefix` | ต้องใส่ค่าเดียวกับตอนอัป ถ้าจะล้างประวัติโฟลเดอร์ตาม `--path` |
| `--db-path` | ใช้ database คนละไฟล์ |

ต้องระบุ `--files`, `--folders` หรือ `--recover` อย่างน้อยหนึ่งอย่าง


## การแจ้งเตือนทางอีเมล (Alert)

เมื่อตั้งค่าไว้ โปรแกรมจะส่งอีเมลสรุปผลหลังรัน `recheck-migrate` (ต้องตั้ง domain ก่อน)

```
migrate alert --set      # เพิ่มช่องทางแจ้งเตือน (Email)
migrate alert --list     # ดูรายการ
migrate alert --rm <id>  # ลบตาม id
```


## ปัญหาที่พบบ่อย (Troubleshooting)

| อาการ / ข้อความ | สาเหตุ / วิธีแก้ |
|---|---|
| `Please login.` | ยังไม่ได้ login รัน `migrate login-token` |
| `Please Select Account.` | ยังไม่ได้เลือกบัญชี หรือ task รันด้วยผู้ใช้ Windows คนละคนกับที่ login ไว้ |
| `No Business` | บัญชีที่เลือกไม่มี business ที่ใช้งานได้ |
| `ChunkDir Not Set` | ไม่ได้ใส่ `--chunk-dir` |
| `Access is denied` | ผู้ใช้ที่รันไม่มีสิทธิ์เปิดไฟล์หรือโฟลเดอร์ ให้สิทธิ์แล้วรอบถัดไปจะอัปเอง |
| `being used by another process` | มีโปรแกรมเปิดไฟล์อยู่ ไฟล์ชื่อขึ้นต้นด้วย `~$` เป็นไฟล์ชั่วคราวของ Office ไม่ต้องสนใจ |
| `The semaphore timeout period has expired` / `network name is no longer available` | เครื่องติดต่อไดรฟ์ network ไม่ทันหรือหลุด ตรวจเครือข่ายและเครื่องแชร์ไฟล์ ลด `--folder-workers` |
| `no such host` / `connection attempt failed` | เครื่องต่ออินเทอร์เน็ตหรือ DNS ไม่ได้ รัน `migrate test-network` |
| `There is not enough space on the disk` | พื้นที่ของ `--chunk-dir` ไม่พอ ล้างไฟล์ `chunk*` ที่ค้าง (ตอนไม่มีโปรแกรมรัน) หรือลด `--thread` |
| `Incorrect function` ตอนอ่านไฟล์ | ตรวจว่าชื่อไฟล์ลงท้ายด้วยจุดหรือไม่ ถ้าใช่ให้เปลี่ยนชื่อ |
| `filename too long` | ชื่อไฟล์เกิน 255 ตัวอักษร เปลี่ยนชื่อให้สั้นลง |
| `unknown flag` | ใช้ `migrate.exe` เวอร์ชันเก่า ดาวน์โหลดเวอร์ชันล่าสุด |
| `lock file exists` (recover) | รอบก่อนหยุดกลางคันหรือมีรอบอื่นรันอยู่ ถ้าไม่มี ให้ลบ `.recovermigrate.lock` ในโฟลเดอร์ปลายทาง |
| `watchdog abort: no progress` | ไม่มีความคืบหน้านานเกินกำหนด ดู log ว่าค้างที่โฟลเดอร์ไหน |
| หน้าต่างค้าง ชื่อหน้าต่างขึ้น `Select` | คลิกในหน้าต่าง Command Prompt ทำให้โปรแกรมหยุดรอ กด `Esc` หรือ `Enter` |

หากเจอปัญหาอื่น ให้ตรวจไฟล์ log (ดูตำแหน่งด้วย `migrate show-paths`) และแนบ log ให้ทีมสนับสนุน
