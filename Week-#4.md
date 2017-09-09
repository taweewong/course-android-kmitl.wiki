# SimpleMyDot
### Function
* เพิ่มจุดแบบสุ่มตำแหน่งและสีเมื่อกดปุ่ม RANDOM DOT
* ลบจุดทั้งหมดเมื่อกดปุ่ม CLEAR
* เมื่อกดที่หน้าจอจะสร้างจุดสีน้ำเงินตามตำแหน่งที่กด
***

# Note
### Intent
```
intent คือตัวที่เราสามารถสั่งให้ไป request สิ่งที่เราต้องการ เช่น ให้ intent เรียก Activity ใหม่ขึ้นมา
หรือไปเรียกใช้ application อื่นๆ
```
### Intent's type
```
- Explicit: จะเป็น intent แบบเจาะจงว่าจะให้ intent เรียกอะไร
- Implicit: intent แบบนี้จะไม่ถูกระบุชัดเจนว่า intent ต้องไปเรียก component ไหน
  แต่ Android system จะเป็นตัวค้นหาว่ามี component ไหนที่ intent ไปเรียกมาใช้ได้บ้าง
  ถ้ามีหลายตัว Android ก็จะให้เลือกว่าจะใช้ตัวไหน
```
### Intent and Extra
```
เราสามารถส่งข้อมูลไปกับ intent ได้ โดยใช้ extra
extra จะเก็บข้อมูลแบบ Key, Value ตอนที่ส่งข้อมูลผ่าน extra จะต้องใส่ทั้ง key และ value
```
> ps. โดยปกติแล้ว Extra นั้นสามารถส่งได้แค่ data type ธรรมดา เช่น integer float double string boolean etc.
### Pass object through Extra
```
เราสามารถส่งข้อมูลไปกับ intent ได้ โดยใช้ extra
extra จะเก็บข้อมูลแบบ Key, Value ตอนที่ส่งข้อมูลผ่าน extra จะต้องใส่ทั้ง key และ value
```