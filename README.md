# WikiLLM Desktop

จัดการคลังโน้ต Markdown บน macOS และ Windows x64 ใช้ Local แบบออฟไลน์ หรือเลือก Sync ในรุ่น Preview เพื่อเชื่อมกับเซิร์ฟเวอร์

## ดาวน์โหลดสำหรับ Mac

รองรับ macOS 15 ขึ้นไป บน Apple Silicon และ Intel ที่รองรับ x86-64-v3 ไม่ต้องติดตั้ง Xcode

| โปรแกรม | ดาวน์โหลด | ตรวจสอบไฟล์ |
| --- | --- | --- |
| WikiLLM Desktop Preview 6 | [Universal DMG](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.1-macOS-Universal-preview-6.dmg) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.1-macOS-Universal-preview-6.dmg.sha256) |
| WikiLLM Handoff 0.1.1 สำหรับ Codex | [Universal DMG](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-Handoff-0.1.1-macOS-Universal.dmg) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-Handoff-0.1.1-macOS-Universal.dmg.sha256) |

**Desktop** เปิด DMG แล้วลาก WikiLLM.app ไปที่ Applications เลือก **Local** เพื่อเปิดโฟลเดอร์ หรือ **Sync** เพื่อลงชื่อเข้าใช้ หากย้ายจาก Preview 5 ให้ลงชื่อเข้าใช้อีกครั้ง เปิด **Remember me on this device** เพื่อเก็บคีย์ใน Keychain และลงชื่อเข้าใช้อัตโนมัติครั้งถัดไป

**Handoff** ต้องมี Codex ที่รองรับ `codex plugin` เปิด WikiLLM-Handoff.app ใน DMG แล้วกด **Install for Codex** เริ่มแชตใหม่ใน Codex เมื่อต้องการผูกบัญชีให้เปิด WikiLLM Handoff ใน ~/Applications แล้วกด **Connect account** บัญชีนี้แยกจาก Desktop

ทั้งสองแอปลงนามแบบ ad hoc ยังไม่ผ่าน Apple notarization และยังไม่ได้ทดสอบบน Mac จริง Gatekeeper อาจบล็อกการเปิดแอป

## ดาวน์โหลดสำหรับ Windows x64

เลือกรุ่นติดตั้งหรือรุ่นพกพาเพียงอย่างเดียว

| ไฟล์ | วิธีใช้ |
| --- | --- |
| [ตัวติดตั้ง WikiLLM-Setup-x64.msi](https://github.com/Ba5nanas/wikillm-releases/releases/latest/download/WikiLLM-Setup-x64.msi) | ติดตั้งสำหรับผู้ใช้ปัจจุบัน แล้วเปิดจาก Start Menu |
| [รุ่นพกพา WikiLLM.exe](https://github.com/Ba5nanas/wikillm-releases/releases/latest/download/WikiLLM.exe) | เปิดใช้งานได้ทันทีโดยไม่ต้องติดตั้ง |
| [SHA256SUMS.txt](https://github.com/Ba5nanas/wikillm-releases/releases/latest/download/SHA256SUMS.txt) | ใช้ตรวจสอบไฟล์ที่ดาวน์โหลด |

เปิดแอปแล้วกด **Open folder** เพื่อเลือกโฟลเดอร์ Markdown ในเครื่อง รุ่นนี้ยังไม่ซิงก์กับเซิร์ฟเวอร์ ไฟล์ Windows ยังไม่มีลายเซ็นดิจิทัล ระบบอาจแสดงคำเตือน

## Windows x64 downloads

Choose the installer or the portable executable above. Open **WikiLLM**, select **Open folder**, and choose a local Markdown folder. These builds are unsigned and work offline.

[Latest release](https://github.com/Ba5nanas/wikillm-releases/releases/latest) · [All releases](https://github.com/Ba5nanas/wikillm-releases/releases) · [MIT license](LICENSE)
