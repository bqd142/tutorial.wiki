## B1: tạo Form, đặt tên cho các đối tượng của form.
## B2: tạo 1 class, chứa các thuộc tính là các cột của bảng
## b3: tại main của JFRAME:
+ khơi tạo biến toàn cục: 
```java
    ArrayList<SV> dssv = new ArrayList<SV>();
    DefaultTableModel model = new DefaultTableModel();
```
+ Tại Contructor: thêm các column
vd 
```java
public GUIdssv() {
        initComponents();
        model.addColumn("MSV");
        model.addColumn("Hoten");
        model.addColumn("GPA");
    }
```
+ Tạo event click table: <br>
vd:
```java
  public void clickTable() {
        int Row = txttable.getSelectedRow();
        String msv = (String.valueOf(txttable.getValueAt(Row, 0)));
        String ten = (String.valueOf(txttable.getValueAt(Row, 1)));
        String gpa = (String.valueOf(txttable.getValueAt(Row, 2)));
        txtmsv.setText(msv); txtname.setText(ten); txtgpa.setText(gpa);
    }
```
## B4: code cho các chức năng thêm / sửa / xoá / xem <br>
### **vd: thêm**
```java
 private void txtaddActionPerformed(java.awt.event.ActionEvent evt) {//GEN-FIRST:event_txtaddActionPerformed
        SV ob = new SV(txtmsv.getText(),txtname.getText(),Float.parseFloat(txtgpa.getText()));
        dssv.add(ob);
        txtmsv.setText("");
        txtname.setText("");
        txtgpa.setText("");
    }
```
### **vd: xem**
```java
 private void txtseeActionPerformed(java.awt.event.ActionEvent evt) {//GEN-FIRST:event_txtseeActionPerformed
        model.setRowCount(0);
        for(SV ob:dssv){
            String msv=ob.getMSV();
            String name=ob.getHoten();
            float gpa = ob.getGPA();
            model.addRow(new Object[]{msv,name,String.valueOf(gpa))};
        }
        txttable.setModel(model);
    }
```

### **vd: Xoá**
```java
 private void txtdeleteActionPerformed(java.awt.event.ActionEvent evt) {                                          
        for(SV ob : dssv){
            if(ob.getMSV().equalsIgnoreCase(txtmsv.getText()))
                dssv.remove(ob);
        }
    } 
```
### **vd: Sửa**
```java
     private void txtsuaActionPerformed(java.awt.event.ActionEvent evt) {                                       
        int SL_row = txttable.getSelectedRow();
        dssv.remove(SL_row);
        SV ob = new SV(txtmsv.getText(),txtname.getText(),Float.parseFloat(txtgpa.getText()));
        dssv.add(SL_row, ob);
        txtmsv.setText("");
        txtname.setText("");
        txtgpa.setText("");
    }     
```


# EXTRA
+ thiết lập event khi chọn giá trị trong combobox 
```java
 private void cbbActionPerformed(java.awt.event.ActionEvent evt) {                                    
        String cbb_sl = cbb.getSelectedItem().toString();
        switch(cbb_sl){
        case "Item 1":
            txt.setText("text 1");
            break;
        case "Item 2":
            txt.setText("text 2");
            break;   
        }
    }     
```