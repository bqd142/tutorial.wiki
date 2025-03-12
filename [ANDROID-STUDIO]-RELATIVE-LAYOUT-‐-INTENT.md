## 1. Căn chỉnh theo lề của RelativeLayout
`android:layout_alignParentTop="true"  ` → Căn đối tượng lên trên cùng
`android:layout_alignParentBottom="true" ` → Căn đối tượng xuống dưới cùng
`android:layout_alignParentLeft="true" ` hoặc android:layout_alignParentStart="true" → Căn về bên trái
`android:layout_alignParentRight="true" ` hoặc android:layout_alignParentEnd="true" → Căn về bên phải
`android:layout_centerHorizontal="true" ` → Căn giữa theo chiều ngang
`android:layout_centerVertical="true" ` → Căn giữa theo chiều dọc
`android:layout_centerInParent="true" ` → Căn giữa cả hai chiều

## 2. Căn chỉnh theo đối tượng khác <br>

`android:layout_above="@id/id_object" ` → Đặt đối tượng phía trên một đối tượng khác
`android:layout_below="@id/id_object" `→ Đặt đối tượng phía dưới một đối tượng khác
`android:layout_toLeftOf="@id/id_object" `→ Đặt đối tượng bên trái một đối tượng khác
`android:layout_toRightOf="@id/id_object" `→ Đặt đối tượng bên phải một đối tượng khác
`android:layout_alignTop="@id/id_object" `→ Canh đỉnh của đối tượng trùng với đối tượng khác
`android:layout_alignBottom="@id/id_object" `→ Canh đáy của đối tượng trùng với đối tượng khác
`android:layout_alignLeft="@id/id_object" `→ Canh trái của đối tượng trùng với đối tượng khác
`android:layout_alignRight="@id/id_object" `→ Canh phải của đối tượng trùng với đối tượng khác