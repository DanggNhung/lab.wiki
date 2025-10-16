# Sprint 4
## user story 8: Model Database
Trong Laravel, Model trong database là thành phần đại diện cho một bảng trong cơ sở dữ liệu. Nó đóng vai trò trung gian giữa cơ sở dữ liệu và logic ứng dụng
Laravel sử dụng Eloquent ORM (Object Relational Mapping) để quản lý Models

code của model OrderItem
```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class OrderItem extends Model
{
    use HasFactory;

    protected $fillable = [
        'order_id',
        'product_id',
        'quantity',
        'price',
    ];

    // Mỗi item thuộc về một order
    public function order()
    {
        return $this->belongsTo(Order::class);
    }

    // Mỗi item tương ứng với một product
    public function product()
    {
        return $this->belongsTo(Product::class);
    }
}

```
## User story 9
### Định nghĩa
ORM (Object–Relational Mapping) là kỹ thuật giúp ánh xạ bảng trong cơ sở dữ liệu thành class và mỗi dòng dữ liệu thành object. Ta có thể thao tác với dữ liệu bằng object thay vì SQL giúp code ngắn gọn, dễ hiểu, an toàn.

### Code
## User story 10
CRUD là tập hợp bốn thao tác cơ bản khi làm việc với dữ liệu trong một hệ thống: Create để tạo mới, Read để đọc hoặc truy vấn, Update để chỉnh sửa, và Delete để xóa dữ liệu. Đây là những chức năng nền tảng, gần như ứng dụng nào có cơ sở dữ liệu cũng phải hỗ trợ

Code trong dự án:
