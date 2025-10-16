## user story 1:Biến và Kiểu dữ liệu trong PHP

Trong PHP, biến được sử dụng để lưu trữ dữ liệu, và kiểu dữ liệu xác định loại dữ liệu mà biến có thể chứa, chẳng hạn như chuỗi, số nguyên, số thực hoặc mảng. Ví dụ dưới đây thể hiện việc khai báo biến, các phép toán cơ bản và xuất kết quả.

```
public function displayInfo() {
    $name = "Alice"; 
    $score = 95; 
    echo "Học sinh: " . $name; 

    if ($score >= 90) {
        echo " - Điểm xuất sắc!";
    } else {
        echo " - Cố gắng tốt!";
    }
    return view('studentView'); 
}

```
## user story 2:Cấu trúc điều khiển trong PHP

1. Cấu trúc điều khiển là gì trong Coursera PHP
Cấu trúc điều khiển trong PHP quản lý luồng thực thi của chương trình. Chúng bao gồm:

* Cấu trúc điều kiện: if, else, elseif, switch.
* Cấu trúc lặp: for, while, do...while, foreach.
* Đây là nền tảng để quyết định lệnh nào sẽ chạy, bao nhiêu lần, tùy thuộc vào điều kiện.

```
<?php
$age = 20;

// If - else
if ($age >= 18) {
    echo "Bạn đã đủ tuổi trưởng thành.";
} else {
    echo "Bạn chưa đủ tuổi.";
}

// Vòng lặp for
echo "<br>Số từ 1 đến 5: ";
for ($i = 1; $i <= 5; $i++) {
    echo $i . " ";
}

// Foreach
$colors = ["Đỏ", "Xanh", "Vàng"];
echo "<br>Màu sắc: ";
foreach ($colors as $color) {
    echo $color . " ";
}
?>
```
3. Kết quả chạy
Bạn đã đủ tuổi trưởng thành.
Số từ 1 đến 5: 1 2 3 4 5 
Màu sắc: Đỏ Xanh Vàng


## user story 3:Method
1. Nó là gì trong Cousera?
* Method trong PHP là hàm (function) bên trong class.
* Dùng để thực hiện hành động cụ thể, có thể nhận tham số và trả về kết quả.
* Trong OOP PHP, method giúp đóng gói logic liên quan đến một đối tượng.

2. Code cụ thể
```
<?php
class Calculator {
    // Method cộng
    public function add($a, $b) {
        return $a + $b;
    }

    // Method trừ
    public function subtract($a, $b) {
        return $a - $b;
    }
}

$calc = new Calculator();
echo "5 + 3 = " . $calc->add(5, 3);
echo "<br>5 - 3 = " . $calc->subtract(5, 3);
?>
```
3. Kết quả
5 + 3 = 8
5 - 3 = 2


## user story 4:php in web development
* PHP (Hypertext Preprocessor) là ngôn ngữ kịch bản chạy phía server.
* Được dùng rộng rãi để phát triển web động (Dynamic Web).
* Trong Coursera, PHP được giới thiệu như công cụ để:
* * Xử lý form.
* * Làm việc với cơ sở dữ liệu (MySQL).
* * Quản lý session, cookie.
* * Kết hợp với HTML, CSS, JS để làm website hoàn chỉnh.

2. Code cụ thể
```
<!-- form.html -->
<form action="welcome.php" method="post">
  Tên: <input type="text" name="name">
  <input type="submit">
</form>
```
3. Kết quả
Xin chào, Nhung


## user story 5: 
Route là một quy tắc ánh xạ (mapping) giữa một URL mà người dùng gõ vào trình duyệt và hàm xử lý (handler) trong ứng dụng.

Khi người dùng gửi request tới server, framework sẽ dựa vào danh sách routes để biết phải gọi hàm nào hoặc trả về trang nào.
<img width="645" height="453" alt="image" src="https://github.com/user-attachments/assets/e607ebb6-7c05-4480-9e8c-bffb65dedd63" />

## Code
```use App\Http\Controllers\ProductController;
use App\Http\Controllers\CartController;

Route::get('/', [ProductController::class, 'index'])->name('products.index');
Route::get('/products/create', [ProductController::class, 'create'])->name('products.create');
Route::post('/products', [ProductController::class, 'store'])->name('products.store');

Route::get('/cart', [CartController::class, 'index'])->name('cart.index');
Route::get('/cart/add/{id}', [CartController::class, 'add'])->name('cart.add');
```

## user story 6: Controllers
VÍ DỤ:
CartController.php
path: /workspaces/lab/shop-app/app/Http/Controllers/CartController.php
```
   <?php

namespace App\Http\Controllers;
use App\Models\Product;
use App\Models\Cart;
use Illuminate\Http\Request;

class CartController extends Controller
{
    public function index()
    {
        $cart = Cart::all();
        return view('cart.index', compact('cart'));
    }

    public function add($id)
    {
        $product = Product::findOrFail($id);
        $cart = new Cart([
            'session_id' => session()->getId(),
            'product_id' => $product->id,
            'quantity' => 1
        ]);
        $cart->save();
        return redirect()->route('cart.index')->with('success', 'Added to cart!');
    }
}

```
## user story7: View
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
***
