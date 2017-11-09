# MoneyFlow
### Function
* เพิ่ม/ลบ/แก้ไข รายรับรายจ่าย
* แสดงยอดคงเหลือ
* เปลี่ยนสียอดคงเหลือตามยอดเงินที่เหลือเทียบกับรายรับ
***

# Note
### SQLite
```
ใน android มี database มาให้ใช้สำหรับเก็บข้อมูลลงในเครื่อง เพื่อที่เวลาปิดเปิดแอป
แล้วข้อมูลจะได้ไม่หาย (ยกเว้นลบแอปนะ)
SQLite ใช้งานคล้ายกับ SQL คือใส่โค้ดสำหรับ query สำหรับจัดการ database
แต่ว่าการต่อ database เองสดๆแบบนี้ค่อนข้างมีขึ้นตอน และต้องเสียเวลาจัดการเอง
จึงทำให้เกิดสิ่งที่เรียกว่า Room ขึ้นมา
```

### Room
```
Room เป็น library ที่ใช้ SQLite สำหรับจัดการกับฐานข้อมูล
และช่วยจัดการและลดความซับซ้อนในการทำงานกับ SQLite
โดยที่ Room จะมีส่วนประกอบอยู่ 3 ส่วนคือ
1. Database
2. DAO (Data Acess Object)
3. Entity (POJO model)
```
### Room components
* Database
```
เป็นส่วนที่ใช้ติดต่อกับฐานข้อมูล

@Database(entities = {Model.class}, version = 1) 
public abstract class ModelDatabase  extends RoomDatabase{    
    public abstract ModelDAO modelRoomDAO(); 
}
```
* DAO (Data Access Object)
```
เป็น class ที่รวบรวมคำสั่ง SQLite ที่จะใช้

@Dao public interface ModelRoomDao {    
    @Query("SELECT * FROM table WHERE id > 5")
    List<UserInfo> getAll();

    @Insert
    void insert(Model model);

    @Delete
    void delete(Model model);

    @Update
    void update(Model model);
}

จาก code จะเห็นว่ามี annotation Query ที่ใส่คำสั่ง SQLite ลงไป
ส่วน annotation อื่นในตัวอย่างสามารถส่ง object ที่ต้องการจะ เพิ่ม/ลบ/แก้ไข
ใน database แล้วจากนั้น Room จะจัดการที่เหลือให้ ไม่ต้องมาแกะค่าใน model
เพื่อใส่เข้าไปใน database ...ความสะดวกนี้มัน...
```
* Entity
```
ถ้าให้พูดง่ายๆ มันคือ POJO class ที่เอาไว้เก็บข้อมูล แต่สำหรับ Room แล้ว
มันเหมือนเป็น หัวข้อของ column ในตาราง

@Entity public class User {
    @PrimaryKey(autoGenerate = true)
    private int id;

    @ColumnInfo(name = "name")
    private String name;

    @ColumnInfo(name = "age")
    private String age; 
}
```
### Using Room
```
เริ่มจากติดต่อ database ก่อน

UserDatabase userDB = Room.databaseBuilder(getApplicationContext(),
    UserDatabase.class, MODELDB")
    .fallbackToDestructiveMigration()
    .build()

เตรียม Entity
User user = new User();
user.setName("name");
user.setAge(20);

เมื่อเรียกใช้คำสั่งจาก DAO จะต้องให้ modelDB ไป get DAO ออกมาก่อน
แล้วจึงเรียกใช้ method ใน DAO

userDB.getUserDAO.insert(user); *

*สำคัญมาก เวลากระทำการสักอย่างใน database ไม่สามารถทำใน UI Thread ได้
```