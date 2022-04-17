# Testing strategies

## Tools
|Test Type|Frontend|Backend|
|:----:|:----:|:----:|
|Unit test|jest|jest|
|Integration test|jest|jest|
|End-to-end test|cypress|cypress|

### Unit test Frontend
เป็นการเทส business logic โดยจะมีทั้งหมด 3 business logic  
1.User กรอกชื่อและชื่อต้องไปโผล่ในทุกๆหน้า  
2.ข้อความของผู้ส่งต้องคนละสีกับผู้อื่น  
3.ตัวกรองต้องถูกต้องตามประเภทของเกม(ีupdate)  

### Integration test Frontend
เป็นการเทสส่วนเชื่อมต่อภายนอกโดยจะเทสการเชื่อมต่อระหว่างFrontend และ Backend

### Unit test Backend
เป็นการเทส business logic โดยจะมีทั้งหมด 2 business logic  
1.เชื่อมต่อกับ Socket Client  
2.การส่ง message  

### Integration test Backend
เป็นการทดสอบ การทำงานของระบบ โดยสร้าง Client มาทำการเชื่อมกับ backend  
1.ต่อ Socket กับ Server  
2.ส่ง Message  
3.ทดสอบการดึงข้อมูลจากฐานข้อมูล(update)

### End-to-end test
เป็นการเทสFlowของระบบตั้งแต่ต้นจนจบโดยมีFlowดังนี้  
1.User กรอกชื่อผู้ใช้งานเข้ามา  
2.User กดปุ่มไปหน้า chat  
3.User พิมพ์ข้อความแล้วกดส่ง  
4.User กด Enter หรือ กดรูป Icon``  