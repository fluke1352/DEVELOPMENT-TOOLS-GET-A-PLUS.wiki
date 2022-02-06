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

## Acceptance Test

| Case No. | Case Name | Case description | Input | Expected result | Test result |
| :--: | :----: | :-------:  | :---: | :-----: | :--: |
| 1 | ผู้ใช้กรอก username | พิมพ์ชื่อทีต้องการเข้าใช้งาน  | {username: JimJim} | เข้าสู่หน้าหลัก | :heavy_check_mark:  |
| 2 | กดเลือกเกมที่ต้องการสร้างห้อง | กดเลือกเกมที่ User ต้องการสร้างห้อง | {game : Valorant} | เข้าไปยังหน้าแสดงห้องแชต | :heavy_check_mark: |
| 3 | กดปุ่มสร้างห้อง | กดปุ่มสร้างห้องเพื่อสร้างห้องใหม่ | {room: Jirobo#2544} | สร้างห้องสำเร็จ | :heavy_check_mark: |
