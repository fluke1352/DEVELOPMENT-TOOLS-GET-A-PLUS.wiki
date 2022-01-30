# Flow 2 : Global Message Chat Room

# Acceptance Test

| Case No. | Case Name | Case description | Input | Expected result | Test result |
| :--: | :----: | :-------:  | :----: | :-----: | :--: |
| 1 | ส่งข้อความไม่ขึ้น | ส่งข้อความไปยังแชตโลกแต่ไม่เด้งขึ้นไป | {message : "สวัสดีครับ"}  | "แจ้งแตือนว่า " เกิดข้อผิดพลาด " |:heavy_check_mark:|
| 2 | กดปุ่มแสดงข้อความ | กดปุ่มแสดงข้อความไม่ขึ้น | {button : "true"} | "แจ้งแตือนว่า " ไม่สามารถแสดงข้อความได้ " | :heavy_check_mark: |
| 3 | ไม่แสดงชื่อผู้ส่ง | ไม่มีชื่อผู้ส่งข้อความนั้นๆ | {message : "สวัสดีครับ" , user: ""} |"แจ้งแตือนว่า " เกิดข้อผิดพลาด "  |:heavy_check_mark: |
| 4 | ส่งข้อความ | ส่งข้อความไปยังแชตโลก | {message : "สวัสดีครับ" , user: "JimJim"} |ข้อความเด้งในแชตโลก | :heavy_check_mark: |