## User Frow
<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/User-Flow-3.png">
<br>

### 1. หน้าหลัก `Main Page`
เป็นหน้าที่จะแสดงหน้าเกมทั้งหมดที่สามารถสร้างห้องได้ `ผู้ใช้ต้องทำการเลือกเกมสร้าง`

### 2. หน้าแสดงห้องแชต `Select Page`
เป็นหน้าที่จะแสดงห้องทั้งหมดของเกมที่ผู้ใช้เลือก โดยจะมีข้อมูล `ชื่อห้อง` `จำนวนคน` `ชื่อของคนที่อยู่ในห้อง`
<b>ผู้ใช้ต้องทำการกดปุ่ม + เพื่อสร้างห้อง</b>

### 3. หน้าแสดงห้องแชต `Select Page (Modal Create)`
เมื่อ User กดปุ่มจะแสดง Modal สำหรับสร้างห้อง โดยต้องใช้ข้อมูล `ชื่อห้อง`

## UI Flow
<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Flow-3.png">

### 1. Main Page

<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Main-Page.png">

ขั่นตอนใช้งาน
1. User ต้องทำการกรอก `UserName`
2. กดเลือกเกมที่ User ต้องการสร้างห้อง

### 2. Select Page

<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Select-Page.png">

ขั้นตอนใช้งาน
1. กดปุ่ม `+`

### 3. Room Page

<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Create-Page.png">

ขั้นตอนใช้งาน
1. กรอกชื่อของห้องที่จะสร้าง

# Acceptance Test

| Case No. | Case Name | Case description | Input | Expected result | Test result |
| :--: | :----: | :-------:  | :---: | :-----: | :--: |
| 1 | สร้างห้องไม่ได้ | สร้างห้องแล้วไม่มีห้องที่สร้างปรากฏ | {room : "ห้องเล่น "} | "แจ้งแตือนว่า " เกิดข้อผิดพลาด " | :heavy_check_mark: |
| 2 | รหัสผ่านไม่ตรง| รหัสผ่านไม่ตรงกับที่ตั้งไว้ | {room: "จิมโรโบ", password:"****" } | แจ้งเตือนว่า "รหัสไม่ถูกต้อง" | :heavy_check_mark:  |
| 3 | ตั้งค่าการเข้าห้อง | ตั้งค่าห้องเป็นแบบส่วนตัวหรือสาธารณะ | {room: "จิมโรโบ", type: "private" } | สามารถกำหนดแบบห้องได้ | :heavy_check_mark: |
| 4 | ไม่เป็นเจ้าของ | สร้างห้องแล้วแต่ไม่ได้เป็นเจ้าของห้องที่ตนเองสร้าง | {room: "จิมโรโบ", owner :"none" } | แจ้งเตือนว่า "คุณไม่ใช่เจ้าของห้อง" | :heavy_check_mark: |
| 5 | สร้างห้องสำเร็จ | สร้างห้องแล้วสามารถเข้าไปได้ | {room : "ห้องเล่น "} | สามารถเข้าห้องแล้วพูดคุยได้ | :heavy_check_mark: |
