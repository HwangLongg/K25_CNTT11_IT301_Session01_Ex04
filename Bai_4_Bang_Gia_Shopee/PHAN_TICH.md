# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

Dòng `prices.sort(reverse=True)` sắp xếp ngay trên danh sách `prices`, làm thay đổi thứ tự sản phẩm trên gian hàng. Cách sửa là `ranked = sorted(prices, reverse=True)` rồi `return ranked[:k]`. Hàm `sorted` tạo một list mới nên list gốc không bị đổi. Bộ nhớ phụ của `top_prices` sau sửa là **O(n)** để chứa bản sao đã sắp xếp (và có thể thêm tối đa k phần tử cho kết quả).

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

`prices.sort(reverse=True)` trả về `None`, nên `ranked` nhận giá trị `None`, đồng thời vẫn làm thay đổi `prices`. Khi chạy `return ranked[:k]`, chương trình báo `TypeError` vì không thể cắt lát `None`.

## 3. Bản sao trong average_price

Dòng `copy = prices[:]` tạo list mới. Nếu gian hàng có 100.000 sản phẩm, chương trình tạo thêm list **100.000 phần tử**. Việc này không cần thiết vì chỉ đọc giá để cộng. Trước khi sửa, bộ nhớ phụ là **O(n)**. Sau khi bỏ bản sao, lặp trực tiếp qua `prices` và dùng một biến `total`, bộ nhớ phụ là **O(1)**.

## 4. ZeroDivisionError và cách sửa

Với list rỗng, `len(copy)` bằng 0 nên `total / len(copy)` là phép chia cho 0, gây `ZeroDivisionError`. Sửa bằng cách kiểm tra `if len(prices) == 0: return None` trước khi tính trung bình.

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

`discounted = prices` không tạo list mới. Cả hai biến cùng trỏ đến một list. Dòng `discounted[i] = discounted[i] * (100 - percent) // 100` sửa trực tiếp các phần tử trong list gốc nên giá niêm yết bị giảm theo.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

Tìm giá nhỏ nhất bằng một biến `lowest`, rồi tính `lowest * (100 - percent) // 100`. Không cần tạo list giá sau giảm vì tất cả sản phẩm được giảm cùng một tỷ lệ, nên sản phẩm có giá ban đầu nhỏ nhất vẫn có giá sau giảm nhỏ nhất (với mức giảm từ 0% đến 100%). Chỉ cần một vài biến đơn nên bộ nhớ phụ là **O(1)**. Với list rỗng, bài không quy định kết quả của hàm này; bản sửa trả `None` để tránh lỗi.

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |

Ở đây n là số sản phẩm trong gian hàng. Hàm `top_prices` cần sắp xếp danh sách, còn hai hàm kia chỉ duyệt danh sách một lần.
