# MyLazyInstagram
### Function
* แสดงภาพและข้อมูลของ user จาก api
* เปลี่ยน user ได้
* เปลี่ยน layout จาก grid เป็น linear
* กด follow user แต่ละคนได้
***

# Note
### Retrofit
```
เป็น library ที่อำนวยความสะดวกในการทำ Http request ไปยัง api ใช้ร่วมกับ gson หรือ jackson
เพื่อแปลง object เป็น json หรือแปลง json เป็น object
```
### Recycler View
```
Recycler view เป็น component view ที่ Google ทำมาให้ใช้แทนที่การใช้ List view
โดย recycler จะใช้ ViewHolder pattern เป็นตัวจัดการให้ไม่ต้องสร้าง view ใหม่ทุกครั้ง
เมื่อ user scroll app ไปเรื่อยๆ
```
Code:
ในตอนทำ recycler view ต้อง set ค่าหลัก 3 ค่าให้ recycler view คือ
1. LayoutManager
2. Adapter
3. ก้อน data
```
RecyclerView list = findViewById(R.id.list);  
list.setLayoutManager(new GridLayoutManager(this, 3));  //layout
PostAdapter adapter = new PostAdapter(this);  //adapter
adapter.setData(userProfile.getPosts());  //data
list.setAdapter(adapter);  
```
### Adapter
```
เมื่อเราโยนก้อนข้อมูลให้ recycler view หรือ list view ที่จัดการกับ content ที่เลื่อนได้เรื่อยๆ
จะต้องมีตัวกลางที่คอยหยิบข้อมูลจากก้อนข้อมูลมาแล้ว bind ข้อมูลเข้าไปใน card แต่ละตัวของ
recycler view หรือ list view ตัวกลางที่ว่านั่นก็คือ Adapter นั่นเอง
```