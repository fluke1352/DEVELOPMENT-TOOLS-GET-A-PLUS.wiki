### Create ephemeral containers
- Dockerfile ที่ดีควรมีสถานะที่ชั่วคราว คือ ตัว container ควรหยุดทำงาน ทำลาย แล้วสร้างใหม่ได้โดยมีการ config ที่ไม่ซับซ้อนและ setup ได้ง่าย

### Decouple applications
- ใน application ควรแยกเป็นหลายๆ container ทำให้ง่ายต่อการ scale และ การ reuse container 
- แต่ละ container ควร contain แค่หนึ่งอย่างเช่น container นึงใช้กับ web application อีกอันนึงใช้กับ database

### Use official images where possible
- การใช้ official images จะมีขนาดไฟล์ที่เล็กช่วยเพิ่มประสิทธิภาพได้
- ช่วยลดเวลาในการ maintainance ได้เนื่องจาก official image        จะมีการอัพเดทพร้อมการแก้ไขปัญหาต่างๆบ่อยๆ

### Use a .dockerignore file
- ใช้ .dockerignore เสมอเพื่อลบไฟล์ที่ไม่จำเป็นใน Docker Container ช่วยลดขนาดของ Docker Image และเพิ่มประสิทธิภาพในการ build

### Avoid installing unnecessary packages.
- ขนาดของ package มีผลต่อระยะเวลาที่ใช้ในการ build และ ขนาดของ image
  ดังนั้นควรเลือกใช้แต่ package ที่จำเป็นในการใช้งาน

### Use multi-stage builds
- multi-stage builds ช่วยลดขนาดของ final image ได้มาก
- ลดขนาด final image ได้โดยไม่ต้องลดจำนวน layer และ file เพราะ image ถูกสร้างขึ้นในระหว่างขั้นตอนสุดท้ายของการ build

### Sort multi-line arguments
- ตอนเขียน dockerfile พยายามเรียงลำดับตัวอักษรเพื่อให้ง่ายต่อการอ่าน
- ทุกครั้งที่เขียนจบ 1 statemaent ให้เติม \ เพื่อให้ง่ายต่อการอ่าน

###  Identify Cacheable Units
- การ run หลายๆคำสั่งเพื่อ install packages จะมีผลกระทบต่อ build process เราจึงควรนำคำสั่งประเภทเดียวกันมาใช้เป็นกลุ่มเดียวกัน เช่น `apt-get update && apt-get install -y` การใช้กลุ่มคำสั่งแบบตัวอย่างก็จะช่วยลด multiple cacheable Units ได้

### Order matters for caching
- ลำดับของการรันคำสั่งมีความสำคัญ​ โดยเราถ้าเรามีการเปลี่ยนแปลงไฟล์หรือแก้ไขคำสั่งใน Dockerfile จะทำให้ Caching ไม่สามารถใช้งานได้ เราจึงควรนำคำสั่งที่มีการเปลี่ยนแปลงบ่อยๆ ย้ายไปอยู่ด้านล่างแทน

### ADD or COPY
- แม้ว่า ADD กับ COPY จะดูคล้ายกันแต่ถ้าเป็นไปได้ควรใช้ COPY มากกว่าเพราะว่า COPY มี transparent มากกว่า ADD ทำให้ง่ายต่อการ track ว่าทำอะไรไปซึ่ง COPY รองรับเพียงแค่การคัดลอก local file ไปที่ container เท่านั้นต่างจาก ADD ที่มี feature อื่นๆในตัวมันเอง
- แต่ในการใช้ COPY ก็ควรดูว่าใช้มากไปมั้ยด้วย

### More specific COPY to limit cache busts
- คำสั่ง COPY ในการก๊อปปี้โค๊ดเข้าไปใน Docker Image ให้เราควรหลีกเลี่ยงการใช้งาน `COPY .` ให้ใช้งานเป็นระบุโฟลเดอร์ที่ต้องการแทนจะดีกว่า เพราะเมื่อเรามีการแก้ไขไฟล์แค่โฟลเดอร์เดียวหรือไฟล์เดียว จะทำให้ Cahcing ไม่สามารถใช้งานได้
 