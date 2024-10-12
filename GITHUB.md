##<span style="color: red;"> Push code lên github </span>

### B1: cấu hình thông tin:

git config --global user.name "Tên của bạn" <br> 
git config --global user.email "Email của bạn"

### B2: truy cập vào dự án cục bộ (trên máy)
vd:  cd /c/java/thuchanh189

### B3:  Kết nối repository cục bộ với GitHub <br>
git init <br> 
git remote add origin + link to repository in github

### B4: git add . -> git commit -m "mess"

### B5: push <br> 

git push -u origin master/main

--------------------------------------------------------
## cập nhật code lên respository: 
### Thực hiện : git add .  >  git commit -m "mess"  >  git push
--------------------------------------------------------
## CLONE - lấy code về máy <br>

B1: tạo 1 thư mục mới để Clone Respository, di chuyển tới thư mục đó (cd) <br>
B2: git clone link_to_respository

--------------------------------------------------------
## Branch (Nhánh) <br>

### B1: tạo nhánh mới và chuyển hướng tới nhánh đó: 

git checkout -b ten_branch

### B2: Thêm và commit các thay đổi

git add .  >  git commit -m "hehehe"

### B3: push code lên branche

git push origin ten_branch 