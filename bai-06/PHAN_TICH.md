Phân tích và thiết kế: sổ quỹ Circle K

1. Input / Output của từng chức năng

Chức năng 1 (Xem sổ quỹ):
- Nhập cách xem (chuỗi 1 hoặc 2). Nếu chọn 2 thì nhập thêm số giao dịch k (chuỗi đổi sang số nguyên dương).
- Khi hợp lệ: chọn 1 thì in toàn bộ giao dịch theo thứ tự trong sổ, mỗi dòng dạng mã | loại | tiền | số dư tiền. Chọn 2 thì in k giao dịch gần nhất (mới nhất trước), mỗi dòng dạng mã | loại | tiền.
- Trong các bẫy: nếu sổ trống khi chọn cách 1 hoặc 2 thì in Sổ quỹ đang trống. Nếu k không phải số nguyên dương thì in Lỗi: Số giao dịch phải là số nguyên dương. Chọn menu phụ sai thì in Lựa chọn không hợp lệ.

Chức năng 2 (Ghi giao dịch):
- Nhập loại giao dịch (THU hoặc CHI, không phân biệt hoa thường) và số tiền (chuỗi số nguyên dương).
- Khi hợp lệ: tự sinh mã tiếp theo (GD007, GD008...), thêm vào cuối sổ và in Đã ghi mã. Số dư: số dư mới. Nếu CHI đúng bằng số dư hiện có thì vẫn hợp lệ (số dư về 0đ).
- Trong các bẫy: loại khác THU/CHI in Lỗi: Loại giao dịch phải là THU hoặc CHI; số tiền bằng 0, âm, số thực hoặc chữ in Lỗi: Số tiền phải là số nguyên dương; nếu CHI lớn hơn số dư hiện có thì in Lỗi: Không đủ tiền trong quỹ: số dư tiền hiện tại. Sổ giữ nguyên khi có lỗi.

Chức năng 3 (Báo cáo):
- Nhập loại báo cáo (1 hoặc 2).
- Khi hợp lệ: chọn 1 in Tổng thu: tiền | Tổng chi: tiền | Số dư: tiền. Chọn 2 in tối đa 3 khoản chi lớn nhất kèm số thứ tự (nếu số tiền bằng nhau thì giữ thứ tự xuất hiện trong sổ, không làm đổi sổ).
- Trong các bẫy: chọn 2 khi chưa có khoản chi nào trong sổ thì in Chưa có khoản chi nào. Chọn menu phụ sai thì in Lựa chọn không hợp lệ.

Chức năng 4 (Đo hiệu năng):
- Không cần nhập thêm dữ liệu, tự đo trên sổ giả lập n = 20.000, 40.000, 80.000 giao dịch.
- Kết quả in ra bảng gồm n, thời gian một lần tính số dư (ms) kèm hệ số tăng, và kích thước getsizeof của list sổ (byte).

Chức năng 5 và menu chính:
- Nhập lựa chọn 1 đến 5. Chọn 5 thì in Chốt ca với số dư tiền cuối. Tạm biệt! rồi dừng chương trình.
- Bẫy menu chính: nhập ngoài 1-5 thì in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hỏi lại.

2. Luồng chương trình

Bước 1: Nạp 6 giao dịch mẫu từ make_book() với quỹ đầu ca OPENING = 2.000.000đ.
Bước 2: Lặp in menu chính 5 mục và đọc lựa chọn.
Bước 3: Chọn 1 thì cho xem toàn bộ kèm số dư từng dòng (tính trong 1 lượt duyệt) hoặc k giao dịch gần nhất.
Bước 4: Chọn 2 thì đọc loại và số tiền, kiểm tra hợp lệ và đủ quỹ nếu là CHI, rồi sinh mã mới và ghi vào sổ.
Bước 5: Chọn 3 thì tính tổng thu/chi/số dư hoặc lọc các khoản CHI để sắp xếp lấy top 3 mà không làm đổi sổ gốc.
Bước 6: Chọn 4 thì chạy benchmark đo thời gian tính số dư và dung lượng sys.getsizeof của list sổ với các cỡ 20.000, 40.000, 80.000.
Bước 7: Chọn 5 thì in thông báo chốt ca kèm số dư cuối và thoát; nhập sai thì báo lỗi rồi quay lại Bước 2.

3. So sánh hai cách tính số dư từng dòng

- Cách 1: Cộng lại từ đầu cho mỗi dòng (ở dòng thứ i phải cộng lại từ giao dịch 1 đến giao dịch i):
  Số phép cộng/trừ với n giao dịch: 1 + 2 + ... + n = n * (n + 1) / 2 phép tính. Với 40.000 giao dịch là khoảng 800.020.000 phép tính (hơn 800 triệu lượt).
  Big-O thời gian: O(n^2).
  Thời gian ước tính với 40.000 giao dịch: trong Python mỗi phép lặp cơ bản tốn khoảng vài chục nano giây nên 800 triệu bước sẽ mất khoảng vài chục giây đến hơn một phút, làm màn hình bị đứng hình.

- Cách 2: Tính trong một lượt duyệt (giữ một biến cộng dồn từ OPENING, qua mỗi giao dịch chỉ cộng/trừ đúng 1 lần rồi lưu lại):
  Số phép cộng/trừ với n giao dịch: đúng n phép tính. Với 40.000 giao dịch chỉ là 40.000 phép tính.
  Big-O thời gian: O(n).
  Thời gian ước tính với 40.000 giao dịch: chỉ mất vài mili giây (nhỏ hơn rất nhiều so với giới hạn 1 giây).

4. Số đo thực tế trên máy

Phiên bản Python và máy đo: Python 3.12.10 trên Windows (64-bit).

Kết quả đo trực tiếp bằng hàm benchmark((20000, 40000, 80000)):
- n = 20.000: tính số dư 0.78 ms | getsizeof list sổ 173.016 byte
- n = 40.000: tính số dư 1.58 ms (x2.0) | getsizeof list sổ 351.064 byte
- n = 80.000: tính số dư 3.11 ms (x2.0) | getsizeof list sổ 711.960 byte

Nhận xét:
- Khi n tăng gấp đôi (20.000 -> 40.000 -> 80.000), thời gian tính số dư đều tăng đúng gấp 2.0 lần (0.78 -> 1.58 -> 3.11 ms), khớp với độ phức tạp O(n).
- Giá trị sys.getsizeof của list sổ cũng tăng gần gấp đôi (173.016 -> 351.064 -> 711.960 byte, tăng khoảng 2.03 lần mỗi bước) vì trên Python 64-bit, một list n phần tử lưu một mảng các con trỏ 8 byte (ví dụ 80.000 con trỏ là 640.000 byte cộng thêm phần dự phòng khi list tự mở rộng).
- Hàm sys.getsizeof(book) KHÔNG tính kích thước của các list con giao dịch ở bên trong, cũng không tính các chuỗi mã và số nguyên mà các list con đó trỏ tới; nó chỉ đo phần bộ nhớ trực tiếp của đối tượng list cha chứa mảng tham chiếu (con trỏ) tới n phần tử.
