# SimpleMyDot
### Function
* เพิ่มจุดแบบสุ่มตำแหน่งและสีเมื่อกดปุ่ม RANDOM DOT
* ลบจุดทั้งหมดเมื่อกดปุ่ม CLEAR
* เมื่อกดที่หน้าจอจะสร้างจุดสีน้ำเงินตามตำแหน่งที่กด
***

# Note
### MVC
```
Android ใช้ MVC ในการพัฒนา (แต่จะใข้ตัวอื่นก็ได้)
Model: เป็นตัวเก็บ data
View: มีหน้าที่อย่างเดียวคือแสดงผลตาม input ที่เข้ามา
Controller: เป็นส่วนที่จัดการกับคำสั่งจากผู้ใช้
```
### Thread
```
Android จะทำงานทีละอย่างตาม queue ใน Main Thread (UI Thread)
ถ้ามีงานที่ต้องใช้เวลาในการทำเป็น background (Asynchronous) ได้
Asynchronous ที่นิยมคือ RxJava
```
>ps. "AsyncTask กาก แต่ serach google เจอแต่ไอ่เนี่ย" cr. อ.ปุ๋ย

### Tips about Android MVC
```
ตัว controller จะดัก event โดยการ implement interface Listener ของ class ที่จะดัก ถ้าไม่มีก็เขียนเอง
```