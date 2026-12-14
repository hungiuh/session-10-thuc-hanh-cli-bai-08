# Phân tích và thiết kế: công thức khuyến mãi Haravan

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem giá | Chọn `1` | Công thức và ba dòng sản phẩm: giá gốc -> giá khuyến mãi | Không có lỗi |
| 2. Đổi công thức | Chọn `2`, công thức hậu tố | Chuẩn hóa khoảng trắng và `Đã áp dụng: <công thức>` | Giá âm giữ công thức cũ; công thức lỗi giữ công thức cũ |
| 3. Thử công thức | Chọn `3`, giải pháp 1/2, công thức, giá gốc | `Kết quả: <giá>đ` | Công thức sai/âm không hợp lệ; chia 0; giá gốc không phải số |
| 4. Đo | Chọn `4` | Bảng thời gian hai giải pháp | Không có lỗi |
| 5. Thoát | Chọn `5` | `Đã lưu công thức. Tạm biệt!` | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Tạo `Shop` với công thức `gia`.
2. Xem: tính công thức cho từng sản phẩm bằng `eval_v2`.
3. Đổi: chuẩn hóa công thức, thử `eval_v2` cho từng sản phẩm; nếu kết quả âm thì giữ công thức cũ.
4. Thử: chọn giải pháp, nhập công thức và giá không âm; gọi evaluator tương ứng rồi bắt `ValueError`.
5. Đo: tạo công thức `"gia" + n lần " 1 +"`, gọi hai giải pháp.
6. Thoát hoặc lặp lại khi nhập sai.

## 3. Hai giải pháp

### Giải pháp 1

Duyệt tìm toán tử đầu tiên trong danh sách token. Khi gặp toán tử, lấy hai phần tử đứng trước, tính `apply`, thay ba phần tử bằng kết quả; lặp lại. Với `gia 3 + 2 * 1 - 4 /` và `gia = 1000`:

`[1000,3,+,2,*,1,-,4,/] -> [1003,2,*,1,-,4,/] -> [2006,1,-,4,/] -> [2005,4,/] -> [501]`

Mỗi vòng tìm toán tử và ghép/copy danh sách. Tuy mô hình test kým, số lần duyệt phụ thuộc số toán tử và độ dài còn lại.

### Giải pháp 2

Quét một lần bằng stack. Mỗi số được đẩy vào; gặp toán tử lấy hai số cuối theo thứ tự `a op b`, rồi đẩy kết quả. Với ví dụ trên:

`stack: 1000 -> 1000,3 -> 1003 -> 1003,2 -> 1003,2,1 -> 2006,1 -> 2005,4 -> 501`

Đếm phần tử: duyệt khoảng `n + 1` token và mỗi token O(1); bộ nhớ stack O(n).

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | O(n²) do tìm và ghép lại danh sách; chậm rõ khi n tăng | O(n) một lần quét; nhanh và phù hợp công thức dài |
| Bộ nhớ phụ | O(n) cho danh sách thay thế và các lần ghép | O(n) cho stack |
| Độ dễ đọc | Trực quan theo mô phỏng việc thay thế, hơi rườm rà | Rõ ràng theo luồng hậu tố |
| Dễ bảo trì | Phải xử lý tìm kiếm và thay đổi nhiều vị trí | Tách việc tách token, stack và `apply` |
| Phù hợp công thức dài | Không; công thức 200.001 phần quá chậm | Phù hợp; test 200.001 phần dưới 1 giây |

Phiên bản Python, máy đo:

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 2.50 | 0.31 |
| 2.000 | 8.86 | 0.59 |
| 4.000 | 31.54 | 1.13 |

Khi n gấp đôi, giải pháp 1 tăng khoảng 3.55 lần rồi 3.56 lần; giải pháp 2 tăng khoảng 1.93 lần rồi 1.91 lần.

Lựa chọn và lý do:

Chọn giải pháp 2. Nó có độ phức tạp tuyến tính, bộ nhớ phụ có thể dự đoán, xử lý thứ tự toán hạng/độ ưu tiên hậu tố tự nhiên và vượt test công thức rất dài.
