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

  <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/after-login-2.png">

  * Bấm vào Logout góc bên phải để đăng xuất:

  <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/after-login.png">

  * Bấm vào Admin User để xem thông tin và quản lý tài khoản:
   <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser.png">
  
  * Sau khi chọn Admin User muốn xem thông tin và quản lý các user hiện tại thì bấm vào mục List Admin Users:
    - Ở mục này ta có thể xem và quản lý (thêm, xóa, sửa) được danh sách tất cả tài khoản user:
      + Với button Active thì cho phép Super Admin không cho user đó sử dụng, Search dùng để tìm kiếm user, và nút tạo mới 1 user admin:
        <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser2.png">
      + Muốn xem thông tin chi tiết của user thì bấm vào biểu tượng này:
        <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser-view.png">
           * Sau khi bấm vào biểu tượng xem thông tin chi tiết của user thì hiện ra giao diện gồm thông tin chi tiết của user đó và những nút chức năng như:
             + Thêm 1 user mới
             + Edit user hiện tại
             + Xóa user hiện tại
             + Nút quay về
         <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser-view-detail.png">
      + Muốn sửa thông tin của user thì bấm vào biểu tượng này:
        <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser-edit.png">
          * Sau khi bấm vào biểu tượng cập nhật thông tin user thì hiện ra giao diện gồm thông tin chi tiết của user và cho phép cập nhật thông tin user, ngoài ra còn có thêm 2 nút chức năng thêm và xóa user:
            <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser.png">
          * Khi bấm active thì user đó được sử dụng, khi bấm vào Locked thì nếu user đó đăng nhập sai quá 5 lần thì tài khoản sẽ tự động khóa:
            <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser.png">
          * Sau khi cập nhật thông tin của user xong thì bấm Update để tiến hành lưu thông tin mới của user
            <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser.png">
      + Muốn xóa user đó thì bấm vào biểu tượng này:
        <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser-delete.png">
         * Khi bấm vào biểu tượng xóa thì sẽ có thông báo hiện lên nếu bấm vào "OK" thì user sẽ được xóa:
            <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser.png">
   * Sau khi chọn Admin User muốn thêm 1 user mới thì bấm Add Admin User:
      * Sau khi điền đầy đủ thông tin của user mới thì bấm Nút Save để lưu-tạo mới user
      * Bấm vào nút Reset thì xóa các thông tin đã điền trong các fields
         <img src="https://github.com/NhonVT/GuideLine_HuynChi/blob/master/guide/adminuser.png">
  
