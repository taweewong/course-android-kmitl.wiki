# SimpleMyDot
### Old Function
* เพิ่มจุดแบบสุ่มตำแหน่งและสีเมื่อกดปุ่ม RANDOM DOT
* ลบจุดทั้งหมดเมื่อกดปุ่ม CLEAR
* เมื่อกดที่หน้าจอจะสร้างจุดสีน้ำเงินตามตำแหน่งที่กด
* แก้ไขสีและขนาดของจุดที่เลือกได้
* แสดงตัวอย่างของการแก้ไขจุดก่อนยืนยัน
* ลบจุดที่เลือกได้
* แชร์รูปภาพของแอปไปที่แอปอื่นได้
### New Function
* แก้ไขตำแหน่งของจุดที่เลือกได้
* สามารถลากจุดได้
* หมุนจอแล้วจุดไม่หาย
### Update Code
* ย้ายการทำงานใน Activity กระจายไปตาม Fragment แทน โดยให้ Activity มีหน้าที่ Control Fragment
***

# Note
### Fragment
```
fragment คือ class ที่ใช้สร้าง dyanmic UI โดยที่ fragment จะต้องถูกฝังลงใน activity 
ในหนึ่ง activity สามารถมี fragment ได้หลายตัว จะสร้างมาใช้เพิ่ม หรือเอาตัวเก่ามา reuse ก็ได้
```
### Create Fragment
```
ในการสร้าง fragment สามารถทำได้สองอย่างคือ การ add กับ replace
- add
    จะทำการเพิ่ม fragment ใหม่ซ้อนทับกันไปเรื่อย ๆ ทำให้ตอนกด back จะย้อนกลับไป fragment ก่อนหน้า
- replace
    จะทำการเอา fragment ใหม่ไปแทนที่ fragment เก่า แล้ว fragment เก่าก็จะหายไป 
    จะย้อนกลับไป fragment ก่อนหน้าไม่ได้
```
code ตัวอย่าง  
ใช้ add `fragmentManager.beginTransaction().add(R.id.fragmentContainer,fragment).commit();`  
ใช้ replace `fragmentManager.beginTransaction().replace(R.id.fragmentContainer,fragment).commit();`
### New Instance
```
การส่งข้อมูลจาก activity เข้าไปใน fragment สามารถส่งได้ทาง method ที่ชื่อว่า newInstance 
โดย fragment จะทำการเก็บข้อมูลที่รับมาไว้ใน argument แล้วเก็บ argument ไว้ใน fragment 
เมื่อ fragment ถูกสร้างจะสามารถดึง argument เพื่อเอาข้อมูลที่เก็บไว้ใน argument มาใช้ได้
```
### Save Instance
```
ในตอนที่ fragment กำลังจะเข้าสู่โหมดทำลายตัวเอง (onDestroy) 
fragment สามารถเก็บข้อมูลไว้ใน Bundle ก่อนที่จะถูกทำลายได้ 
ซึ่งสามารถทำได้ด้วยการ override method ที่ชื่อว่า onSaveInstanceState 
และเมื่อ fragment ถูกสร้างใหม่อีกครั้งก็สามารถ restore ค่าจาก bundle ที่ถูกเก็บไว้ได้
```
### BackStack
```
ตอนที่เรา replace fragment ตัวใหม่ไปทับตัวเก่า fragment ตัวเก่าจะไม่ถูกเก็บค่าไว้และหายสาบสูญไป 
แต่เราสามารถเก็บ fragment ตัวเก่าไว้ได้ด้วยการ addToBackStack จากโค้ดตัวอย่าง
```
code ตัวอย่าง  
`fragmentManager.beginTransaction().replace(R.id.fragmentContainer,fragment).addToBackStack(null).commit();`