## 12 Factor Application


|No.| Name | Description |
|:----:|:----:|:----:|
|1. |Codebase| หนึ่ง Codebase ใน Revision control สามารถ deploy ได้หลายอัน
|2. |Dependencies| ต้องระบุว่าใช้ Package และ version เพื่อป้องกันความผิดพลาด
|3. |Configuration| ควรเก็บค่า config แยกไว้ในแต่ละ Environment และขึ้นอยู่กับแต่ละ service และการใช้งาน
|4. |Backing services| ทำ Backing services ให้เป็น attached resources เพื่อให้ระบบยังคงรันได้
|5. |Build / Release / Run| pipeline ควรประกอบด้วย build, release, run
|6. |Processes| การทำงานของแต่ละ Process ให้ทำงานเป็นแบบ Stateless Process ไม่ควรเก็บข้อมูลต่าง ๆ ควรที่จะเก็บเอาไว้ใน Backing service แทน
|7. |Port binding| Self-contained services ควรทำให้สามารถใช้งานได้สำหรับ services อื่นๆ โดยใช้ port เฉพาะ
|8. |Concurrency| หากมีการใช้ทรัพยากรเยอะก็สามารถที่จะ Scale out เพื่อการทำงานแบบขนาน
|9. |Disposability| ควรที่จะ Fast startup และเมื่อต้องการที่จะ Stop service ต้องทำ Graceful shutdown
|10. |Dev / Prod parity| Environments ทั้งหมดควรมีความคล้ายคลึงกันมากที่สุด
|11. |Logs| ควร Logs ออกมาเป็น Stream output แทนการบันทึกลงดิกส์ 
|12. |Admin processes| แยก Command ออกจาก Application หากจำเป็นต้องใช้ สามารถใช้ได้ แต่เมื่อใช้เสร็จก็ควรที่จะแยกหรือลบทิ้งไป