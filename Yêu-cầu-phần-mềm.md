Welcome to the bnt268 wiki!

- ghi chép + tính tiền sản phẩm với thợ hàng ngày
- REPORT làm mỗi tháng hoặc tại thời điểm bất kỳ
- có 2 mục GIAO và TRẢ
- GIAO có 2 cột: ĐỒ GIAO (optional) + cân nặng bằng chỉ (muss)
- TRẢ có 2 cột: ĐỒ TRẢ (muss) + cân nặng bằng chỉ (muss)

- các Pages: 
         /transactions, /transactions/create, /transactions/edit
         /users, /users/create, /users/edit,

- các Entities: 
         Transaction (id: string, details: Details[], weight: number, createdAt: Date)
         Detail: (description: string, quantity: number, price: number)