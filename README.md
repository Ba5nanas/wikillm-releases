# WikiLLM Desktop

เปิดและแก้ไขโน้ต Markdown บน Mac และ Windows เลือก **Local** เพื่อทำงานออฟไลน์กับโฟลเดอร์ในเครื่อง หรือ **Sync** เพื่อใช้คลังโน้ตเดียวกันหลายเครื่องผ่านบัญชี WikiLLM

## ดาวน์โหลด

| โปรแกรม | ระบบ | ดาวน์โหลด | ตรวจสอบไฟล์ |
| --- | --- | --- | --- |
| WikiLLM Desktop · Preview 6 | macOS 15+ · Apple Silicon / Intel | [Universal DMG](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.1-macOS-Universal-preview-6.dmg) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.1-macOS-Universal-preview-6.dmg.sha256) |
| WikiLLM Desktop · Preview 6 | Windows x64 | [EXE แบบพกพา](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.1-Windows-x64-preview-6.exe) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.1-Windows-x64-preview-6.exe.sha256) |
| WikiLLM Handoff 0.1.1 สำหรับ Codex | macOS 15+ · Apple Silicon / Intel | [Universal DMG](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-Handoff-0.1.1-macOS-Universal.dmg) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-Handoff-0.1.1-macOS-Universal.dmg.sha256) |

หากต้องการใช้ WikiLLM อย่างเดียว ให้ดาวน์โหลด **Desktop** ตามระบบที่ใช้ ส่วน **Handoff** เป็นปลั๊กอินเสริมสำหรับบันทึกงานจาก Codex แล้วกลับมาทำต่อในแชตใหม่

[รายละเอียดรุ่น 0.1.1](https://github.com/Ba5nanas/wikillm-releases/releases/tag/desktop-v0.1.1) · [ทุกรุ่น](https://github.com/Ba5nanas/wikillm-releases/releases) · [แท็ก](https://github.com/Ba5nanas/wikillm-releases/tags)

## ติดตั้ง Desktop

- **Mac** เปิด DMG แล้วลาก `WikiLLM.app` ไปที่ **Applications** จากนั้นเปิดแอปจากโฟลเดอร์นั้น ไม่ต้องติดตั้ง Xcode หากใช้ Intel ต้องรองรับ x86-64-v3
- **Windows** เปิด `WikiLLM-0.1.1-Windows-x64-preview-6.exe` ได้โดยตรง รุ่นนี้รองรับทั้ง Local และ Sync

> แอป Mac ทั้งสองตัวลงนามแบบ ad hoc ยังไม่ผ่าน Apple notarization และยังไม่ได้ทดสอบบน Mac จริง Gatekeeper อาจบล็อกการเปิดแอป ส่วนไฟล์ Windows ยังไม่มีลายเซ็นดิจิทัล จึงอาจมีคำเตือนเมื่อเปิดครั้งแรก

## เปิดคลังโน้ตครั้งแรก

| ต้องการทำอะไร | วิธีเริ่ม |
| --- | --- |
| แก้ไขไฟล์ในเครื่อง | กด **Choose local folder** แล้วเลือกโฟลเดอร์ Markdown ครั้งต่อไปแอปจะเปิดโฟลเดอร์ล่าสุด |
| เปิดคลังบนเซิร์ฟเวอร์ | กด **Sign in to Sync** กรอกชื่อผู้ใช้ คัดลอกคีย์ของบัญชี กด **Paste key** แล้วกด **Sign in** แอปจะดึงโน้ตโดยไม่ถามหาโฟลเดอร์ |
| ทดลองใช้ก่อน | กด **Explore demo vault** เพื่อเปิดโน้ตตัวอย่าง |

ในโหมด Sync แอปจะส่งไฟล์ Markdown เมื่อบันทึก กด **Sync now** เพื่อรับการแก้ไขจากเครื่องอื่นและส่งงานที่ค้างอยู่ หากมีการแก้ไขชนกัน แอปจะเก็บฉบับในเครื่องไว้ให้ตรวจสอบ การลบไฟล์และรูปภาพยังไม่ซิงก์

### การจำบัญชี Sync

หลังอัปเกรดจาก Preview 5 ให้ลงชื่อเข้าใช้ Sync อีกครั้ง **Remember me on this device** เปิดไว้เป็นค่าเริ่มต้น เมื่อเปิดแอปครั้งถัดไป Preview 6 จะใช้คีย์จาก **Windows Credential Manager** บน Windows หรือ **Keychain** บน Mac เพื่อลงชื่อเข้าใช้กับเซิร์ฟเวอร์อัตโนมัติ

หากใช้เครื่องร่วมกัน ให้เลือก **Off** ก่อนกด **Sign in**

**Sign out** ล้างข้อมูลเข้าสู่ระบบที่บันทึกไว้ สำเนาโน้ตของบัญชียังอยู่ในเครื่อง

## ใช้ WikiLLM Handoff กับ Codex บน Mac

ต้องมี Codex ที่รองรับคำสั่ง `codex plugin` และ curl 8.3 ขึ้นไป

1. เปิด DMG ของ Handoff แล้วเปิด `WikiLLM-Handoff.app` กด **Install for Codex**
2. เมื่อเห็น **Installed** ให้เริ่มแชตใหม่ใน Codex แล้วพิมพ์ “ตรวจสถานะ WikiLLM Handoff” หากยังไม่ได้เชื่อมบัญชีจะแสดง **Not connected**
3. เปิด `~/Applications/WikiLLM Handoff.app` กด **Connect account** กรอกชื่อผู้ใช้ แล้วกด **Paste access key** และ **Connect** ให้ใส่คีย์ในแอปเท่านั้น
4. ลองพิมพ์ “บันทึก Handoff ของโปรเจกต์นี้ลง WikiLLM” แล้วเปิดแชตใหม่และพิมพ์ “เปิด Handoff ล่าสุดของโปรเจกต์นี้”

Handoff เก็บคีย์ใน Keychain แยกจาก Desktop หากต้องการยกเลิกการเชื่อมต่อ ให้กด **Disconnect account** ใน Handoff

## Windows x64 รุ่นออฟไลน์เดิม

หากต้องการรุ่นที่ใช้เฉพาะไฟล์ในเครื่อง ให้เลือก [ตัวติดตั้ง MSI](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-Setup-x64.msi) หรือ [WikiLLM.exe แบบพกพา](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM.exe) แล้วกด **Open folder** เพื่อเลือกโฟลเดอร์ ทั้งสองไฟล์ใช้ [SHA256SUMS.txt](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/SHA256SUMS.txt) สำหรับตรวจสอบไฟล์

## English quick start

Use the download table above for **Preview 6** on macOS or Windows x64. Choose **Local** to open a Markdown folder or **Sync** to sign in. After upgrading from Preview 5, sign in once with **Remember me on this device** enabled. Preview 6 saves your key in Windows Credential Manager or macOS Keychain. The optional **Handoff** plugin connects Codex to your account separately.

[Latest release](https://github.com/Ba5nanas/wikillm-releases/releases/latest) · [MIT license](LICENSE)
