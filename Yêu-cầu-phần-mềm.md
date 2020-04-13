Welcome to the bnt268 wiki!

- ghi chép + tính tiền sản phẩm với thợ hàng ngày
- REPORT làm mỗi tháng hoặc tại thời điểm bất kỳ
- có 2 mục GIAO và TRẢ
- GIAO có 2 cột: ĐỒ GIAO (optional) + cân nặng bằng chỉ (optional)
- TRẢ có 2 cột: ĐỒ TRẢ (muss) + cân nặng bằng chỉ (optional)
- Roles: DEV, ADMIN và WORKER
- DEV làm tất cả
- ADMIN tạo và sửa Order cũng như OrderItem
- WORKER chỉ đọc Order cũng như OrderItem
- DEV và ADMIN có thể tạo User mới

- các Pages: 
*          /signin
*          /products, /products/create, /products/{productId}/edit
*          /users, /users/create, /users/{userId}/edit
*          /users/{userId}/orders, users/{userId}/orders/create, users/{userId}/orders/{orderId}/edit
*          /users/{userId}/orders/{orderId}/orderitems, users/{userId}/orders/{orderId}/orderitems/create, users/{userId}/orders/{orderId}/orderitems/{orderItemId}/edit
*          /users/{userId}/orders/{orderId}/report

- các Entities: 
*          Order (id: string, orderName: string, orderComment: string, user: User, createdAt: Date)
*          OrderItem(id: string, kind: string, details: Details[], weight: number, order: Order, createdAt: Date)
*          Detail: (product: Product, quantity: number)
*          Product: (id: string, productName: string, productPrice: number, createdAt: Date)