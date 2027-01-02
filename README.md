# WikiLLM Desktop

เปิดและแก้ไขโน้ต Markdown บน Mac และ Windows เลือก **Local** เพื่อทำงานออฟไลน์กับโฟลเดอร์ในเครื่อง หรือ **Sync** เพื่อใช้คลังโน้ตเดียวกันหลายเครื่องผ่านบัญชี WikiLLM

## ดาวน์โหลด

[ดูเดโมการแก้โค้ดจากรุ่น 0.1.6 บน nuddev.com (50 วินาที)](https://nuddev.com/showcase/wikillm-0.1.6.mp4) · คำอธิบายบนจอเป็นภาษาอังกฤษ ไม่มีเสียง

| โปรแกรม | ระบบ | ดาวน์โหลด | ตรวจสอบไฟล์ |
| --- | --- | --- | --- |
| WikiLLM Desktop · 0.1.7 | macOS 15+ · Apple Silicon / Intel x86-64-v3 | [Universal DMG](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.7-macOS-Universal.dmg) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.7-macOS-Universal.dmg.sha256) |
| WikiLLM Desktop · 0.1.7 | Windows x64 | [EXE แบบพกพา](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.7-Windows-x64.exe) | [SHA-256](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/WikiLLM-0.1.7-Windows-x64.exe.sha256) |

**เลือกไฟล์เดียวตามระบบที่ใช้** Desktop มี Handoff สำหรับ Codex และ Claude Code ในตัวแล้ว

[ตรวจสอบ SHA-256 ทั้งสองไฟล์](https://github.com/Ba5nanas/wikillm-releases/releases/download/desktop-v0.1.1/SHA256SUMS-0.1.7.txt) · [Release และไฟล์รุ่นก่อนหน้า](https://github.com/Ba5nanas/wikillm-releases/releases/tag/desktop-v0.1.1)

## มีอะไรใหม่ใน 0.1.7

- **Flowchart Canvas** เลือก **Blocks → Flowchart** เพื่อวาดกล่อง ลากเส้นเชื่อม และซูมบนผืนงาน ดับเบิลคลิกกล่องแล้วลากเลือกข้อความที่ต้องการแก้ บันทึกแผนภาพไว้ในโน้ต Markdown เป็น Mermaid ได้
- **Nearby รุ่นทดลอง** ส่งไฟล์ระหว่างเครื่องบน LAN หรือ Wi-Fi โดยตรง เครื่องรับเลือก **Nearby → Receive** ตรวจโฟลเดอร์แล้วกด **Make visible** เครื่องส่งเลือกอุปกรณ์ที่มีรหัสตรงกันใน **Nearby → Send** เลือกไฟล์แล้วกด **Request to send** เทียบเลข 6 หลักทั้งสองหน้าจอก่อนกด **Accept and save**
- เครื่องรับจะปรากฏให้ค้นหานานสูงสุด 2 นาที ส่งได้ครั้งละหนึ่งไฟล์ขนาดไม่เกิน 16 MiB และไม่เขียนทับไฟล์เดิม หากหาเครื่องไม่พบ ให้ใช้ **Invitation only** และส่งคำเชิญให้ผู้ส่งเป็นการส่วนตัว

> **Nearby ยังอยู่ระหว่างทดสอบ** ไลบรารี TLS ของ Blood ยังไม่ผ่านการตรวจสอบความปลอดภัยอิสระ ใช้เฉพาะไฟล์ทดสอบที่ไม่มีข้อมูลอ่อนไหวบนเครือข่ายที่ไว้ใจได้ ระบบอาจขอสิทธิ์เข้าถึงเครือข่ายภายใน ยังไม่ได้ทดสอบส่งข้าม Windows กับ Mac จริง

## บล็อกโค้ดและ Mermaid

- **เลือกภาษาในบล็อก** กดชื่อภาษาที่มุมซ้ายบนในโหมด **Blocks** แล้วค้นหาด้วยชื่อหรือคำย่อ เช่น `ts`, `py` หรือ `json` เลือกได้ 30 ภาษาและรูปแบบไฟล์ รวมถึง **Plain text** อีกหนึ่งตัวเลือก เปลี่ยนแล้วสีไวยากรณ์จะอัปเดตทันที กด **Undo** เพื่อกลับไปใช้ภาษาเดิม
- **Copy** กดที่มุมขวาบนของบล็อกในหน้าแก้ไข **Preview** หรือหน้าอ่าน เพื่อคัดลอกเฉพาะโค้ดพร้อมย่อหน้าและบรรทัดว่าง เลขบรรทัดและเครื่องหมายเปิดปิดบล็อกจะไม่ติดไปด้วย เมื่อคัดลอกสำเร็จ ปุ่มจะแสดง **Copied**
- **Mermaid** กด **Copy** บนแผนภาพเพื่อคัดลอกซอร์สได้ทันที หรือกด **Code** เพื่อดูซอร์ส แล้วกด **Diagram** เพื่อกลับไปดูแผนภาพ

### ลองกับโน้ตของคุณ

คัดลอกตัวอย่างทั้งหมดไปวางในบรรทัดว่างของ **Blocks** จะเห็นกรอบ JSON และ Mermaid แยกกัน ลองกด **Copy** ที่บล็อก JSON แล้ววางในไฟล์ข้อความ จากนั้นกด **Preview** เพื่อดูแผนภาพ Mermaid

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

Use **Blocks → Flowchart** to draw in a Markdown note. **Nearby** is experimental. Use only non-sensitive test files on trusted LAN or Wi-Fi networks. The TLS library is unaudited. Match the device IDs before requesting a transfer, then check the six digits on both screens before accepting.

[Watch the 50-second demo](https://nuddev.com/showcase/wikillm-0.1.6.mp4). In **Blocks**, type three backticks and press Enter. Paste your code, click **Plain text**, then search for a language such as `json` or `ts`. Press Enter to apply the first result. Use **Copy** in the editor, Preview or reader to copy the code with indentation and blank lines intact. In a Mermaid diagram, **Copy** copies the diagram source.

Download WikiLLM Desktop **0.1.7** for Windows x64 or macOS 15+ (Apple Silicon or Intel x86-64-v3). Choose **Local** to work offline or **Sync** to sign in. In Local mode, choose **Codex chats → Create draft** to review a local conversation before saving it as Markdown. Use **Workspace → Handoff** to manage the Codex and Claude Code plugins.

The Windows executable is unsigned. The Mac app is ad hoc signed, has not been notarized by Apple and has not been tested on Mac hardware.

[Latest release](https://github.com/Ba5nanas/wikillm-releases/releases/latest) · [MIT license](LICENSE)
