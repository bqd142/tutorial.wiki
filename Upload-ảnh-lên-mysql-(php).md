### B1: tại thẻ form, thêm thuộc tính: ```html enctype="multipart/form-data"```
### B2: với ô chọn file ảnh, có thuộc tính: name="txtavatar"
+ Tại controller:
để kiểm tra file đã ảnh đã được chọn hay chưa, sử dụng :```html empty($_FILES['txtavatar']['name']) ``` <br>

+ Sử dụng phương thức move_uploaded_file để chuyển ảnh đã chọn sang thư mục lưu trữ ảnh.  
```html
move_uploaded_file($_FILES['txtavatar']['tmp_name'],'../upload/'.$_FILES['txtavatar']['name']);
```
( LƯU Ý: ```html '../upload/' ``` là đường dẫn tới thư mục lưu trữ ảnh, tuỳ vào vị trí và tên thư mục để thiết lập đường dẫn )
 
+ Lúc này, ```html $_FILES['txtavatar']['name'] ``` là biến chứa đường dẫn tới ảnh trong thư mục lưu trữ

-> thực hiện insert into đường dẫn vào csdl

### B3: khi muốn hiển thị ảnh đã được chọn:

```html
<img class="rounded" width="165px" height="165px" src="../upload/<?php echo$infor['avatar'];?>">
```