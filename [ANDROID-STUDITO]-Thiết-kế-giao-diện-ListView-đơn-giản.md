# A - Hiển thị ListView từ ArrayList  

### B1: Tạo giao diện ListView, đặt id  

### B2: Xử Lý trong MainActivity  
1. Tạo đối tượng `ListView`, ánh xạ với `ListView` trong giao diện.  
2. Tạo `ArrayList` chứa dữ liệu hiển thị trên `ListView` (thường là `String`).  
<details>
  <summary>Xem Code</summary>

  ```java
ArrayList<String> ListObject = new ArrayList<>();
        ListObject.add("Toán");
        ListObject.add("Lý");
        ListObject.add("Hoá");

```
</details>

3. Tạo `ArrayAdapter` kết nối với `ArrayList`, đồng thời kết nối `ListView` với `adapter`
<details>
  <summary>Xem Code</summary>

  ```java
ArrayAdapter<String> adapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1,ListObject);
        lsvObject.setAdapter(adapter);

```
</details>

# B - Tạo sự kiện cho nút Thêm/ Sửa / Xoá  
### B1: Tạo event lấy vị trí của item khi nhấn vào `ListView`
1. khai báo biến `int vitri = 0;` (biến toàn cục)
2. Viết phương thức lấy vị trí khi nhấn vào 1 item của `ListView`
<details>
  <summary>Xem Code</summary>

  ```java
lsvObject.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
                vitri = position;
            }
        });

```
</details>

### B2: tạo event khi nhấn các nút Thêm/sửa/xoá
 ```java
btnAdd.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String Object = edtObject.getText().toString();
                ListObject.add(Object);
                adapter.notifyDataSetChanged();
            }
        });

        btnUpdate.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String Object = edtObject.getText().toString();
                ListObject.set(vitri,Object);
                adapter.notifyDataSetChanged();
            }
        });

        btnDelete.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                ListObject.remove(vitri);
                adapter.notifyDataSetChanged();
            }
        });

```