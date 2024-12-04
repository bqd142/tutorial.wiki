I - tạo tài khoản sa của sql sever
<details>
  <summary>Nhấn vào đây để xem đoạn mã</summary>
B1: vào bằng window authentication
B2: chuột phải vào sever -> properti
B3: tại phần security/ server authentication
	-> chọn SQL Sever and Windows Authentication mode -> OK

B4: vào SQL Sever configuration, restart sever 

B5: (làm lại bước 1)
B6: Security -> Logins -> sa -> chuột phải chọn properties
B7: tại general : đổi password
	tại Status: login chọn Enabled
				Permission...... chọn Grant
	-> ok -> chuột phải sa -> refesh
B8: disconnect(biểu tượng X giắc cắm ở trên sever ) rồi đăng nhập lại bằng tài khoản sa mới
</details>
II - Kiểm tra kết nối
+ Tạo 1 project, tại hàm main, xoá main và thay thế bằng:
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