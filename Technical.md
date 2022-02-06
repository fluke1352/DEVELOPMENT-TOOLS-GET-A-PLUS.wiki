## Fontend

### 	:video_game: Main Page  
1.ออกแบบโดยใช้โปรเเกรม `Figma` โดยจะออกแบบโดยจะมีส่วนแสดงเกมและช่องค้นหา โดยจะมีComponentทั้งหมด 3 Componentโดยจะมี  
* `Input Username`<br>  
![Input username](https://media.discordapp.net/attachments/933341907982102590/939871226468376616/unknown.png)<br/>
* `TopBar`<br>  
![TopBar](https://cdn.discordapp.com/attachments/804035716156883004/937254261568466974/unknown.png)<br/>  
* `SearchBar`<br>  
![SearchBar](https://cdn.discordapp.com/attachments/804035716156883004/937254723164184606/unknown.png)<br/>  
* `CardShowGame`<br>  
![CardShowGame](https://cdn.discordapp.com/attachments/804035716156883004/937281831181623296/unknown.png)<br/>  


2.เขียนcodeโดยใช้ภาษา Javascript และ HTML โดยใช้fram work : `Next.js`  
3.โดยจะTestเรื่องการค้นหาเกมและเลือกเกมที่เเสดง  
4.การDeploy จะใช้เว็บ `vercel`  

### 	:speech_balloon: Select Game Page  
1.ออกแบบโดยใช้โปรเเกรม `Figma` โดยจะออกแบบโดยจะมีส่วนแสดงห้องทั้งหมดของเกมนั้นๆและมีส่วนกดเพื่อสร้างห้องโดยจะมีComponentทั้งหมด 3 Componentโดยจะมี  
* `GameDetail`<br>
![](https://cdn.discordapp.com/attachments/804035716156883004/937281095211311144/unknown.png)<br/>
* `AddNewRoom`<br>
![](https://cdn.discordapp.com/attachments/804035716156883004/937257993475608616/unknown.png)<br/>
* `RoomDetail`<br>
![](https://cdn.discordapp.com/attachments/804035716156883004/937258025243262997/unknown.png)<br/>
2.เขียนcodeโดยใช้ภาษา Javascript และ HTML โดยใช้fram work : `Next.js`  
3.โดยจะTestเรื่องการเข้าห้องที่เลือกทั่งแบบPublicและ Private  
4.การDeploy จะใช้เว็บ `vercel` 
### 	:busts_in_silhouette: Room Page  
1.ออกแบบโดยใช้โปรเเกรม `Figma` โดยจะออกแบบโดยจะมีส่วนแสดงผู้เล่นทั้งหมดในห้องนั้นๆและมีส่วนติดต่อผู้เล่นคนอื่น โดยจะมีComponentทั้งหมด 3 Componentโดยจะมี  
* `Mic`<br>
![](https://cdn.discordapp.com/attachments/804035716156883004/937258965799153694/unknown.png)<br/>
* `Member_name`<br>
![](https://cdn.discordapp.com/attachments/804035716156883004/937259074481963008/unknown.png)<br/>
* `Team_Member`<br>
![](https://cdn.discordapp.com/attachments/804035716156883004/937281307002683403/unknown.png)<br/>
2.เขียนcodeโดยใช้ภาษา Javascript และ HTML โดยใช้fram work : `Next.js`  
3.โดยจะTestส่วนติดต่อผู้เล่นคนอื่น  
4.การDeploy จะใช้เว็บ `vercel`  

### :earth_africa: World Chat Page  
1.ออกแบบโดยใช้โปรเเกรม `Figma` โดยออกแบบโดยแชทจะอยู่ด้านข้างโดยผู้ใช้จะต้องกดปุ่มข้างๆเพื่อแสดงหน้า chat ขึ้นมา โดยจะมีComponentทั้งหมด 2 Componentโดยจะมี  
* `Input Message`<br>
![](https://cdn.discordapp.com/attachments/804035716156883004/937256192005267486/unknown.png)<br/>  
* `Message`<br>
![](https://cdn.discordapp.com/attachments/804035716156883004/937281689670012948/unknown.png)<br/>    
2.เขียนcodeโดยใช้ภาษา Javascript และ HTML โดยใช้fram work : `Next.js`  
3.การTestจะเกี่ยวกับเรื่องการส่งข้อความ  
4.การDeploy จะใช้เว็บ `vercel`  

### :door: Create Chat room  
1.ออกแบบโดยใช้โปรแกรม `Figma` โดยจะออกแบบโดยจะมีปุ่มกดเพิ่มห้องและสามารถกรอกรายระเอียดของห้องนั้นๆได้โดยรายระเอียดจะมีชื่อห้องและไอดีในเกม โดยจะมีComponentทั้งหมด 1 Componentโดยจะมี  
* `CreatePop`<br>
![](https://media.discordapp.net/attachments/645996845457211452/937295977042300988/unknown.png?width=600&height=500)<br> 
2.เขียนcodeโดยใช้ภาษา Javascript และ HTML โดยใช้fram work : `Next.js`  
3.การTestจะเกี่ยวกับเรื่อการเเสดงผลของห้อง  
4.การDeploy จะใช้เว็บ `vercel`  

## Backend

### 🔗 Design API 
* ออกแบบ API ทั้ง Route และรูปแบบ Response ที่จะส่งกลับ
* API ที่จะออกแบบจะประกอบด้วย
    * Game list API ใช้ในหน้าการแสดงลิสต์เกม
    * Room list API ใช้ในการแสดงลิสต์ห้องรวมถึงจำนวนคนที่อยู่ในห้อง
    * Voice Room list API ใช้ในการแสดงผลหน้า voice chat รวมถึงใช้เชื่อมต่อ socket.io ด้วย

### รายละเอียดของ API 

### 🎮 Game lists API

<table width="500px">
<tr>
<th>Routes</th>
<th>Method</th>
<th>Respones From Server</th>
</tr>
<tr>
<td>/gamelists</td>
<td>GET</td>
<td>
<pre>
{
    "id": "102",
    "name": "Valorant",
    "imgURI": "http://example.com",
    "description": "Lorem ipsum blah"
}
</pre>
</td>
</tr>
</table>

### 🏚️ Room list API

<table width="500px">
<tr>
<th>Routes</th>
<th>Method</th>
<th>Respones From Server</th>
</tr>
<tr>
<td>/{ gameid }/rooms</td>
<td>GET</td>
<td>
<pre>
{
    "roomId": "10200",
    "roomName": "JiRoBo",
    "onlineUserInRoom" : 5,
    "isPrivate" : true
}
</pre>
</td>
</tr>
</table>

### 📞 Voice Room API
<table width="500px">
<tr>
<th>Routes</th>
<th>Method</th>
<th>Respones From Server</th>
</tr>
<tr>
<td>/room/{ roomid }</td>
<td>GET</td>
<td>
<pre>
{
    "roomId": "10200",
    "roomName": "JiRoBo",
    "onlineUserList" : [{ "id": "1112" ,"name":"takai" }]
}
</pre>
</td>
</tr>
</table>

### 🧑‍💻 Development
- [ ] Connect to Mongo Database 
- [ ] Coding Rest API Part 
- [ ] Coding Socket Part 

### 🧪 Test
- [ ] API Testing with Postman
- [ ] Intregate Testing with jest
- [ ] Unit Testing with jest

### 🐋 Deploy
- [ ] Deploy on heroku

<br>

## Database

มีการเก็บข้อมูลโดยใช้ Database ในรูปแบบ NoSQL ซึ่งเลือกใช้ MongoDB เพื่อที่จะเก็บข้อมูลให้อยู่ในรูปแบบ JSON

### 📂 Database `Games`<br>

- มีการเข้าถึงข้อมูลเพียง <b> 1 Collection </b><br><br>
  ![Database name](https://media.discordapp.net/attachments/933341907982102590/937065209678409738/unknown.png)<br><br>

### 📋 Collection `Game_info`

- Collection นี้ใช้สำหรับเก็บข้อมูลต่างๆ ของแต่ละเกมที่หน้าเว็บต้องเรียกใช้งาน<br><br>
  ![Collection name](https://media.discordapp.net/attachments/933341907982102590/937065095148732456/unknown.png)<br><br>

### 📝 Document จะมีการเก็บข้อมูลดังนี้

- ข้อมูลที่เก็บอยู่ในแต่ละ Document จะถูกเรียกใช้โดยหน้า `Select game page` `All room page` ในรูปแบบ JSON


<table width="500px">
<tr>
       <th>Field</th>
       <th>Type</th>
       <th>Description</th>
       <th>JSON Syntax</th>
</tr>
<tr>
       <td>img_url</td>
       <td>String</td>
       <td>ค่า url / source ของรูปภาพปกเกม</td>
<td rowspan="4">
<pre>
{
    img_url: "https://valorant-(1).jpg",
    game_id: "1",
    name : "Valorant",
    description : "Valorant is a tactical shooting game."
}
</pre>
</td>
</tr>
<tr>
       <td>game_id</td>
       <td>String</td>
       <td>ID ของเกม</td>
</tr>
<tr>
       <td>name</td>
       <td>String</td>
       <td>ชื่อเกม</td>
</tr>
<tr>
       <td>description</td>
       <td>String</td>
       <td>คำอธิบายตัวเกม</td>
</tr>
</table>

<br>

###  ภาพตัวอย่างการเก็บข้อมูล

โดยจะเห็นได้ว่าการเก็บข้อมูลในรูปแบบ NoSQL ทำให้เกิดความง่ายในการเรียกใช้งาน อีกทั้งสะดวกถ้าหากมีการปรับเปลี่ยนข้อมูลหรือเพิ่มเกมในอนาคต

![Document (JSON)](https://media.discordapp.net/attachments/933341907982102590/937065286312534056/unknown.png?width=987&height=676)
