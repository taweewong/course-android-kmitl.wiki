# Note
### Espresso
```
เป็น library ใช้เขียน Test สำหรับ Android ใน Android Studio สามารถ record test แล้ว generate code ออกมาได้
การเขียน Test อย่างง่ายๆ จะมีหน้าตาประมาณนี้
```
> onView(withId(R.id.button)).check(matches(withText("Hello World!));
```
view ที่มี id R.id.button ให้ check ว่า match กับ text "Hellow World!" หรือไม่
```
> onView(withId(R.id.button)).perform(click());
```
view ที่มี id R.id.button ให้ทำการ click
```