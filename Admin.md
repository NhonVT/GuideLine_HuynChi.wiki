### **Hướng dẫn sử dụng Admin Dashboard**
***
>###  1.Đăng nhập và phân quyền :
* Đăng nhập **lần đầu tiên** : 
  * Khi chưa có tài khoản admin nào, thì lúc đăng nhập lần đầu tiên ( _bất kì email và mật khẩu nào cũng đăng nhập được_ ),  tài khoản này sẽ có quyền cao nhất trong trang này, vì vậy khi đăng nhập lần đầu tiên cần **nhớ kỹ** tài khoản này và **không** chia sẻ tài khoản này. Ta gọi tài khoàn này SU ( Super Admin để phân biệt với các tài khoản admin tạo sau) . Do tài khoản này có phân quyền cao nhất, mất tài khoản này thì mất quyền quản lý trang nếu như không thể chỉnh sửa database. 

  * Nếu mất tài khoản này hãy nhờ người quản lý database reset bảng tài khoản admin để quay trở về như đăng nhập lần đầu tiên vào trang quản lý.

<p align="center">
  <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/first-signin.png">
</p>

* Quản lý tài khoản : 
  * Sau khi đang nhập giao diện sẽ trông như thế này :

  ![](https://screenshotscdn.firefoxusercontent.com/images/81df5d51-0d40-4417-a1d2-ad7f5bf95128.png)

  * Bấm vào tên tài khoản ở góc trên bên phải,sẽ xuất hiện 1 bảng chọn gồm Profile và Logout. Chọn Profile đế xem thông tin tài khoản hay Logout để thoát:


  ![](https://raw.githubusercontent.com/dathanh/hoc-git/master/guide/Screenshot-2018-3-15%20Admin%20Dashboard.png)

  * Sau khi chọn Profile thì sẽ hiện thông tin của admin như sau:

  ![](https://raw.githubusercontent.com/dathanh/hoc-git/master/guide/Screenshot-2018-3-15%20Xem%20Admin%20Users.png)

  * Phần đóng khung màu xanh lá là thông tin tài khoản hiện tại .Chú ý 3 nút được đóng khung đỏ ở trên:
    * **Danh sách** : Liệt kê các tài khoản admin hiện có. Bất kì tài khoản admin nào cũng vào xem được
    * **Chỉnh sửa** : Thay đồi thông tin tài khoản admin hiện tại. Chỉ có **tài khoàn SU** (tài khoản đăng nhập lần đâu tiền) có thể thay thông tin các tài khoản admin khác.
    * **Xoá** : Chỉ có tài khoản SU (tài khoản đăng nhập lần đâu tiền) có thể xoá các tài khoản admin khác.

      * _Khi bấm vào_ **Danh sách** :

       ![](https://raw.githubusercontent.com/dathanh/hoc-git/master/guide/Screenshot-2018-3-15%20Admin%20Users.png)


       1. **Thêm mới** : Chỉ có tài khoản SU có thể tạo ra tài khoản admin khác.
       2. **Tìm kiếm** : Lựa chọn trạng thái để tìm kiếm tài khoản amdin theo trạng thái. Khi bấm Tìm kiếm sẽ lọc các tài khoản admin theo trạng thái **Temporary Locked** , **Suspended** ,**Đang hoạt động**
       3. **Trạng thái** :
          * _Temporary Locked_ : tạm khoá trong vòng 15 phút do đăng nhập sai 5 lần
          * _Suspended_ : bị khoá vô thời hạn do SU quy định
          * _Đang hoạt động_ : tài khoản hoạt động bình thuờng                          
       4. **Last Login** : Lần đăng nhập gần nhất của tài khoản admin
       5. **Edit** : Dùng để thể thay đồi thông tin tài khoản admin đang đăng nhập . Chỉ có **tài khoàn SU**  có thể thay thông tin các tài khoản admin khác.
       6. **View** : Hiển thị thông tin tài khoản admin
       7. **Delete** : Chỉ có tài khoản SU (tài khoản đăng nhập lần đầu tiên) có thể xoá các tài khoản admin khác.
