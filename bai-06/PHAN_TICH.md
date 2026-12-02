# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Cách xem (1 hoặc 2); nếu chọn 2 nhập thêm k (str, số nguyên dương) | Chọn 1: in toàn bộ kèm số dư sau mỗi giao dịch. Chọn 2: in k giao dịch gần nhất (mới nhất trước) | Bẫy 2: k sai -> Lỗi: Số giao dịch phải là số nguyên dương<br>Bẫy 3: 40.000 dòng tính trong 1 lượt dưới 1 giây |
| 2 | kind_text (str: THU/CHI), amount_text (str, số nguyên dương) | Tự sinh mã (GD007...), in Đã ghi <MÃ>. Số dư: <tiền> | Bẫy 1: Lỗi: Không đủ tiền trong quỹ: số dư <tiền> (chi đúng bằng số dư vẫn hợp lệ)<br>Bẫy 2: Lỗi: Loại giao dịch phải là THU hoặc CHI / Lỗi: Số tiền phải là số nguyên dương |
| 3 (2 báo cáo) | Chọn báo cáo (1 hoặc 2) | Chọn 1: Tổng thu: ... \| Tổng chi: ... \| Số dư: .... Chọn 2: top 3 khoản chi lớn nhất | Bẫy 4: bằng nhau giữ thứ tự trong sổ; chưa có khoản chi nào in Chưa có khoản chi nào. |
| 4 | Không có | Bảng n \| tính số dư (ms) \| getsizeof list sổ (byte) cho n = 20000, 40000, 80000 | Không có |
| Menu chính, menu phụ | choice (str: 1-5 ở menu chính; 1-2 ở menu phụ) | Vào chức năng tương ứng; chọn 5 in Chốt ca với số dư <tiền>. Tạm biệt! rồi thoát | Bẫy 5: menu phụ sai in Lựa chọn không hợp lệ.; menu chính sai in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo book = make_book().
2. Lặp vô hạn: gọi show_menu(), đọc lựa chọn 1-5.
3. Gọi view_menu, add_menu, report_menu, benchmark_menu tương ứng (bắt ValueError ở chức năng 1 và 2 để không dừng chương trình); nhập sai menu thì báo lỗi và hỏi lại; chọn 5 thì in số dư chốt ca và thoát.

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | 1 + 2 + ... + n = n(n+1)/2 | O(n^2) | Khoảng 800 triệu phép cộng (~17-20 giây trên Python, đứng màn hình) |
| Một lượt duyệt | n phép cộng/trừ cộng dồn từ OPENING | O(n) | Đúng 40.000 phép cộng/trừ (khoảng ~1-2 ms) |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.15.2, Windows (Intel64).

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 0.43 | 173016 |
| 40.000 | 0.87 (x2.0) | 351064 |
| 80.000 | 1.85 (x2.1) | 711960 |

Nhận xét:
- Khi n gấp đôi (20.000 -> 40.000 -> 80.000), thời gian tính số dư tăng khoảng 2.0 đến 2.1 lần (khớp Big-O tuyến tính O(n)) và getsizeof của list sổ cũng tăng khoảng 2.03 lần (tăng tuyến tính theo số phần tử).
- sys.getsizeof(book) KHÔNG tính các list con bên trong. Nó chỉ đo dung lượng vỏ của list chính (phần header và mảng các con trỏ 8 byte trỏ tới từng list con), không cộng thêm bộ nhớ của các list giao dịch [mã, loại, tiền] hay các chuỗi và số nguyên bên trong.
