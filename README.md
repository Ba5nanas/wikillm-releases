# WikiLLM Desktop

เปิดและแก้ไขโน้ต Markdown บน Mac และ Windows เลือก **Local** เพื่อทำงานออฟไลน์กับโฟลเดอร์ในเครื่อง หรือ **Sync** เพื่อใช้คลังโน้ตเดียวกันหลายเครื่องผ่านบัญชี WikiLLM

## ดาวน์โหลด

| โปรแกรม | ระบบ | ดาวน์โหลด | ตรวจสอบไฟล์ |
| --- | --- | --- | --- |
| WikiLLM Desktop · 0.1.2 | macOS 15+ · Apple Silicon / Intel | [Universal DMG](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.2-macOS-Universal.dmg) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.2-macOS-Universal.dmg.sha256) |
| WikiLLM Desktop · 0.1.2 | Windows x64 | [EXE แบบพกพา](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.2-Windows-x64.exe) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.2-Windows-x64.exe.sha256) |

**ดาวน์โหลด Desktop เพียงไฟล์เดียวตามระบบที่ใช้** ติดตั้งหรืออัปเดตปลั๊กอิน WikiLLM Handoff ได้จากในแอป

[รายละเอียดรุ่นและไฟล์เก่า](https://github.com/Ba5nanas/wikillm-releases/releases/tag/desktop-v0.1.1) · [ทุกรุ่น](https://github.com/Ba5nanas/wikillm-releases/releases) · [แท็ก](https://github.com/Ba5nanas/wikillm-releases/tags)

## ติดตั้ง WikiLLM Desktop

- **Mac** เปิด DMG แล้วลาก WikiLLM ไปที่ **Applications** เปิดแอปจากโฟลเดอร์นั้นก่อนติดตั้งปลั๊กอิน รองรับ Apple Silicon และ Intel x86-64-v3 โดยไม่ต้องติดตั้ง Xcode
- **Windows** เก็บ `WikiLLM-0.1.2-Windows-x64.exe` ในโฟลเดอร์ที่จะใช้ประจำ แล้วเปิดไฟล์ได้เลย หากย้ายหรือเปลี่ยนชื่อ EXE ให้กด **Install / Update Handoff** อีกครั้งเพื่ออัปเดตพาธใน Codex

> รุ่นทดลองสำหรับ Mac ลงนามแบบ ad hoc ยังไม่ผ่าน Apple notarization และยังไม่ได้ทดสอบบน Mac จริง macOS อาจบล็อกการเปิดแอป ส่วนไฟล์ Windows ยังไม่มีลายเซ็นดิจิทัลและอาจมีคำเตือนเมื่อเปิดครั้งแรก

## ติดตั้งหรืออัปเดต WikiLLM Handoff ใน Codex

Desktop มี Handoff ในตัวทั้งสองระบบ ใช้ปลั๊กอินนี้เมื่อต้องการบันทึกงานจาก Codex แล้วกลับมาทำต่อในแชตใหม่ ต้องมี Codex ที่รองรับคำสั่ง `codex plugin` และใช้ curl 8.3 ขึ้นไปสำหรับ Sync

1. กด **Handoff for Codex** ที่หน้าเริ่มต้น หรือ **Handoff** บนแถบด้านบนเมื่อเปิดคลังอยู่
2. กด **Install / Update Handoff** ครั้งเดียว หากติดตั้งจาก `wikillm-local` ไว้แล้ว แอปจะอัปเดตปลั๊กอินเดิม
3. เมื่อเห็น **Installed** เปิดแชตใหม่ใน Codex ตรวจที่ **Plugins → WikiLLM Handoff** แล้วเลือกปลายทางตอนสั่งบันทึก

**Local** ใช้ได้โดยไม่ต้องล็อกอิน ลองพิมพ์ “บันทึก Handoff ของ wiki แบบ Local ลงโฟลเดอร์ ทีม/QA” ไฟล์ Markdown อยู่บนเครื่องภายใต้ผู้ใช้ระบบปฏิบัติการปัจจุบัน เมื่อเปิดอ่านผ่าน Codex เนื้อหาจะกลับเข้าแชตตามที่ร้องขอ

**Private** เป็นค่าเริ่มต้นหากไม่ระบุปลายทาง ลงชื่อเข้าใช้ Sync ใน Desktop เปิด **Handoff** แล้วกด **Connect Handoff to …** เพื่อเชื่อมบัญชีที่แสดง ลองพิมพ์ “บันทึก Handoff ของ wiki แบบ Private ลงโฟลเดอร์ แผนงาน” บัญชีที่เคยเชื่อมไว้ยังใช้ได้ หากต้องการเปลี่ยนบัญชี ให้กด **Disconnect Handoff** ก่อน

การสลับปลายทางไม่ย้ายไฟล์เดิม หากใช้งานเครื่องร่วมกับผู้อื่น ให้กด **Disconnect Handoff** และ **Sign out** แยกกัน ไฟล์ Local ยังคงอยู่ในเครื่อง

## เปิดคลังโน้ตครั้งแรก

| ต้องการทำอะไร | วิธีเริ่ม |
| --- | --- |
| แก้ไขไฟล์ในเครื่อง | กด **Choose local folder** แล้วเลือกโฟลเดอร์ Markdown ครั้งต่อไปแอปจะเปิดโฟลเดอร์ล่าสุด |
| เปิดคลังบนเซิร์ฟเวอร์ | กด **Sign in to Sync** กรอกชื่อผู้ใช้ คัดลอกคีย์ของบัญชี กด **Paste key** แล้วกด **Sign in** แอปจะดึงโน้ตโดยไม่ถามหาโฟลเดอร์ |
| ทดลองใช้ก่อน | กด **Explore demo vault** เพื่อเปิดโน้ตตัวอย่าง |

ในโหมด Sync แอปจะส่งไฟล์ Markdown เมื่อบันทึก กด **Sync now** เพื่อรับการแก้ไขจากเครื่องอื่นและส่งงานที่ค้างอยู่ หากมีการแก้ไขชนกัน แอปจะเก็บฉบับในเครื่องไว้ให้ตรวจสอบ การลบไฟล์และรูปภาพยังไม่ซิงก์

### การจำบัญชี Sync

**Remember me on this device** เปิดไว้เป็นค่าเริ่มต้น เมื่อเปิดแอปครั้งถัดไป แอปจะใช้คีย์จาก **Windows Credential Manager** บน Windows หรือ **Keychain** บน Mac เพื่อลงชื่อเข้าใช้กับเซิร์ฟเวอร์อัตโนมัติ

หากใช้เครื่องร่วมกัน ให้เลือก **Off** ก่อนกด **Sign in**

**Sign out** ล้างข้อมูลเข้าสู่ระบบที่บันทึกไว้ สำเนาโน้ตของบัญชียังอยู่ในเครื่อง

## English quick start

Download **WikiLLM Desktop 0.1.2** for your platform. Open a local Markdown folder or sign in to Sync. For Codex, choose **Handoff for Codex → Install / Update Handoff** in Desktop and start a new chat. Local handoffs stay on this device. For Private, sign in to Sync first and explicitly connect Handoff to your account.

[Latest release](https://github.com/Ba5nanas/wikillm-releases/releases/latest) · [MIT license](LICENSE)
