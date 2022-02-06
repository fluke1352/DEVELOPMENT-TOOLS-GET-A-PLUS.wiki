## User Flow
<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/User-Flow-2.png">
<br>

### 1. หน้าหลัก `Main Page`
เป็นหน้าที่จะแสดงหน้าเกมทั้งหมดที่สามารถสร้างห้องได้ และมี Navigate ให้ผู้ใช้สามารถ ไปหน้าอื่นได้ `ผู้ใช้ต้องทำการเลือก Navigate ขอห้องแชต`

### 2. หน้าห้องแชต `Chat Page`
จะแสดงแชดการสนทานต่างๆ ของ User ใน Webside โดยมีข้อมูล `เวลา` `ชื่อ` `ข้อความ`

## UI Flow
<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Flow-2.png">

### 1. Main Page

<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Main-Page.png">

ขั่นตอนใช้งาน
1. User ต้องทำการกรอก `UserName`
2. กด Navigate ที่รูป `Chat`

### 2. Chat Page

<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Chat-Page.png">

ขั่นตอนใช้งาน
1. พิมพ์ข้อความต่างๆ ที่กล่องข้อความด้านล่าง
2. กด `Enter` หรือ กดรูป `Icon`


## Acceptance Test

| Case No. | Case Name | Case description | Input | Expected result | Test result |
| :--: | :----: | :-------:  | :---: | :-----: | :--: |
| 1 | ผู้ใช้กรอก username | พิมพ์ชื่อทีต้องการเข้าใช้งาน  | {username: JimJim} | เข้าสู่หน้าหลัก | :heavy_check_mark:  |
| 2 | กดเข้าห้องแชตโลก | กดไอคอนรูปข้อความเพื่อเข้าไปยังห้องสนทนา | {name: JimJim} | เข้าห้องสนทนารวมได้ | :heavy_check_mark: |
| 3 | พิมพ์ข้อความ | พิมพ์ข้อความต่างๆ ที่กล่องข้อความด้านล่าง | {message: "สวัสดีครับ"} | มีข้อความแสดงตรงกล่องข้อความ | :heavy_check_mark: |
| 4 | ส่งข้อความ | กด Enter หรือ กดรูป Icon | {message: "สวัสดีครับ"} | มีข้อความของผู้ใช้ไปแสดงในแชตโลก | :heavy_check_mark: |