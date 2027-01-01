# Phân tích và thiết kế: đếm bước tìm giá vé Traveloka

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách | Không nhập | In danh sách giá, cuối dòng `Có <n> chuyến` | Không có bẫy dữ liệu |
| 2. Tìm một giá | Chuỗi số nguyên 1..99999 | `Giá <g>: tuần tự <kết quả> sau <a> bước \| nhị phân <kết quả> sau <b> bước` | Sai kiểu/ngoài miền: `Lỗi: Giá vé phải là số nguyên từ 1 đến 99999` |
| 3. Bảng xấu nhất | 2..6 kích thước, đầu 1..1.000.000, sau gấp đôi | Mỗi dòng `n = <n> \| tuần tự <a> bước \| nhị phân <b> bước`; dòng gấp đôi cuối | Sai số lượng: `Cần từ 2 đến 6 kích thước`; đầu sai: `Kích thước đầu phải là số nguyên từ 1 đến 1000000`; sau không gấp đôi: `Mỗi kích thước phải gấp đôi kích thước trước: cần <n>` |
| 4. Thoát | Không nhập | `Tạm biệt!` | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. In menu, đọc lựa chọn.
2. Chọn 1: lấy `make_prices()`, in từng giá cách nhau bởi dấu cách, rồi in số chuyến.
3. Chọn 2: đọc chuỗi, `parse_price`; lỗi thì in `Lỗi:` và quay lại menu. Hợp lệ thì chạy tuần tự và nhị phân trên cùng danh sách, dùng `place()` để đổi `-1` thành `không có`, đổi chỉ số 0-based thành vị trí 1-based.
4. Chọn 3: đọc chuỗi kích thước, `parse_sizes`; lỗi thì in `Lỗi:` và quay lại. Hợp lệ thì `step_table`, in từng dòng. Với hai dòng cuối, tính tỉ lệ tuần tự `cuối / trước` và số bước nhị phân thêm `cuối - trước`.
5. Chọn 4: in `Tạm biệt!` và dừng.
6. Lựa chọn khác: in thông báo menu sai, quay lại.

Mã giả:
```text
while true:
    show_menu()
    choice = input().strip()
    if choice == "1": ...
    else if choice == "2": parse_price; two searches
    else if choice == "3": parse_sizes; step_table; two-last ratio
    else if choice == "4": print goodbye; break
    else: print invalid choice
```

Các bẫy:
- Giá trùng: `linear_steps` dừng ở phần tử đầu tiên; `binary_steps` vẫn dịch `hi` khi `prices[mid] >= target`, nên giữ cận trái.
- Không có giá: tuần tự xem hết; nhị phân kết thúc `lo == hi` rồi kiểm tra phần tử đó có bằng target không.
- Rỗng: cả hàm trả `(-1, 0)`.
- Một phần tử: tuần tự 1 bước; nhị phân 1 vòng.
- Kích thước 1.000.000: tạo danh sách và tìm trong giới hạn; không dùng hàm tìm có sẵn.

## 3. Chạy tay binary_steps

| Giá cần tìm | Bước | lo | hi | mid | prices[mid] | Nhánh |
|---|---|---|---|---|---|---|
| 1250 | 1 | 0 | 10 | 5 | 1250 | `>=` -> hi=5 |
| 1250 | 2 | 0 | 5 | 2 | 950 | `<` -> lo=3 |
| 1250 | 3 | 3 | 5 | 4 | 1250 | `>=` -> hi=4 |
| 1250 | 4 | 3 | 4 | 3 | 1120 | `<` -> lo=4 |
| 1250 | kết thúc | 4 | 4 | - | - | `lo == hi`, trả vị trí 4 (vị trí 5) |
| 1000 | 1 | 0 | 10 | 5 | 1250 | `>=` -> hi=5 |
| 1000 | 2 | 0 | 5 | 2 | 950 | `<` -> lo=3 |
| 1000 | 3 | 3 | 5 | 4 | 1250 | `>=` -> hi=4 |
| 1000 | 4 | 3 | 4 | 3 | 1120 | `>=` -> hi=3 |
| 1000 | kết thúc | 3 | 3 | - | - | `prices[3]=1120 != 1000`, trả -1 |

## 4. Vì sao ra vị trí đầu tiên

Khi `prices[mid] < target`, mọi phần tử từ `0` đến `mid` đều nhỏ hơn target, nên cận trái mới là `mid + 1`. Khi `prices[mid] >= target`, phần tử `mid` có thể là target hoặc lớn hơn; vì cần vị trí đầu tiên, không được bỏ `mid`, nên `hi = mid`. Sau vòng lặp, `lo == hi` là cận trái đầu tiên có giá không nhỏ hơn target. Nếu `prices[lo] == target`, đó là vị trí đầu tiên; nếu không thì target không có.

Nếu đổi điều kiện thành `prices[mid] <= target`, nhánh `<=` dịch `lo = mid + 1` cả khi `prices[mid] == target`. Khi đó thuật toán tìm cận phải/đầu sau target, không còn vị trí đầu tiên; với dữ liệu mẫu tìm 1250 sẽ trả vị trí 7 (index 6), tức lần xuất hiện cuối cùng. Với target không có, nó có thể trả vị trí chèn sau target.

## 5. Bảng số bước và kết luận độ phức tạp

| n | Tuần tự | Nhị phân |
|---|---|---|
| 1000 | 1000 | 9 |
| 2000 | 2000 | 10 |
| 4000 | 4000 | 11 |
| 8000 | 8000 | 12 |

Tuần tự ở trường hợp xấu nhất xem hết `n` phần tử, nên O(n). Khi `n` gấp đôi, số bước cũng gấp đôi; từ 1000→2000 tăng 2 lần, 2000→4000 tăng 2 lần, 4000→8000 tăng 2 lần.

Nhị phân mỗi vòng loại bỏ một nửa khoảng tìm, nên O(log n). Với `n` gấp đôi, số vòng thường thêm 1; bảng 9→10→11→12. Vì `n` trong trường hợp xấu nhất là target lớn hơn cuối, nhị phân vẫn phải tìm cận trái và dùng đúng số vòng trên.

Đếm bước là phép đo độc lập với máy: mỗi phần tử được so một lần ở tuần tự, mỗi vòng lặp một lần ở nhị phân. Vì vậy kết luận về tăng trưởng giống nhau trên mọi máy. Đo thời gian phụ thuộc CPU, cache, trình thông dịch, tải máy và ngôn ngữ; cùng thuật toán có thể cho số mili giây khác nhau, thậm chí thứ tự nhanh/chậm không ổn định nếu dữ liệu quá nhỏ.
