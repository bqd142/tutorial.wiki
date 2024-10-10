## **các bươc để push file lên github: **

### B1: cấu hình thông tin:

git config --global user.name "Tên của bạn" <br>
git config --global user.email "Email của bạn"

### B2: truy cập vào dự án cục bộ (trên máy)
vd:  cd /c/java/thuchanh189

### B3:  Kết nối repository cục bộ với GitHub <br>
git init 
git remote add origin + link to repository in github

### B4: git add . -> git commit -m "mess"

### B5: push: git push -u origin master/main
--------------------------------------------------------
## **Sau khi đã push file lên, từ giờ khi có các thay đổi ở file cục bộ, để cập nhật lên github: **
### Thực hiện : git add .  >  git commit -m "mess"  >  git push
--------------------------------------------------------
## ## PULL - lấy file về máy <br>
b1: tạo 1 thư mục mới để lưu respository, di chuyển tới thư mục dó (cd) <br>
b2: git clone https://github.com/username/repository-name.git
