## 1. Căn chỉnh theo lề của RelativeLayout
`android:layout_alignParentTop="true"  ` → Căn đối tượng lên trên cùng <br>
`android:layout_alignParentBottom="true" ` → Căn đối tượng xuống dưới cùng <br>
`android:layout_alignParentLeft="true" ` hoặc `android:layout_alignParentStart="true" ` → Căn về bên trái <br>
`android:layout_alignParentRight="true" ` hoặc `android:layout_alignParentEnd="true" `→ Căn về bên phải <br>
`android:layout_centerHorizontal="true" ` → Căn giữa theo chiều ngang <br>
`android:layout_centerVertical="true" ` → Căn giữa theo chiều dọc <br>
`android:layout_centerInParent="true" ` → Căn giữa cả hai chiều <br>

## 2. Căn chỉnh theo đối tượng khác <br>

`android:layout_above="@id/id_object" ` → Đặt đối tượng phía trên một đối tượng khác
`android:layout_below="@id/id_object" `→ Đặt đối tượng phía dưới một đối tượng khác
`android:layout_toLeftOf="@id/id_object" `→ Đặt đối tượng bên trái một đối tượng khác
`android:layout_toRightOf="@id/id_object" `→ Đặt đối tượng bên phải một đối tượng khác
`android:layout_alignTop="@id/id_object" `→ Canh đỉnh của đối tượng trùng với đối tượng khác
`android:layout_alignBottom="@id/id_object" `→ Canh đáy của đối tượng trùng với đối tượng khác
`android:layout_alignLeft="@id/id_object" `→ Canh trái của đối tượng trùng với đối tượng khác
`android:layout_alignRight="@id/id_object" `→ Canh phải của đối tượng trùng với đối tượng khác

## 3. Chuyển đổi giữa 2 màn hình <br>
B1: Tạo 2 activity. <br>
B2: Tạo 2 giao diện, tại mỗi giao diện có 1 button thực hiện nhiệm vụ chuyển đổi giữa 2 màn hình <br>
B3: tại main của mỗi giao diện: ánh xạ, tạo sự kiện khi click vào button <br>
 ```java
Button btnnext;
@Override
protected void onCreate(Bundle savedInstanceState) {
   super.onCreate(savedInstanceState);
   setContentView(R.layout.activity_main);
   btnnext =(Button) findViewById(R.id.buttonNext);
   btnnext.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View v) {
           Intent mh2 = new Intent(MainActivity.this, mh2.class);
           startActivity(mh2);
       }
   });
}
```

