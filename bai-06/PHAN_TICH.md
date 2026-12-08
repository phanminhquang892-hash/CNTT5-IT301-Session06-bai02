# Phân tích và thiết kế: giá cổ phiếu SSI

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả | Trường hợp sai |
|---|---|---|---|
| Thêm giá | Chuỗi số nguyên | Đã thêm phiên n | Lỗi: Giá phải là số nguyên từ 1.000 đến 10.000.000 |
| Xem gần nhất | Số nguyên k | k giá và trung bình làm tròn xuống | k vượt số phiên thì lấy tất cả, k sai báo Lỗi: Số phiên phải là số nguyên dương, rỗng báo chưa có giá |
| Mua bán | Danh sách giá | Phiên mua, bán và lãi | Rỗng, một phiên hoặc không có lãi thì báo không có cách mua bán nào có lãi |
| Đo hiệu năng | Các kích thước mẫu | Thời gian và số byte | Không cần nhập thêm |
| Thoát | 5 | Thông báo tạm biệt | Menu sai báo lựa chọn không hợp lệ |

## 2. Luồng chương trình

- Khởi tạo 10 giá mẫu rồi in menu
- Nhập lựa chọn và gọi hàm tương ứng
- Nếu dữ liệu sai thì in lỗi và quay lại menu
- Chọn 5 thì kết thúc

## 3. Thử mọi cặp và một lượt duyệt

| Cách | Số lần xét lãi | Big-O | 500.000 phiên |
|---|---|---|---|
| Thử mọi cặp | n(n-1)/2 | O(n²) | 124.999.750.000 |
| Một lượt | n-1 | O(n) | 499.999 |

- Giả sử mỗi lần xét mất 0,1 micro giây thì cách cũ mất khoảng 3,47 giờ, cách mới khoảng 0,05 giây, đây chỉ là ước tính
- Lưu vị trí giá thấp nhất trước phiên bán, tính lãi rồi cập nhật giá thấp nhất
- Chỉ cập nhật khi lãi lớn hơn hoặc giá thấp hơn để giữ phiên bán và mua sớm nhất khi bằng nhau
- Bộ nhớ phụ O(1)

| Phiên | Giá | Phiên thấp nhất đến đây | Lãi tốt nhất |
|---|---|---|---|
| 1 | 97500 | 1 | 0 |
| 2 | 98200 | 1 | 700 |
| 3 | 96800 | 3 | 700 |
| 4 | 95400 | 4 | 700 |
| 5 | 99100 | 4 | 3700 |
| 6 | 101300 | 4 | 5900 |
| 7 | 100200 | 4 | 5900 |
| 8 | 102800 | 4 | 7400 |
| 9 | 101900 | 4 | 7400 |
| 10 | 103500 | 4 | 8100 |

Kết quả mua phiên 4, bán phiên 10, lãi 8100 đồng

## 4. Số đo hiệu năng

| n | best_trade (ms) | getsizeof (byte) | Tăng thời gian | Tăng bộ nhớ |
|---|---|---|---|---|
| 50000 | 3.576 | 444376 | - | - |
| 100000 | 7.187 | 800984 | 2.01 | 1.80 |
| 200000 | 14.188 | 1624056 | 1.97 | 2.03 |

- Khi n gấp đôi, thời gian và bộ nhớ list tăng gần gấp đôi
- getsizeof chỉ tính bộ nhớ của list và các tham chiếu, không tính bộ nhớ của từng số nguyên bên trong
- Cần đo lại trên máy cá nhân nếu nộp số liệu của máy mình
