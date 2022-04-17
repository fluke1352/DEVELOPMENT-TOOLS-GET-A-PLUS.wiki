## Docker Security

# สรุปเรื่อง Docker OWASP

## D01 - Secure User Mapping
* การ run application container โดย root จะทำให้มีปัญหาได้ เมื่อ container มีช่องโหว่ hacker ก็จะสามารถเข้าควบคุม container ได้โดยสมบูรณ์
* การป้องกันทำได้หลายวิธี เช่น การเลือกที่จะไม่ใช้ `--privileged` flag เป็นต้น

## D02 - Patch Management Strategy
* ต้องมีการกำหนด policy ในการทำ pacthing ทั้งในกรณีปกติและกรณีฉุกเฉินเสมอ
* หรืออาจเรียกได้ว่า ควรมีการวางแผนรับมือทางด้าน security ไว้อย่างดี

## D03 - Network Segmentation and Firewalling
* กำหนดระดับการเข้าถึงของ container ให้แน่ชัดซึ่งจะต้องมีการวางโครง Network ที่ดี
* ควรมีการตั้ง strict firewall/routing กำหนดว่าใครเข้าถึงตรงไหนได้บ้าง

## D04 - Secure Defaults and Hardening
* ใน container ควรมีแต่สิ่งจำเป็น ยิ่งมีสิ่งไม่จำเป็นมาก attack serface ก็ยิ่งมีมากและจะหาช่องโหว่ยากขึ้น

## D05 - Maintain Security Contexts
* ควรแยกระบบงานหน้าบ้านกับหลังบ้านให้อยู่คนละเเครื่อง เพราะ จะได้จัดการและสังเกตุช่องโหว่ได้ง่าย การจัดการเรื่องความปลอดภัยก็จะง่ายขึ้น

## D06 - Protect Secrets
* การจัดการพวก secrets ให้ดี รัดกุม รวมถึงจำกัดว่าใครบ้างที่จะสามารถดูหรือแก้ไข secrets ได้เพื่อให้ไม่หลุดรอดออกไปสู่คนภายนอก

## D07 - Resource Protection
* ควรใส่ใจเรื่องการป้องกันเกี่ยวกับ resource ของเครื่อง เช่น CPU, RAM อาจจะต้องพิจรณาเรื่อง OOM ถ้าใช้เครื่อง linux

## D08 - Container Image Integrity and Origin
* การใช้ image ควรเป็นตัว image เดิมตั้งแต่การเริ่มจนไปถึง deploy

## D09 - Follow Immutable Paradigm
* ควรกำหนดให้ container ทำงานแบบ Read-Only เพื่อเพิ่มความปลอดภัย

## D10 - Logging
* ไม่ว่าจะทำอะไรก็ควรมีการเก็บบันทึกไว้เสมอ ว่าเกิดอะไรขึ้น เพื่อจะตาม track ได้เมื่อมีปัญหา ควรเก็บไว้นอก container อาจเก็บเป็นแบบรีโมท ก็ได้

### ตัวอย่าง Docker image

Frontend
```
FROM node:16-alpine => ตรงกับ D8 - Container Image Integrity and Origin

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app
COPY package.json .
COPY package-lock.json .
RUN npm install

COPY . .

RUN npm run build
EXPOSE 3000 => ตรงกับ D05 - Maintain Security Contexts
CMD npm run start
```
Backend
```
FROM node:16-alpine => ตรงกับ D8 - Container Image 
WORKDIR /app

COPY package.json ./

RUN npm install --production

COPY . .

EXPOSE 8080 => ตรงกับ D05 - Maintain Security Contexts
CMD [ "node", "server.js" ]
```