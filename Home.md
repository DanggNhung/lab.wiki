## user story 1:
## user story 2:
## user story 3:
## user story 4:
## user story 5: 
Route là một quy tắc ánh xạ (mapping) giữa một URL mà người dùng gõ vào trình duyệt và hàm xử lý (handler) trong ứng dụng.

Khi người dùng gửi request tới server, framework sẽ dựa vào danh sách routes để biết phải gọi hàm nào hoặc trả về trang nào.
<img width="645" height="453" alt="image" src="https://github.com/user-attachments/assets/e607ebb6-7c05-4480-9e8c-bffb65dedd63" />

## Code
Bán hàng 

## user story 5: Controllers
VÍ DỤ:
SinhvienController.php
path: App\Http\Controllers\MatHangController
```
   <?php 
   namespace App\Http\Controllers;
   use Illuminate\Http\Request;
   class MatHangController extends Controllers
{
   public function hienthiMatHang(){
       return(view('', compact('')));
   }
}
```
## user story6: View
Là phần hiển thị giao diện cho người dùng, trình bày dữ liệu mà controller gửi tới 

```
php artisan make:controller SinhVienController
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class MatHangController extends Controller
{
    public function hienthiMatHang(){
        return(view('',compact()));
    }
}
```