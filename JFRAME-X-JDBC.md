## B1: Tạo class SSMS chứa các phương thức xử lý liên quan tới SQL: <br>

*Lưu ý: đổi tên package(viết thường)
<details>
  <summary>Nhấn vào đây để xem đoạn mã</summary>

  ```java
  /*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Class.java to edit this template
 */
package qlgv;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.ResultSetMetaData;
import java.util.Vector;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.table.DefaultTableModel;

public class SSMS {
    public Connection ketnoi(){
        String url="jdbc:sqlserver://localhost:1433;databaseName=QLGV;encrypt=true;trustServerCertificate=true;";
        String username="sa"; 
        String pass="quangdo1402"; 
        try{
            Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver");
            return DriverManager.getConnection(url, username, pass);
        }
        catch(ClassNotFoundException |SQLException e){
            e.printStackTrace();
            return null;
        }   
    }
    public DefaultTableModel Select_all(String sql){
        DefaultTableModel model=new DefaultTableModel(); 
        Connection conn = ketnoi();
        try {
            PreparedStatement ps = conn.prepareStatement(sql);
            ResultSet rs = ps.executeQuery();
            ResultSetMetaData MetaData = rs.getMetaData();
            int ColumnCount = MetaData.getColumnCount();
            for(int i=1;i<=ColumnCount;i++){
                model.addColumn(MetaData.getColumnName(i));    
            }
            model.setRowCount(0);
            while(rs.next()){
                Vector tmp = new Vector();
                for(int i=1;i<=ColumnCount;i++){
                    tmp.add(rs.getString(i));
                }
                model.addRow(tmp);
            }
        } catch (SQLException ex) {
            Logger.getLogger(SSMS.class.getName()).log(Level.SEVERE, null, ex);
        } 
        return model;
    }
    public boolean Excute(String sql){
        Connection conn = ketnoi();
        try {
            PreparedStatement ps = conn.prepareStatement(sql);
            int row=ps.executeUpdate();
            return row > 0;
        } catch (SQLException ex) {
            Logger.getLogger(SSMS.class.getName()).log(Level.SEVERE, null, ex);
            return false;
        }
    }
}

 ```
</details>
## B2: Tạo form - DAL_Class <br>

+ VD: DAL_CHUDE
<details>
  <summary>Nhấn vào đây để xem đoạn mã</summary>

  ```java
  /*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Class.java to edit this template
 */
package qlgv;

import javax.swing.table.DefaultTableModel;

/**
 *
 * @author bqd14
 */
public class DAL_CHUDE extends SSMS{
    private String macd, tencd;

    public DAL_CHUDE() {
    }

    public DAL_CHUDE(String macd, String tencd) {
        this.macd = macd;
        this.tencd = tencd;
    }

    public String getMacd() {
        return macd;
    }
    public DefaultTableModel Select(){
        return super.Select_all("Select * from CHUDE");
    }
    public boolean Insert(DAL_CHUDE cd){
        String sql = "insert into CHUDE values('" +cd.macd +"','" +cd.tencd+"')";
        return super.Excute(sql);
    }
    public boolean Update(DAL_CHUDE cd){
        String sql = "update CHUDE set TENCD = '" +cd.tencd +"' where MACD = '" +cd.macd +"'";
        return super.Excute(sql);
    }
    public boolean Delete(DAL_CHUDE cd){
        String sql = "delete CHUDE where MACD = '" +cd.macd +"'";
        return super.Excute(sql);
    }
}
```
</details>

+ FORM CHUDE.java
<details>
  <summary>Nhấn vào đây để xem đoạn mã</summary>

  ```java
public class CHUDE extends javax.swing.JFrame {
   
 DAL_CHUDE cd = new DAL_CHUDE();
    public CHUDE() {
        initComponents();
        tbchude.setModel(cd.Select());
    }
    
    public void click(){
        int row = tbchude.getSelectedRow();
        String macd = tbchude.getValueAt(row, 0).toString();
        String tencd = tbchude.getValueAt(row, 1).toString();
        txtmachude.setText(macd);
        txttenchude.setText(tencd);    
    }
    private void btdongActionPerformed(java.awt.event.ActionEvent evt) {                                       
        this.dispose();
    }                                      

    private void tbchudeMouseClicked(java.awt.event.MouseEvent evt) {                                     
        click();
    }                                    

    private void btxemActionPerformed(java.awt.event.ActionEvent evt) {                                      
        tbchude.setModel(cd.Select());
    }                                     

    private void btthemActionPerformed(java.awt.event.ActionEvent evt) {                                       
        DAL_CHUDE tmp = new DAL_CHUDE(txtmachude.getText(), txttenchude.getText());
        int a = 0;
        for(int i =0 ; i < tbchude.getRowCount(); i++){
            if(tmp.getMacd().equalsIgnoreCase(tbchude.getValueAt(i,0).toString())) a++;
        }
        if(a==0){
            boolean kq = tmp.Insert(tmp);
            if(kq) JOptionPane.showMessageDialog(null,"Insert success");
            else JOptionPane.showMessageDialog(null,"Insert fail");
        }
        else JOptionPane.showMessageDialog(null,"Ma Chu De da ton tai");
    }                                      

    private void btsuaActionPerformed(java.awt.event.ActionEvent evt) {                                      
        DAL_CHUDE tmp = new DAL_CHUDE(txtmachude.getText(), txttenchude.getText());
        boolean kq = tmp.Update(tmp);
        if(kq) JOptionPane.showMessageDialog(null,"Update success");
        else JOptionPane.showMessageDialog(null,"Update fail");
    }                                     

    private void btxoaActionPerformed(java.awt.event.ActionEvent evt) {                                      
        DAL_CHUDE tmp = new DAL_CHUDE(txtmachude.getText(), txttenchude.getText());
        boolean kq = tmp.Delete(tmp);
        if(kq) JOptionPane.showMessageDialog(null,"Delete success");
        else JOptionPane.showMessageDialog(null,"Delete fail");
    }                                     
 ```
</details>