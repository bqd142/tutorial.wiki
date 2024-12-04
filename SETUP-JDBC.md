
[file jar kết nối jdbc](https://drive.google.com/drive/folders/10Gkrfx8VCY8jKoulfeuML79RYOtJTLEt) <br>
# I - tạo tài khoản sa của sql sever
<details>
  <summary>Nhấn vào đây để xem đoạn mã</summary>
B1: vào bằng window authentication <br>
B2: chuột phải vào sever -> properties <br>
B3: tại phần security/ server authentication <br>
     -> chọn SQL Sever and Windows Authentication mode -> OK <br>
B4: vào SQL Sever configuration, restart sever <br>
B5: (làm lại bước 1) <br>
B6: Security -> Logins -> sa -> chuột phải chọn properties <br>
B7: tại general : đổi password <br>
	tại Status: login chọn Enabled <br>
	    Permission...... chọn Grant <br>
	-> ok -> chuột phải sa -> refesh <br>
B8: disconnect(biểu tượng X giắc cắm ở trên sever ) rồi đăng nhập lại bằng tài khoản sa mới
</details>

# II - Thiết lập TCP/IP port
<details>
  <summary>Nhấn vào đây để xem đoạn mã</summary>
B1: Vào SQL Sever configuration <br>
B2: SQL Sever Network Configuration <br> 
B3: tại TCP/IP -> nhấn đúp chuột <br> 
B4: tại enabled chuyển thành yes <br>
    tại IP Addresses : IP ALL / TCP Port chuyển thành 1433 <br>
    -> apply -> ok -> ok <br>
B5: Vào SQL Sever Services -> khởi động lại sever  <br>
</details>

# III - Kiểm tra kết nối
Tạo 1 project, tại hàm main, xoá main và thay thế bằng:
<details>
  <summary>Nhấn vào đây để xem đoạn mã</summary>

  ```java
public class connect {
        public static Connection connect(){
            String url="jdbc:sqlserver://localhost:1433;databaseName=QLKS;encrypt=true;trustServerCertificate=true;";
            String username="sa"; 
            String pass="1"; 
            try{
                Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver");
                return DriverManager.getConnection(url, username, pass);
            }
            catch(ClassNotFoundException |SQLException e){
                e.printStackTrace();
            } 
        return null;
        }
    }
    public static void main(String[] args) {
       Connection conn = connect.connect();
       if (conn != null) {
            System.out.println("ket noi thanh cong!");
            try {
                conn.close(); // Đóng kết nối
            } catch (SQLException e) {
                e.printStackTrace();
            }
        } else {
            System.out.println("ket noi that bai!");
        }
    }
 
```
</details>
(Lưu ý đổi database, user name, pass...)