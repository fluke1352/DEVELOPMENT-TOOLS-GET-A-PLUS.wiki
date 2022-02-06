## User Flow
<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/User-Flow-1.png">
<br>

### 1. หน้าหลัก `Main Page`
เป็นหน้าที่จะแสดงหน้าเกมทั้งหมดที่สามารถสร้างห้องได้ `ผู้ใช้ต้องทำการเลือกเกมที่ต้องพูดคุย`

### 2. หน้าแสดงห้องแชต `Select Page`
เป็นหน้าที่จะแสดงห้องทั้งหมดของเกมที่ผู้ใช้เลือก โดยจะมีข้อมูล `ชื่อห้อง` `จำนวนคน` `ชื่อของคนที่อยู่ในห้อง`
<b>ผู้ใช้ต้องทำการกดเพื่อเข้าห้องที่ต้องการ</b>

### 3. หน้าห้องสำหรับสนทนา `Room Page`
หน้านี้จะแสดงชื่อผู้ใช้ทั้งหมดที่อยู่ในห้อง โดยมีข้อมูล `สถานะของไมค์` `สถานะของเสียง` `จำนวนคนในห้อง` `ชื่อห้อง`

## UI Flow
<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Flow-1.png">

### 1. Main Page

<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Main-Page.png">

ขั้นตอนใช้งาน
1. User ต้องทำการกรอก `UserName`
2. กดเลือกเกมที่ User ต้องการหาห้อง

### 2. Select Page

<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Select-Page.png">

ขั้นตอนใช้งาน
1. เลือกห้องแชตที่ต้องการ
2. Click ที่ห้อง

### 3. Room Page

<img src="https://raw.githubusercontent.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/main/Assets/Room-Page.png">

- ผู้ใช้สามารถกดเปิด ปิดไมค์ได้
- ผู้ใช้สามารถกดเปิด ปิดเสียงของคนในห้องได้
- ผู้ใช้สามารถกดออกห้องได้ แล้วจะไป

 

# Acceptance Test

| Case No. | Case Name | Case description | Input | Expected result | Test result |
| :--: | :----: | :-------:  | :---: | :-----: | :--: |
| 1 | ผู้ใช้กรอก username | พิมพ์ชื่อทีต้องการเข้าใช้งาน  | {username: JimJim} | เข้าสู่หน้าหลัก | :heavy_check_mark:  |
| 2 | ค้นหาเกมที่ต้องการ | พิมพ์ชื่อเกมที่ต้องการคนหาลงในช่องค้นหา  | "valorant" | แสดงเกมที่ค้นหาถ้าไม่เจอจะแสดงว่าไม่เจอ | :heavy_check_mark:  |
| 3 | เลือกเกมที่ต้องการจะหาเพื่อนเล่นจากหน้าลิสต์เกมทั้งหมด| เลือกเกมที่ต้องการจะหาเพื่อนเล่นจากหน้าลิสต์เกมทั้งหมดโดยการคลิกที่ภาพของเกมเพื่อไปยังหน้าเลือกห้องที่จะเข้าไปเล่น|{id:20}|เข้าหน้าเลือกห้องของเกมที่เลือกได้| :heavy_check_mark: |
| 4 | เลือกห้องที่ต้องการเล่น  | เลือกห้องที่ต้องการเล่นจากห้องทั้งหมด | { room : Jirobo#2541} | เข้าห้องที่เลือกได้ | :heavy_check_mark: |
| 5 | กดเข้าห้องแชตโลก | กดไอคอนรูปข้อความเพื่อเข้าไปยังห้องสนทนา | {name: JimJim} | เข้าห้องสนทนารวมได้ | :heavy_check_mark: |
| 6 | พิมพ์ข้อความ | พิมพ์ข้อความต่างๆ ที่กล่องข้อความด้านล่าง | {message: "สวัสดีครับ"} | มีข้อความแสดงตรงกล่องข้อความ | :heavy_check_mark: |
| 7 | ส่งข้อความ | กด Enter หรือ กดรูป Icon | {message: "สวัสดีครับ"} | มีข้อความของผู้ใช้ไปแสดงในแชตโลก | :heavy_check_mark: |
| 8 | กดเลือกเกมที่ต้องการสร้างห้อง | กดเลือกเกมที่ User ต้องการสร้างห้อง | {game : Valorant} | เข้าไปยังหน้าแสดงห้องแชต | :heavy_check_mark: |
| 9 | กดปุ่มสร้างห้อง | กดปุ่มสร้างห้องเพื่อสร้างห้องใหม่ | {room: Jirobo#2544} | สร้างห้องสำเร็จ | :heavy_check_mark: |


