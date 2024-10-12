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
## **cập nhật code lên respository: **
### Thực hiện : git add .  >  git commit -m "mess"  >  git push
--------------------------------------------------------
## ## CLONE - lấy code về máy <br>
B1: tạo 1 thư mục mới để Clone Respository, di chuyển tới thư mục đó (cd) <br>
B2: git clone link_to_respository
