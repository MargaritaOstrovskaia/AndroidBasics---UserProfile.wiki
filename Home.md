### How to make an ImageView with rounded corners?
In folder `res/drawable` add resource `frame.xml`
```xml
<shape xmlns:android="http://schemas.android.com/apk/res/android" android:shape="rectangle">
    <solid android:color="#00ffffff" />
    <padding android:left="6dp"
        android:top="6dp"
        android:right="6dp"
        android:bottom="6dp" />
    <corners android:radius="12dp" />
    <stroke android:width="8dp" android:color="#ffffffff" />
</shape>
```
In `res/layout/activity_main.xml` block of code:
```java
            <FrameLayout
                android:id="@+id/frame"
                android:layout_width="48dp"
                android:layout_height="48dp" >

                <ImageView
                    android:id="@+id/photo"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent"
                    android:layout_margin="8dp" />

                <ImageView
                    android:src="@drawable/frame"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent" />

            </FrameLayout>
```