# Phân tích và thiết kế: đối soát đơn hàng

## 1. Input / Output

### `same_orders_v1(ours, carrier)` và `same_orders_v2(ours, carrier)`

- **Đầu vào:** `ours` và `carrier` là hai `list[str]` chứa mã đơn.
- **Đầu ra:** `bool`. Trả về `True` nếu hai bên có cùng mã sau khi chuẩn hóa và mỗi mã xuất hiện cùng số lần; ngược lại trả về `False`.
- **Trường hợp thường / bẫy 1:** danh sách có thứ tự khác nhau, chữ thường hoặc khoảng trắng thừa nhưng chuẩn hóa ra cùng nội dung → `True`.
- **Bẫy 2:** `['DH9001', 'DH9001', 'DH9002']` so với `['DH9001', 'DH9002', 'DH9002']` → `False`, vì số lần từng mã không khớp.
- **Bẫy 3:** số phần tử khác nhau → `False` ngay, không cần đối chiếu mã.
- **Bẫy 4:** hai danh sách rỗng → `True`.
- **Bẫy 5:** cả hai giải pháp chỉ đọc list đầu vào và tạo dữ liệu chuẩn hóa riêng, do đó giữ nguyên nội dung, thứ tự của hai list gốc.

### `reconcile_message(ours, carrier)`

- **Đầu vào:** hai `list[str]` như trên.
- **Đầu ra:** `str` theo các trường hợp:
  - Cả hai rỗng: `Chưa có đơn để đối soát.`
  - Khớp 5 đơn: `Khớp 5 đơn.`
  - Khác số lượng, ví dụ 5 và 4: `Lệch: số đơn khác nhau (5 và 4).`
  - Cùng số lượng nhưng mã hoặc số lần xuất hiện không khớp: `Lệch: có mã đơn không khớp.`

## 2. Giải pháp 1: chuẩn hóa rồi sắp xếp

Chuẩn hóa mã vào hai danh sách mới, sắp xếp chúng rồi so sánh. Hai danh sách đã sắp xếp bằng nhau khi và chỉ khi từng mã xuất hiện cùng số lần; list ban đầu không bị sửa.

**Minh họa:** `['DH9001', 'DH9002', 'DH9003']` và `['DH9003', ' dh9001', 'DH9002 ']` sau chuẩn hóa và sắp xếp đều thành `['DH9001', 'DH9002', 'DH9003']`, nên kết quả là `True`.

**Mã giả:**

```text
HAM same_orders_v1(ours, carrier):
    NEU do_dai(ours) khac do_dai(carrier):
        TRA VE False
    a <- danh sach moi gom normalize_code(x) voi moi x trong ours
    b <- danh sach moi gom normalize_code(x) voi moi x trong carrier
    SAP_XEP(a)
    SAP_XEP(b)
    TRA VE a bang b
```

Độ phức tạp: `O(n log n)` thời gian; `O(n)` bộ nhớ phụ cho hai list chuẩn hóa/sắp xếp.

## 3. Giải pháp 2: ghép từng mã với mã chưa dùng

Chuẩn hóa hai list thành bản sao và tạo list đánh dấu những vị trí phía đơn vị vận chuyển đã ghép. Với từng mã bên Shopee, tìm một mã bằng nó chưa được dùng; nếu không tìm được thì trả về `False`. Việc chỉ ghép mỗi vị trí một lần xử lý đúng các mã trùng lặp.

**Minh họa:** `['DH9001', 'DH9002', 'DH9003']` và `['DH9003', ' dh9001', 'DH9002 ']`: ghép lần lượt `DH9001` với vị trí 1, `DH9002` với vị trí 2, `DH9003` với vị trí 0; mọi mã đều được ghép, kết quả là `True`.

**Mã giả:**

```text
HAM same_orders_v2(ours, carrier):
    NEU do_dai(ours) khac do_dai(carrier):
        TRA VE False
    a <- danh sach moi gom normalize_code(x) voi moi x trong ours
    b <- danh sach moi gom normalize_code(x) voi moi x trong carrier
    matched <- list False co do dai bang b
    VOI tung ma x trong a:
        found <- False
        VOI tung vi tri i va ma y trong b:
            NEU matched[i] la False VA x bang y:
                matched[i] <- True
                found <- True
                DUNG vong lap trong
        NEU found la False:
            TRA VE False
    TRA VE True
```

Độ phức tạp xấu nhất: `O(n^2)` thời gian do tìm kiếm lồng nhau; `O(n)` bộ nhớ phụ cho các bản sao chuẩn hóa và list đánh dấu.

## 4. Đo thời gian bằng `timeit`

Mỗi số là trung bình của 3 lần gọi (`timeit.timeit(..., number=3) / 3`). Với mỗi n, hai list khớp sau chuẩn hóa; list của đơn vị vận chuyển đảo thứ tự và có viết thường/khoảng trắng. Dữ liệu được tạo ngoài phần được tính giờ.

- **Python:** 3.12.4
- **Máy đo:** Windows 11 (10.0.22631), AMD64 Family 25 Model 68 Stepping 1, AuthenticAMD.

| n đơn mỗi bên | V1: chuẩn hóa + sắp xếp (giây) | V2: ghép chưa dùng (giây) |
|---:|---:|---:|
| 1.000 | 0.000331 | 0.022789 |
| 2.000 | 0.000590 | 0.095029 |
| 4.000 | 0.001310 | 0.390970 |

Kết quả là số đo trên máy này; thời gian thực tế có thể khác theo máy. Khi n tăng gấp đôi, V2 tăng gần bốn lần, phù hợp với độ phức tạp bậc hai.

## 5. So sánh và lựa chọn

| Tiêu chí | V1: chuẩn hóa + sắp xếp | V2: ghép từng mã |
|---|---|---|
| Thời gian (Big-O) | `O(n log n)` | `O(n^2)` |
| Bộ nhớ phụ (Big-O) | `O(n)` | `O(n)` |
| Kết quả đo (n = 1.000 / 2.000 / 4.000) | 0.000331 / 0.000590 / 0.001310 giây | 0.022789 / 0.095029 / 0.390970 giây |
| Dễ đọc, dễ bảo trì | Ngắn gọn, so sánh hai bản chuẩn hóa đã sắp xếp | Cách ghép trực quan nhưng cần vòng lặp lồng nhau và list đánh dấu |
| Phù hợp bối cảnh | Phù hợp với 50.000 đơn và giới hạn 3 giây | Không phù hợp dữ liệu lớn vì tăng theo bình phương |

`reconcile_message` sử dụng V1. Bảng cho thấy V1 nhanh hơn rõ rệt ở cả ba cỡ đo và có tăng trưởng tốt hơn. Với 50.000 đơn, V1 phù hợp yêu cầu 3 giây hơn; đồng thời chỉ sắp xếp các list mới nên không thay đổi dữ liệu lưu trữ gốc.

## 6. Chạy tay trên bẫy 2

```text
ours    = ['DH9001', 'DH9001', 'DH9002']
carrier = ['DH9001', 'DH9002', 'DH9002']
```

### V1

1. Hai list đều có 3 phần tử.
2. Chuẩn hóa/sắp xếp `ours` → `['DH9001', 'DH9001', 'DH9002']`.
3. Chuẩn hóa/sắp xếp `carrier` → `['DH9001', 'DH9002', 'DH9002']`.
4. So sánh vị trí 0: bằng nhau; vị trí 1: `DH9001` khác `DH9002` → trả về `False`.

### V2

1. Chuẩn hóa hai list; `matched = [False, False, False]`.
2. Mã `DH9001` đầu tiên ghép với vị trí 0 của `carrier`; `matched = [True, False, False]`.
3. Mã `DH9001` thứ hai không tìm được vị trí chưa ghép nào bằng `DH9001` (các vị trí còn lại đều là `DH9002`) → trả về `False`.
