# WikiLLM Desktop

เปิดและแก้ไขโน้ต Markdown บน Mac และ Windows เลือก **Local** เพื่อทำงานออฟไลน์กับโฟลเดอร์ในเครื่อง หรือ **Sync** เพื่อใช้คลังโน้ตเดียวกันหลายเครื่องผ่านบัญชี WikiLLM

## ดาวน์โหลด

[ดูวิดีโอสาธิต 50 วินาทีบน nuddev.com](https://nuddev.com/showcase/wikillm-0.1.5.mp4) · คำอธิบายบนจอเป็นภาษาอังกฤษ ไม่มีเสียง

| โปรแกรม | ระบบ | ดาวน์โหลด | ตรวจสอบไฟล์ |
| --- | --- | --- | --- |
| WikiLLM Desktop · 0.1.5 | macOS 15+ · Apple Silicon / Intel x86-64-v3 | [Universal DMG](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.5-macOS-Universal.dmg) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.5-macOS-Universal.dmg.sha256) |
| WikiLLM Desktop · 0.1.5 | Windows x64 | [EXE แบบพกพา](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.5-Windows-x64.exe) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.5-Windows-x64.exe.sha256) |

**เลือกไฟล์เดียวตามระบบที่ใช้** Desktop มี Handoff สำหรับ Codex และ Claude Code ในตัวแล้ว

[ตรวจสอบ SHA-256 ทั้งสองไฟล์](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/SHA256SUMS-0.1.5.txt) · [Release และไฟล์รุ่นก่อนหน้า](https://github.com/Ba5nanas/wikillm-releases/releases/tag/desktop-v0.1.1)

## มีอะไรใหม่ใน 0.1.5

- **บล็อกโค้ดในหน้าแก้ไข** พิมพ์ backtick สามตัวตามด้วยชื่อภาษา เช่น `json`, `ts` หรือ `python` แล้วกด Enter ในโหมด **Blocks** โค้ดทั้งชุดจะอยู่ในกรอบเดียวพร้อมชื่อภาษา เลขบรรทัด และสีไวยากรณ์เบื้องต้น กด **+** ด้านซ้ายเพื่อเขียนต่อใต้บล็อก หรือสลับไป **Markdown** เพื่อแก้เครื่องหมายเปิดปิดและชื่อภาษา
- **Mermaid** ดู flowchart และ sequence diagram พื้นฐานในโน้ต กด **Code** เพื่อดูซอร์ส หรือ **Diagram** เพื่อกลับมาดูภาพ ถ้ารูปแบบไม่รองรับ แอปจะแสดงซอร์สไว้
- **แท็บโน้ต** แท็บเรียงชิดซ้ายและปรับจำนวนตามความกว้างหน้าต่าง ปิดแท็บด้านซ้ายแล้วโน้ตที่กำลังอ่านยังเปิดอยู่ ใช้ **Split** เพื่อเทียบสองโน้ต

### ลองกับโน้ตของคุณ

คัดลอกตัวอย่างทั้งหมดไปวางในบรรทัดว่างของ **Blocks** จะเห็นกรอบ JSON และ Mermaid แยกกัน กด **Preview** เพื่อดูแผนภาพ

````markdown
```json
{
  "channel": "preview",
  "users": 120,
  "notify": true
}
```

```mermaid
flowchart LR
  A[Draft] --> B{Approved?}
  B -->|Yes| C[Publish]
  B -->|No| D[Review]
```
````

บรรทัดที่ยาวมากหรือภาษาที่ไม่รู้จักอาจแสดงเป็นข้อความสีเดียว เนื้อหา Markdown ต้นฉบับยังอยู่ครบ

## นำเข้าแชตและใช้งาน Handoff

- **Codex chats** เปิดโฟลเดอร์ Local แล้วเลือกแชตจากแถบซ้าย กด **Exclude** เพื่อตัดข้อความที่ไม่ต้องการ จากนั้นกด **Create draft** ตรวจเนื้อหา ตั้งชื่อ และกด **Save** เพื่อสร้างไฟล์ Markdown
- **Editor** แจ้งเตือนเมื่อไม่ได้ใส่ชื่อ ชื่อซ้ำ หรือใช้ชื่อไฟล์ไม่ได้ ถ้ามีการแก้ไขที่ยังไม่ได้บันทึก แอปจะถามก่อนเปลี่ยนหน้าหรือปิดหน้าต่าง กด **Keep editing** หรือ Esc เพื่อกลับไปเขียนต่อ
- **Workspace** รวมเมนูโฟลเดอร์ การสลับโหมด Handoff และ Credentials ไว้ด้านล่างแถบซ้าย
- **Handoff** ตรวจสถานะการติดตั้งแยกตามแอปเมื่อเปิดหน้าตั้งค่า

การนำเข้าแชตใช้เฉพาะรายการที่มีไฟล์และดัชนีในเครื่อง นำเข้าข้อความผู้ใช้กับคำตอบสุดท้ายที่รองรับ รูปภาพและผลลัพธ์เครื่องมือจะไม่รวมในโน้ต การนำเข้าเป็นสำเนาครั้งเดียว โปรดตรวจข้อมูลส่วนตัวและข้อความที่อาจถูกตัดก่อนบันทึก ระบบซ่อนข้อมูลอ่อนไหวได้เพียงบางรูปแบบ

## การติดตั้ง

- **Mac** เปิด Universal DMG แล้วลาก WikiLLM ไปที่ Applications ใช้ macOS 15 ขึ้นไป บน Apple Silicon หรือ Intel x86-64-v3 ไม่ต้องติดตั้ง Xcode
- **Windows** เก็บไฟล์ EXE แบบพกพาไว้ในโฟลเดอร์ที่จะใช้ประจำ แล้วเปิดไฟล์ได้เลย ถ้าเคยผูก Handoff กับ EXE รุ่นเก่า ให้ตรวจสถานะและกด **Update Handoff** เมื่อแอปแจ้ง

> รุ่นทดลองสำหรับ Mac ลงนามแบบ ad hoc ยังไม่ผ่าน Apple notarization และยังไม่ได้ทดสอบบน Mac จริง macOS อาจบล็อกการเปิดแอป ส่วนไฟล์ Windows ยังไม่มีลายเซ็นดิจิทัลและอาจมีคำเตือนเมื่อเปิดครั้งแรก

## Handoff สำหรับ Codex และ Claude Code

เลือก **Workspace → Handoff** แล้วเลือกแอปที่ต้องการ กดติดตั้งเมื่อสถานะแจ้งว่ายังไม่มีปลั๊กอิน จากนั้นเปิดแชตใหม่ เลือก **Local** เพื่อบันทึกบนเครื่อง หรือเข้าสู่ระบบ Sync แล้วกด **Connect** เพื่อเชื่อมบัญชี Private กับแอปที่เลือก การนำเข้าแชตจากเมนู Codex chats ใช้งานได้โดยไม่ต้องติดตั้ง Handoff

## เปิดคลังโน้ต

- เลือก **Local** แล้วเลือกโฟลเดอร์ที่เก็บไฟล์ Markdown แอปจะจำโฟลเดอร์นี้ไว้
- เลือก **Sync** เพื่อเข้าสู่ระบบโดยไม่ต้องเลือกโฟลเดอร์ การบันทึกในโหมดนี้จะส่ง Markdown ไปยังเซิร์ฟเวอร์ เลือก **Workspace → Sync now** เพื่อรับการแก้ไขจากเครื่องอื่นและส่งงานที่ค้างอยู่
- **Remember me on this device** เก็บคีย์ใน Windows Credential Manager หรือ macOS Keychain หากใช้เครื่องร่วมกัน ให้ปิดตัวเลือกนี้ หากเชื่อม Handoff ไว้ ให้กด **Disconnect** แยกจากการกด **Sign out** สำเนาโน้ตในเครื่องจะยังคงอยู่

## English quick start

[Watch the 50-second demo](https://nuddev.com/showcase/wikillm-0.1.5.mp4). In Blocks, type three backticks followed by a language name and press Enter. Paste your code into a single numbered block with syntax highlighting. Select **+** beside the block to continue below it. Switch to **Markdown** to edit the language or delimiters. Preview supports Mermaid flowcharts and sequence diagrams. Use **Code** and **Diagram** to switch views.

Download WikiLLM Desktop **0.1.5** for Windows x64 or macOS 15+ (Apple Silicon or Intel x86-64-v3). Choose **Local** to work offline or **Sync** to sign in. In Local mode, choose **Codex chats → Create draft** to review a local conversation before saving it as Markdown. Use **Workspace → Handoff** to manage the Codex and Claude Code plugins.

The Windows executable is unsigned. The Mac app is ad hoc signed, has not been notarized by Apple and has not been tested on Mac hardware.

[Latest release](https://github.com/Ba5nanas/wikillm-releases/releases/latest) · [MIT license](LICENSE)
