## 🧑‍💻 Our Versioning Strategy

พวกเราเลือกใช้ versioning strategy แบบ semantic versioning ทั้งใน frontend และ backend โดยใช้ plug-in ของ Jenkins ในการทำ versioning แบบอัตโนมัติ

### 🤔 What is Sementic Versioning

Sementic Versioning คือรูปแบบการกำหนด version ของ software ที่กำลังถูก release โดยมีชุดตัวเลข 3 หลักในการบอก version เช่น 1.1.3 ซึ่งสามารถแปลความหมายของแต่ละหลักได้ดังนี้

_**Major (ตัวเลขหน้าสุด)**_

คือ version ที่บ่งบอกว่ามีการเปลี่ยนแปลงครั้งใหญ่ ที่ Incompatible กับ version ปัจจุบัน เป็นการเปลี่ยนแปลงครั้งใหญ่ เช่น API ถูกลบไปเลย หรือ เปลี่ยนวิธีการเรียกใหม่

_**Minor (ตัวเลขตรงกลาง)**_

คือ version ที่บ่งบอกว่ามีการเปลี่ยนแปลง หรือเพิ่มสิ่งใหม่เล็กน้อยที่ไม่กระทบของเดิม (Main function) ยังสามารถทำงานร่วมกับของที่มีอยู่ปัจจุบันได้เป็นอย่างดี

_**Patch (ตัวเลขตรงท้ายสุด)**_

คือ version ที่บ่งบอกว่ามีการอัพเดทเล็กน้อย เช่น การอัพเดทเพื่อแก้บั๊ก

### 🤔 Why we use Sementic Versioning

การทำ Sementic Versioning เป็นสิ่งที่เข้าใจง่ายและเป็นสากล สามารถบ่งบอกความเปลี่ยนแปลงของ software ได้ชัดเจน ทำให้สามารถติดตามได้ว่าเราแก้โค้ดไปในระดับไหนในตอนที่ release และพัฒนา

### 🤖 Auto Semantic Versioning

ในขั้นตอนการกำหนด version เราจะทำเเบบอัตโนมัติโดยอิงตัวเลข version จาก git tags โดยใช้ plug-in จาก Jenkins ในการทำ ซึ่งเราต้องมีการตั้งค่าเพิ่มเติมในส่วนของ script ที่ใช้ในการ deploy ด้วย จากการที่ทำ auto versioning ทำให้สามารถสรุปข้อดีข้อเสียได้ดังนี้