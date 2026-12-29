# Phân tích và thiết kế: tra cứu kho trang sức PNJ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho | Không cần nhập dữ liệu | In danh sách mã và tên sản phẩm, vị trí bắt đầu từ 0 | Kho rỗng: không có dòng sản phẩm nào |
| 2. Tra mã sản phẩm | Mã sản phẩm (str) | `Tìm thấy PNJ1017 \| Lắc tay vàng trắng ở vị trí 3 (1 lần xét)` | Mã không tồn tại: `Không có PNJ1020 (3 lần xét)`; mã sai định dạng: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số`; kho rỗng: `Không có PNJ1003 (0 lần xét)` |
| 3. Thêm sản phẩm | Mã sản phẩm (str), tên sản phẩm (str) | `Đã thêm PNJ1015 ở vị trí 3` | Mã sai định dạng: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số`; mã trùng: `Lỗi: Mã sản phẩm đã có: PNJ1017`; tên rỗng hoặc trên 30 ký tự: `Lỗi: Tên sản phẩm phải có từ 1 đến 30 ký tự` |
| 4. Thoát | Không cần nhập dữ liệu | `Kho có 7 sản phẩm. Tạm biệt!` | Không có |

### Các trường hợp đặc biệt

| Bẫy | Dữ liệu kiểm tra | Kết quả mong đợi |
|---|---|---|
| Mã đầu danh sách | PNJ1003 | Tìm thấy ở vị trí 0 sau 3 lần xét |
| Mã cuối danh sách | PNJ1030 | Tìm thấy ở vị trí 6 sau 3 lần xét |
| Mã nằm giữa hai mã | PNJ1020 | Không có sau 3 lần xét |
| Mã nhỏ hơn mọi mã | PNJ1001 | Không có |
| Mã lớn hơn mọi mã | PNJ1040 | Không có |
| Kho rỗng | Tra PNJ1003 | Không có, 0 lần xét |
| Thêm vào kho rỗng | PNJ1003 | Chèn ở vị trí 0 |
| Thêm mã nhỏ nhất | PNJ1001 | Chèn ở vị trí 0 |
| Thêm mã lớn nhất | PNJ1040 | Chèn vào cuối danh sách |
| Thêm mã trùng | PNJ1017 | Báo lỗi, không thay đổi danh sách |
| Tên không hợp lệ | Chuỗi rỗng hoặc dài hơn 30 ký tự | Báo lỗi, không thêm sản phẩm |

---

## 2. Luồng chương trình

### 2.1. Luồng tổng quát

1. Khởi tạo danh sách sản phẩm bằng hàm `make_stock()`.
2. Hiển thị menu chính gồm 4 chức năng.
3. Nhận lựa chọn từ người dùng.
4. Kiểm tra lựa chọn:
   - Nếu chọn 1: duyệt danh sách và in toàn bộ sản phẩm.
   - Nếu chọn 2: nhập mã, chuẩn hóa mã và thực hiện tìm kiếm nhị phân.
   - Nếu chọn 3: nhập mã và tên, kiểm tra dữ liệu, tìm vị trí chèn và thêm sản phẩm.
   - Nếu chọn 4: in số lượng sản phẩm và kết thúc chương trình.
   - Nếu nhập lựa chọn khác: in thông báo lỗi và quay lại menu.
5. Nếu có lỗi dữ liệu, in thông báo bắt đầu bằng `Lỗi:` và tiếp tục vòng lặp.
6. Quay lại bước 2 nếu người dùng chưa chọn thoát.

### 2.2. Mã giả

```text
BẮT ĐẦU

items = make_stock()

LẶP VÔ HẠN:
    HIỂN THỊ MENU
    NHẬP choice

    NẾU choice = 1:
        DUYỆT từng sản phẩm
        IN vị trí, mã và tên

    NẾU choice = 2:
        NHẬP code
        KIỂM TRA và chuẩn hóa code
        TÌM KIẾM NHỊ PHÂN
        NẾU tìm thấy:
            IN mã, tên, vị trí và số lần xét
        NGƯỢC LẠI:
            IN không có và số lần xét

    NẾU choice = 3:
        NHẬP code và name
        KIỂM TRA dữ liệu
        TÌM VỊ TRÍ CHÈN
        NẾU mã đã tồn tại:
            IN lỗi
        NGƯỢC LẠI:
            CHÈN sản phẩm vào đúng vị trí
            IN thông báo thành công

    NẾU choice = 4:
        IN số lượng sản phẩm
        IN lời tạm biệt
        THOÁT vòng lặp

    NẾU KHÁC:
        IN thông báo lỗi

KẾT THÚC
```

---

## 3. Tìm kiếm nhị phân: giải thuật, lưu đồ, chạy tay

### 3.1. Ý tưởng giải thuật

Danh sách sản phẩm đã được sắp xếp tăng dần theo mã. Vì vậy, có thể sử dụng tìm kiếm nhị phân thay vì duyệt từng phần tử từ đầu đến cuối.

Mỗi lần tìm kiếm, thuật toán kiểm tra phần tử ở giữa đoạn đang xét. Sau đó loại bỏ một nửa đoạn tìm kiếm dựa vào kết quả so sánh.

### 3.2. Các bước thực hiện

**Bước 1:** Khởi tạo:

- `lo = 0`: vị trí đầu tiên.
- `hi = len(items) - 1`: vị trí cuối cùng.
- `count = 0`: số lần xét.

**Bước 2:** Kiểm tra điều kiện `lo <= hi`.

**Bước 3:** Tính vị trí giữa:

```python
mid = (lo + hi) // 2
```

**Bước 4:** Tăng số lần xét:

```python
count += 1
```

**Bước 5:** So sánh mã cần tìm với `items[mid][0]`:

- Nếu bằng nhau: trả về vị trí `mid` và số lần xét.
- Nếu mã cần tìm lớn hơn: tìm ở nửa bên phải, cập nhật `lo = mid + 1`.
- Nếu mã cần tìm nhỏ hơn: tìm ở nửa bên trái, cập nhật `hi = mid - 1`.

**Bước 6:** Nếu `lo > hi`, kết luận không tìm thấy và trả về `(None, count)`.

### 3.3. Lưu đồ thuật toán

```text
             BẮT ĐẦU
                 |
       lo = 0, hi = n - 1
          count = 0
                 |
           lo <= hi ?
           /       \
         Đúng       Sai
          |           |
   mid = (lo+hi)//2   |
   count = count+1    |
          |           |
   So sánh code       |
   với items[mid]     |
          |           |
      Mã bằng?        |
       /    \         |
     Có      Không    |
     |         |      |
  Trả về     code >   |
  (mid,      items    |
  count)     [mid]?   |
     |       /    \   |
     |     Có      Không
     |      |        |
     |   lo=mid+1  hi=mid-1
     |      |        |
     |      +---+----+
     |          |
     |      Lặp lại
     |          |
     |       lo > hi
     |          |
     |   Trả về (None, count)
     |          |
     +----------+
                |
             KẾT THÚC
```

### 3.4. Chạy tay tìm PNJ1003

Danh sách ban đầu có 7 phần tử, từ vị trí 0 đến 6.

| Lần xét | lo | hi | mid | Mã tại mid | Kết quả |
|---|---:|---:|---:|---|---|
| 1 | 0 | 6 | 3 | PNJ1017 | PNJ1003 nhỏ hơn, tìm bên trái |
| 2 | 0 | 2 | 1 | PNJ1008 | PNJ1003 nhỏ hơn, tìm bên trái |
| 3 | 0 | 0 | 0 | PNJ1003 | Tìm thấy |

Kết quả:

```text
Tìm thấy PNJ1003 | Nhẫn vàng 18K ở vị trí 0 (3 lần xét)
```

### 3.5. Chạy tay tìm PNJ1030

| Lần xét | lo | hi | mid | Mã tại mid | Kết quả |
|---|---:|---:|---:|---|---|
| 1 | 0 | 6 | 3 | PNJ1017 | PNJ1030 lớn hơn, tìm bên phải |
| 2 | 4 | 6 | 5 | PNJ1026 | PNJ1030 lớn hơn, tìm bên phải |
| 3 | 6 | 6 | 6 | PNJ1030 | Tìm thấy |

Kết quả:

```text
Tìm thấy PNJ1030 | Vòng tay bạc ở vị trí 6 (3 lần xét)
```

### 3.6. Chạy tay tìm PNJ1020

| Lần xét | lo | hi | mid | Mã tại mid | Kết quả |
|---|---:|---:|---:|---|---|
| 1 | 0 | 6 | 3 | PNJ1017 | PNJ1020 lớn hơn, tìm bên phải |
| 2 | 4 | 6 | 5 | PNJ1026 | PNJ1020 nhỏ hơn, tìm bên trái |
| 3 | 4 | 4 | 4 | PNJ1021 | PNJ1020 nhỏ hơn, tìm bên trái |

Sau lần xét thứ 3:

```text
lo = 4
hi = 3
```

Do `lo > hi`, thuật toán kết thúc và trả về:

```text
Không có PNJ1020 (3 lần xét)
```

---

## 4. Vì sao `lo <= hi`; vì sao vòng lặp dừng

### 4.1. Vì sao phải dùng `lo <= hi`?

Thuật toán tìm kiếm nhị phân sử dụng đoạn đóng `[lo, hi]`, nghĩa là cả hai đầu đều thuộc đoạn tìm kiếm.

Khi `lo == hi`, đoạn tìm kiếm vẫn còn một phần tử cần kiểm tra.

Ví dụ tìm `PNJ1003`:

Sau hai lần xét:

```python
lo = 0
hi = 0
```

Nếu sử dụng:

```python
while lo < hi:
```

Điều kiện `0 < 0` sai, vòng lặp kết thúc ngay mà chưa kiểm tra phần tử ở vị trí 0.

Kết quả sẽ báo không tìm thấy dù sản phẩm thực sự tồn tại.

Vì vậy phải sử dụng:

```python
while lo <= hi:
```

để đảm bảo phần tử cuối cùng vẫn được kiểm tra.

### 4.2. Vì sao vòng lặp luôn dừng?

Mỗi lần lặp, thuật toán đều loại bỏ phần tử giữa và một nửa đoạn tìm kiếm:

- Nếu mã cần tìm lớn hơn mã ở giữa, cập nhật `lo = mid + 1`.
- Nếu mã cần tìm nhỏ hơn mã ở giữa, cập nhật `hi = mid - 1`.

Do đó, số lượng phần tử cần tìm kiếm luôn giảm sau mỗi lần lặp.

Cuối cùng xảy ra một trong hai trường hợp:

1. Tìm thấy mã cần tìm và kết thúc.
2. `lo > hi`, nghĩa là không còn phần tử nào để kiểm tra.

Vì khoảng tìm kiếm liên tục thu hẹp nên vòng lặp luôn kết thúc, không bị lặp vô hạn.

---

## 5. Số lần xét nhiều nhất và Big-O

### 5.1. Số lần xét nhiều nhất

Với `n` sản phẩm, tìm kiếm nhị phân chia đôi phạm vi tìm kiếm sau mỗi lần xét.

Số lần xét tối đa:

\[
K_{\max} = \lfloor \log_2(n) \rfloor + 1
\]

Với 7 sản phẩm:

\[
K_{\max} = \lfloor \log_2(7) \rfloor + 1 = 3
\]

Với 9.000 sản phẩm:

\[
K_{\max} = \lfloor \log_2(9000) \rfloor + 1 = 14
\]

Do đó, mỗi lần tra cứu trên 9.000 sản phẩm cần tối đa 14 lần xét, đáp ứng yêu cầu đề bài.

### 5.2. Độ phức tạp thuật toán

| Thao tác | Giải thuật | Độ phức tạp |
|---|---|---|
| Xem kho | Duyệt toàn bộ danh sách | \(O(n)\) |
| Tra mã sản phẩm | Tìm kiếm nhị phân | \(O(\log n)\) |
| Tìm vị trí chèn | Tìm kiếm nhị phân | \(O(\log n)\) |
| Chèn sản phẩm | Dịch chuyển các phần tử trong list | \(O(n)\) |
| Thêm sản phẩm | Tìm vị trí và chèn | \(O(n)\) |

### 5.3. Giải thích độ phức tạp thêm sản phẩm

Việc thêm sản phẩm gồm hai bước:

**Bước 1: Tìm vị trí chèn**

Sử dụng tìm kiếm nhị phân nên có độ phức tạp:

\[
O(\log n)
\]

**Bước 2: Chèn sản phẩm**

Sử dụng `items.insert(position, value)`.

Các phần tử phía sau vị trí chèn phải dịch sang phải để tạo chỗ trống. Trong trường hợp xấu nhất, phải dịch chuyển gần như toàn bộ danh sách.

Độ phức tạp:

\[
O(n)
\]

Tổng độ phức tạp:

\[
O(\log n) + O(n) = O(n)
\]

