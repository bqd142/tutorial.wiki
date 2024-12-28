# I - Khái quát
Một `Custome ListView` bao gồm 5 thành phần chính　<br>
1. Class chứa những thuộc tính mà đối tượng hiển hiện trên `ListView` (cùng mục với `MainActivity`）<br>
2. `Custom Layout` (các dòng tự thiết kế)  (cùng mục với `activity_main.xml`)  <br>
3. `Custom Adapter` (cùng mục với `MainActivity`) <br>
4. 2 class mặc định: `MainActivity` và `activity_main.xml` <br>
thứ tự thực hiện : 1 -> 2 -> 3 -> 4
# II - Triển khai
B1: Tạo class chứa những thuộc tính đối tượng hiển thị trên `ListView` <br>
(Chú ý, thuộc tính đại diện cho Hình ảnh trong thư mục drawable sẽ để kiểu dữ liệu là `int` ) <br>
Sau khi khai báo các thuộc tính, `generate` `contructor` và `setter`, `getter`
vd: 
 ```java
 private String ten, Mota;
 private int Hinh;
```