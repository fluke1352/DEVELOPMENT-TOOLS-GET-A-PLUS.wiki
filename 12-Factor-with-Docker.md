## 12 Factor Application


|No.| Name | Description |
|:----:|:----:|:----:|
|1. |Codebase| หนึ่ง Codebase ใช้สำหรับ Deployment หลายๆตัว
|2. |Dependencies| ต้องมีการระบุversionและแยกออกจากกัน
|3. |Configuration| ควรเก็บค่า config แยกไว้ในแต่ละ Environment
|4. |External services| ทำให้แน่ใจว่า application เชื่อมต่อกับ service แบบ loosely coupled หากเกิดความจำเป็นก็สามารถเปลี่ยนได้อย่างสะดวก
|5. |Build / Release / Run| build, release, run ควรแแยกออกจากกัน
|6. |Processes| ข้อมูลต้องมีการเก็บไว้ใน stateful resources อย่างปลอดภัย
|7. |Port binding| host มีหน้าที่รับผิดชอบในการกำหนดเส้นทางคำขอไปยังแอปพลิเคชั่นที่ถูกต้องผ่านการport mapping
|8. |Concurrency| แต่ละกระบวนการต้องสามรถปรับขนาดได้ และมี internal multiplexing เป็นของตัวเอง
|9. |Disposability| แต่ละ process ของแอปพลิเคชั่นควรจัดการได้
|10. |Dev / Prod parity| Environments ทั้งหมดควรมีความคล้ายคลึงกันมากที่สุด
|11. |Logs| แอปพลิเคชั่นไม่ควรจัดการ log ลงเครื่องแต่ควรเขียนแบบ stdout / stderr
|12. |Admin processes| admin processes ควรถูกมองว่าเป็นกระบวนการแบบ one -off process


### ตัวอย่างDocker image  

Frontend
```
FROM node:16-alpine

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app
COPY package.json . => Factor ที่ 2
COPY package-lock.json . => Factor ที่ 2
RUN npm install

COPY . .

RUN npm run build => Factor ที่ 5
EXPOSE 3000 => Factor ที่ 7
CMD npm run start
```
Backend
```
FROM node:16-alpine
WORKDIR /app

COPY package.json ./ => Factor ที่ 2

RUN npm install --production

COPY . .

EXPOSE 8080 => Factor ที่ 7
CMD [ "node", "server.js" ]
```