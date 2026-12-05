# Bài 3 — J&T Waybill Check CLI

## Input, output và trường hợp biên

| Chức năng | Input | Output / trường hợp biên |
|---|---|---|
| Kiểm tra một mã | Mã vận đơn có thể viết thường, có dấu cách hoặc `-` | Chuẩn hóa rồi in `Mã <mã> hợp lệ.` hoặc `Mã <mã> sai chữ số kiểm tra.`. Sai cấu trúc in `Lỗi: Mã vận đơn phải gồm JT và 10 chữ số`. |
| Tính chữ số kiểm tra | Đúng 9 chữ số đầu | In `Mã đầy đủ: JT<10 chữ số>`. Nếu không đủ 9 chữ số hoặc chứa ký tự không phải số, in `Lỗi: Cần đúng 9 chữ số`. |
| Nhận đơn | Mã và tên người nhận | Thêm đơn mới nếu mã đúng dạng, checksum đúng, chưa nhận và tên không rỗng. Trường hợp sai lần lượt báo lỗi từ `normalize`, `Mã vận đơn sai chữ số kiểm tra`, `Mã <MÃ> đã được nhận`, `Người nhận không được để trống`; dữ liệu không bị thêm khi lỗi. |
| Kiểm tra lô | Các mã phân cách bằng dấu phẩy | Báo `Hợp lệ <a>/<n> mã.`; chỉ khi có mã sai mới in `Mã sai: ...`, theo thứ tự nhập. Chuỗi rỗng được hiểu là lô 0 mã. |
| Xem đơn | Không có | In số thứ tự, mã và người nhận của từng đơn. |
| Menu / thoát | Lựa chọn 1–5 | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; menu phụ sai: `Lựa chọn không hợp lệ.`; lựa chọn 5 in lời chào và kết thúc. |

## Luồng chương trình

Khởi tạo danh sách mẫu → in menu → xử lý lựa chọn. Mỗi thao tác nghiệp vụ được gọi từ menu và các lỗi đầu vào được bắt tại giao diện để in `Lỗi: ...`, sau đó quay về menu. Việc chuẩn hóa mã luôn xảy ra trước kiểm tra checksum và trước khi nhận đơn.

## Các hàm đệ quy

- `clean(text)`: cơ sở là chuỗi rỗng, trả `""`. Mỗi bước bỏ ký tự đầu nếu là khoảng trắng hoặc `-`, nếu không thì đổi ký tự đó sang hoa; sau đó nối với kết quả của `clean(text[1:])`. Độ dài giảm một nên chắc chắn tới chuỗi rỗng.
- `luhn_sum(digits, double)`: cơ sở là chuỗi rỗng, tổng bằng 0. Mỗi bước lấy chữ số cuối, tùy cờ `double` giữ nguyên hoặc nhân đôi (nếu lớn hơn 9 thì trừ 9), rồi cộng với lời gọi trên phần chuỗi còn lại và đảo cờ. Mỗi bước loại một chữ số.
- `invalid_codes(codes)`: cơ sở là danh sách rỗng, trả `[]`. Mỗi bước kiểm tra mã đầu tiên, đệ quy với `codes[1:]`, rồi ghép mã sai vào đầu kết quả nếu cần. Danh sách ngắn đi một phần tử nên dừng; thứ tự đầu vào được giữ nguyên.

### Chạy tay `luhn_sum("8402193752", False)`

Đọc các chữ số từ phải sang trái; “gấp đôi?” là trạng thái của chữ số hiện tại.

| Chữ số | Gấp đôi? | Giá trị cộng |
|---:|:---:|---:|
| 2 | Không | 2 |
| 5 | Có | 1 (10 − 9) |
| 7 | Không | 7 |
| 3 | Có | 6 |
| 9 | Không | 9 |
| 1 | Có | 2 |
| 2 | Không | 2 |
| 0 | Có | 0 |
| 4 | Không | 4 |
| 8 | Có | 7 (16 − 9) |
| **Tổng** |  | **40** |

### Chi phí sao chép chuỗi trong `clean`

Mỗi lần gọi đệ quy tạo `text[1:]`, lần lượt sao chép `n−1`, `n−2`, …, `1` ký tự; tổng là `(n−1)+(n−2)+…+1 = n(n−1)/2`, tức **O(n²)** ký tự được chép. Các phép nối chuỗi cũng có thể tạo chi phí bậc hai. Độ sâu stack phụ là O(n).
