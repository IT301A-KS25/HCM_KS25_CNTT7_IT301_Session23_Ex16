# Phân tích và thiết kế: đối soát hóa đơn gộp với hai sổ

## 1. Input / Output

| Hàm                  | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
| -------------------- | ------- | ----------------- | -------------------- |
| `match_brute` | `rooms`, `extras`: list số; `invoice`: số nguyên | `(i, j)` là cặp vị trí đầu tiên có tổng bằng hóa đơn | `None` nếu không có cặp hoặc một list rỗng |
| `match_two_pointers` | Hai list số đã sắp xếp tăng dần; `invoice`: số nguyên | `((i, j), step)` | `(None, step)` nếu không khớp hoặc một list rỗng |
| `match_hash` | Hai list số; `invoice`: số nguyên | `(i, j)` nếu tìm được cặp | `None` nếu không khớp hoặc một list rỗng |
| `match_line` | Hai list đã sắp xếp; `invoice`: số nguyên | Chuỗi thông báo kết quả và số bước | Thông báo không khớp |

## 2. Ba giải pháp (ý tưởng, các bước)
**Giải pháp 1: Vét cạn (`match_brute`)**
- Dùng hai vòng lặp duyệt từng phần tử của hai list.
- Tính tổng từng cặp và so sánh với hóa đơn.
- Tìm thấy thì trả về vị trí `(i, j)`.
- Hết các cặp thì trả về `None`.

**Giải pháp 2: Hai con trỏ (`match_two_pointers`)**
- Hai list đã được sắp xếp tăng dần.
- Khởi tạo `left = 0`, `right = len(extras) - 1`.
- Nếu tổng lớn hơn hóa đơn: giảm `right`.
- Nếu tổng nhỏ hơn hóa đơn: tăng `left`.
- Nếu bằng hóa đơn: trả về vị trí và số bước.
- Hết khả năng thì trả về `(None, step)`.

**Giải pháp 3: Bảng băm (`match_hash`)**
- Tạo dictionary `seen` lưu giá trị phụ thu và vị trí xuất hiện đầu tiên.
- Duyệt từng khoản tiền phòng.
- Tính `need = invoice - rooms[i]`.
- Nếu `need` có trong dictionary thì trả về `(i, seen[need])`.
- Không tìm thấy thì trả về `None`.

## 3. Lưu đồ và chạy tay hai con trỏ (hóa đơn 1080, 900)
### Hóa đơn 1080
| Bước | i   | j   | rooms[i] + extras[j] | So với hóa đơn | Dịch |
| 1 | 0 | 4 | 300 + 500 = 800 | < 1080 | Tăng i |
| 2 | 1 | 4 | 450 + 500 = 950 | < 1080 | Tăng i |
| 3 | 2 | 4 | 450 + 500 = 950 | < 1080 | Tăng i |
| 4 | 3 | 4 | 700 + 500 = 1200 | > 1080 | Giảm j |
| 5 | 3 | 3 | 700 + 380 = 1080 | = 1080 | Tìm thấy |

Kết quả: `(3, 3)` – tiền phòng 700 + phụ thu 380, 5 bước.

### Hóa đơn 900
| Bước | i | j | rooms[i] + extras[j] | So với hóa đơn | Dịch |
|---|---:|---:|---:|---|---|
| 1 | 0 | 4 | 300 + 500 = 800 | < 900 | Tăng i |
| 2 | 1 | 4 | 450 + 500 = 950 | > 900 | Giảm j |
| 3 | 1 | 3 | 450 + 380 = 830 | < 900 | Tăng i |
| 4 | 2 | 3 | 450 + 380 = 830 | < 900 | Tăng i |
| 5 | 3 | 3 | 700 + 380 = 1080 | > 900 | Giảm j |
| 6 | 3 | 2 | 700 + 200 = 900 | = 900 | Tìm thấy |

Kết quả: `(3, 2)` – tiền phòng 700 + phụ thu 200, 6 bước.

## 4. Vì sao bỏ được một khoản; vì sao j đi từ cuối
- Hai list đã tăng dần nên có thể loại bỏ một khả năng sau mỗi lần so sánh.
- Nếu tổng nhỏ hơn hóa đơn: tăng `i` để chọn khoản tiền phòng lớn hơn.
- Nếu tổng lớn hơn hóa đơn: giảm `j` để chọn khoản phụ thu nhỏ hơn.
- `j` bắt đầu từ cuối vì đây là khoản phụ thu lớn nhất. Nếu tổng vẫn nhỏ hơn hóa đơn thì không cần xét các khoản phụ thu nhỏ hơn nữa.
- Nhờ vậy không cần thử tất cả các cặp.

## 5. Bảng so sánh

| Tiêu chí              | Vét cạn | Hai con trỏ | Bảng băm |
| --------------------- | ------- | ----------- | -------- |
| Thời gian | O(n × m) | O(n + m) | O(n + m) trung bình |
| Bộ nhớ phụ | O(1) | O(1) | O(m) |
| Điều kiện dữ liệu | Không cần sắp xếp | Cả hai list phải tăng dần | Không cần sắp xếp |
| Số bước trên kịch bản 1080 | 24 phép so sánh tối đa | 5 bước | 6 lần duyệt/kiểm tra chính |
| Phù hợp 200.000 khoản | Không | Có | Có |

Lựa chọn và lý do:
Chọn hai con trỏ nếu hai sổ đã được sắp xếp tăng dần. Giải pháp có thời gian O(n + m), bộ nhớ phụ O(1), phù hợp dữ liệu lớn.

Nếu dữ liệu chưa sắp xếp và cần tiết kiệm thời gian, có thể chọn bảng băm với thời gian trung bình O(n + m), đổi lại cần thêm bộ nhớ O(m).

## 6. Bộ dữ liệu thử

| Đầu vào | Mong đợi | Vét cạn | Hai con trỏ | Bảng băm |
| ------- | -------- | ------- | ----------- | -------- |
| `rooms`, `extras`, hóa đơn 1080 | `(3, 3)` | `(3, 3)` | `(3, 3)`, 5 bước | `(3, 3)` |
| `rooms`, `extras`, hóa đơn 500 | `(0, 1)` | `(0, 1)` | `(0, 1)`, 3 bước | `(0, 1)` |
| `rooms`, `extras`, hóa đơn 900 | `(1, 3)` | `(1, 3)` | `(3, 2)`, 6 bước | `(1, 3)` |
| `rooms`, `extras`, hóa đơn 2000 | Không khớp | `None` | `None`, 6 bước | `None` |
| `rooms`, `extras`, hóa đơn 100 | Không khớp | `None` | `None`, 5 bước | `None` |
| `[400]`, `[400]`, hóa đơn 800 | `(0, 0)` | `(0, 0)` | `(0, 0)`, 1 bước | `(0, 0)` |
| `[]`, `extras`, hóa đơn 500 | Không khớp | `None` | `None`, 0 bước | `None` |
| `rooms`, `[]`, hóa đơn 500 | Không khớp | `None` | `None`, 0 bước | `None` |
