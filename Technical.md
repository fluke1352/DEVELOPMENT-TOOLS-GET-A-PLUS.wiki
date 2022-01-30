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

- Collection นี้ใช้สำหรับเก็บข้อมูลต่างๆ ของแต่ละเกม ได้แก่ img_url, game_id name, description <br><br>
  ![Collection name](https://media.discordapp.net/attachments/933341907982102590/937065095148732456/unknown.png)<br><br>