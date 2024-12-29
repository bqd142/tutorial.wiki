# I - Khái quát
Một `Custome ListView` bao gồm 5 thành phần chính　<br>
1. Class chứa những thuộc tính mà đối tượng hiển hiện trên `ListView` (cùng mục với `MainActivity`）<br>
2. `Custom Layout` (các dòng tự thiết kế)  (cùng mục với `activity_main.xml`)  <br>
3. `Custom Adapter` (cùng mục với `MainActivity`) <br>
4. 2 class mặc định: `MainActivity` và `activity_main.xml` <br>
thứ tự thực hiện : 1 -> 2 -> 3 -> 4
# II - Triển khai
B1: Tạo class chứa những thuộc tính đối tượng hiển thị trên `ListView` <br>
+ chuột phải vào `package dự án -> new -> Java Class`
(Chú ý, thuộc tính đại diện cho Hình ảnh trong thư mục drawable sẽ để kiểu dữ liệu là `int` ) <br>
+ Sau khi khai báo các thuộc tính, `generate` `contructor` và `setter`, `getter`
vd: 
 ```java
 private String ten, Mota;
 private int Hinh;
```
B2: Tạo `Custom Layout` cho các dòng trong `ListView`
+ chuột phải `Layout -> new -> Layout Resource File`
+ thiết kế giao diện theo yêu cầu, đặt id cho các đối tượng
+ `layout_height = wrap_content` <br>

B3: Tạo `Custom Adapter`
+ chuột phải vào `package dự án -> new -> Java Class` -> đặt tên vd: `Adapter_Traicay`
+ extends BaseAdapter, triển khai các abtract class của interface này
+ Khai báo thuộc tính cho class
vd:
 ```java
 Context mycontext;
 int mylayout;
 List<Traicay> Traicaylist;
```
+ Chỉnh sửa các abstract method:
 ```java
@Override
public int getCount() {
    return Traicaylist.size();
}
```

 ```java
@Override
    public View getView(int position, View convertView, ViewGroup parent) {
        LayoutInflater inflater=(LayoutInflater) mycontext.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
        convertView=inflater.inflate(mylayout,null);

        TextView txtTen=(TextView) convertView.findViewById(R.id.textViewTen);
        TextView txtMota=(TextView)convertView.findViewById(R.id.textViewMota);
        ImageView imgHinh=(ImageView) convertView.findViewById(R.id.imageViewHinh);
        Traicay traicay=Traicaylist.get(position);

        txtMota.setText(traicay.getMota());
        txtTen.setText(traicay.getTen());
        imgHinh.setImageResource(traicay.getHinh());


        return convertView;
    }

```

B4: Tại `MainActivity`
+ design gồm 1 `ListView` , đặt id, ánh xạ
+ Tạo  `ArrayList` chứa các đối tượng thuộc class TraiCay -> thêm các đối tượng vào `ArrayList` -> tạo đối tượng `Adapter Custom` -> `setAdapter` cho `ListView`
 ```java
ArrayList<Traicay> List_Traicay = new ArrayList<Traicay>();
List_Traicay.add(new Traicay(R.drawable.bo,"Bo ngon bo re","bo"));
Traicay_adapter adapter = new Traicay_adapter(R.layout.dongtraicay,this,List_Traicay);
lsvTraicay.setAdapter(adapter);
``` 
