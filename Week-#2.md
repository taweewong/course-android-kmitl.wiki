# Note
### Linear Layout
```
เรียง view ต่อ ๆ กันไป ตามแนวตั้ง/นอน
ใช้ property weight กับ gravity จัดการเพื่อไม่ให้เป็นปัญหาเวลาเปลี่ยนขนาดจอ
```
### Relative Layout
```
จัด view โดย align กับ
    - Neighborhood
    - Edge Align
```
### Constraint Layout
```
ตัวนี้ทางผู้พัฒนาแนะนำให้ใช้
ตัว view ใน constraint จะต้องมีที่ยึดเหนี่ยวกับ view ตัวอื่น ๆ หรือกับขอบจอ
เมื่อปรับ constraint ทั้งสองข้างเท่ากันจะอยู่ตรงกลาง สามารถปรับ Bias เพื่อเลื่อนไปตามแนวตั้ง/นอน ด้านใดด้านหนึ่ง
```
### Click
```
มี 3 แบบ
1. Anonymous -> เขียน anonymous function ใน class
2. implemnt listener interface -> ให้ class implement View.OnClickListener แล้ว override
3. .xml event handler -> เขียน function าำหรับการ click แล้วไป set function ให้ view ใน .xml
```

