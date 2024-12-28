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

