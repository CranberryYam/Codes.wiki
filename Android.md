## View
add background_color, border and corner.<br />

<img src="https://github.com/CranberryYam/Codes/blob/master/Andorid/view_3.png" width="400"/><br />
```
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- View background color -->
    <solid
        android:color="@color/happyRed" >
    </solid>

    <!-- View border color and width -->
    <stroke
        android:width="0.5dp"
        android:color="@color/colorBoarder" >
    </stroke>

    <!-- The radius makes the corners rounded -->
    <corners
        android:radius="4dp"   >
    </corners>
</shape>
```
