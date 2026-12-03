# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1.1 Kiểm tra một mã | Mã vận đơn (str), gõ tự do: `jt 8402-1937-52` | `Mã JT8402193752 hợp lệ.` hoặc `Mã JT8402193753 sai chữ số kiểm tra.` | Sai dạng (thiếu/thừa số, không bắt đầu bằng JT, có chữ trong phần số, rỗng): `Lỗi: Mã vận đơn phải gồm JT và 10 chữ số` |
| 1.2 Tính chữ số kiểm tra | 9 chữ số đầu (str) | `Mã đầy đủ: JT2604559019` | Không đủ 9 chữ số hoặc có ký tự khác chữ số: `Lỗi: Cần đúng 9 chữ số` |
| 2. Nhận đơn | Mã (str), người nhận (str) | `Đã nhận JT2604559019 cho Phạm Minh Thư. Có 4 đơn.` | Sai dạng: `Lỗi: Mã vận đơn phải gồm JT và 10 chữ số`; sai chữ số cuối: `Lỗi: Mã vận đơn sai chữ số kiểm tra`; trùng: `Lỗi: Mã JT8402193752 đã được nhận`; người nhận rỗng: `Lỗi: Người nhận không được để trống`. Danh sách không đổi |
| 3. Kiểm tra lô mã | Các mã cách nhau bởi dấu phẩy (str) | `Hợp lệ 2/4 mã.` và `Mã sai: JT12345, JT9999999990` (giữ thứ tự) | Lô rỗng: `Hợp lệ 0/0 mã.`; lô không có mã sai: không in dòng `Mã sai` |
| 4. Xem đơn đã nhận | không | `1. JT8402193752 \| Nguyễn Hoài An` ... mỗi đơn một dòng | không có |
| 5. Thoát | không | `Đã đóng ca nhận hàng. Tạm biệt!` | không có |
| Menu chính | Lựa chọn (str) | | Không phải 1-5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| Menu phụ | Lựa chọn (str) | | Không phải 1, 2: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

```
parcels = make_parcels()
lặp cho đến khi chọn 5:
    in menu chính, đọc lựa chọn
    thử:
        1: đọc lựa chọn phụ
            1: normalize(mã) -> is_valid -> in hợp lệ / sai chữ số kiểm tra
            2: clean(9 chữ số), kiểm tra đúng 9 chữ số -> in JT + 9 chữ số + check_digit
            khác: in "Lựa chọn không hợp lệ."
        2: đọc mã, người nhận -> receive -> in "Đã nhận ... Có <n> đơn."
        3: tách theo dấu phẩy -> invalid_codes -> in Hợp lệ a/n, nếu có mã sai thì in Mã sai
        4: in từng đơn kèm số thứ tự
        5: in lời chào, dừng
        khác: in thông báo lựa chọn sai
    nếu gặp ValueError: in "Lỗi: <thông báo>" và quay lại menu
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| clean | `text == ""` trả về `""` | Làm sạch `text[1:]`; nếu ký tự đầu là dấu cách hoặc gạch ngang thì bỏ, ngược lại ghép ký tự đầu (viết hoa) vào kết quả | Mỗi lần gọi chuỗi ngắn đi 1 ký tự, đến độ dài 0 thì dừng |
| luhn_sum | `digits == ""` trả về 0 | Lấy chữ số cuối (gấp đôi nếu `double`, lớn hơn 9 thì trừ 9) cộng `luhn_sum(digits[:-1], not double)` | Mỗi lần gọi bỏ 1 chữ số cuối, đến chuỗi rỗng thì dừng |
| invalid_codes | `codes == []` trả về `[]` | Lọc phần còn lại `codes[1:]`; nếu mã đầu sai (sai dạng hoặc sai chữ số cuối) thì đưa mã đầu (đã bỏ khoảng trắng hai đầu) lên trước kết quả | Mỗi lần gọi list ngắn đi 1 phần tử, đến list rỗng thì dừng |

Chạy tay luhn_sum("8402193752", False):

| Tầng | Chữ số | Gấp đôi? | Giá trị cộng |
|---|---|---|---|
| 1 | 2 | Không | 2 |
| 2 | 5 | Có | 10 → 1 |
| 3 | 7 | Không | 7 |
| 4 | 3 | Có | 6 |
| 5 | 9 | Không | 9 |
| 6 | 1 | Có | 2 |
| 7 | 2 | Không | 2 |
| 8 | 0 | Có | 0 |
| 9 | 4 | Không | 4 |
| 10 | 8 | Có | 16 → 7 |
| 11 | (chuỗi rỗng) | | 0 (trường hợp cơ sở) |

Tổng: 2 + 1 + 7 + 6 + 9 + 2 + 2 + 0 + 4 + 7 = 40, chia hết cho 10 nên mã đúng.

## 4. Chi phí chép chuỗi khi cắt text[1:]

Với chuỗi n ký tự, lần gọi đầu cắt ra chuỗi n - 1 ký tự, lần sau n - 2, ..., cuối cùng 0 ký tự. Tổng số ký tự phải chép là (n - 1) + (n - 2) + ... + 1 + 0 = n(n - 1) / 2, tức Big-O là O(n²). Với mã vận đơn chỉ khoảng 12 ký tự thì rất nhỏ (66 ký tự), nhưng chuỗi dài gấp 10 lần thì chi phí tăng khoảng 100 lần.
