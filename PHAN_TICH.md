# Phân tích và thiết kế: tối ưu báo cáo cuối ca

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu)                                 | Trả về khi hợp lệ                                               | Trả về trong các bẫy                                                                                                           |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| summary_fast          | trips: list bộ (mã, trạng thái, tiền); top: số nguyên | Bộ (tổng tiền, số cuốc hủy, list mã hoàn thành mới nhất) | top=0: list rỗng; top lớn: trả hết; không có cuốc: (0,0,[]); trạng thái khác "CANCELLED" vẫn được tính hoàn thành |
| shift_report          | trips: list cuốc; top: số nguyên                          | Một chuỗi báo cáo đã định dạng nghìn bằng dấu chấm     | Không có cuốc: "Thu 0đ, hủy 0 cuốc, gần nhất: (không có)"                                                                |

## 2. Các đoạn của summary_slow

| Đoạn                                    | Việc làm                                          | Thao tác list                                     | Số tham chiếu chép / dịch                          | Big-O                     |
| ----------------------------------------- | --------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------ | ------------------------- |
| Sao tất cả cuốc vào done              | Lặp từng cuốc và ghép list bằng done + [trip] | + tạo list mới ở mỗi lượt                    | Khoảng n+(n-1)+...=O(n²) tham chiếu                 | O(n²)                    |
| Xây danh sách done tạm trong lần lọc | list(done) copy danh sách                          | Copy                                               | O(n) tham chiếu                                       | O(n)                      |
| Loại cuốc hủy                          | done.remove(trip) trên snapshot lặp               | Tìm tuyến tính và dịch phần tử sau vị trí | Có thể O(n) cho mỗi cuốc                           | O(n²) trường hợp xấu |
| Tính tổng                               | queue=list(done) rồi pop(0) lấy từng phần tử   | Copy và dịch phần đầu                         | Khoảng n²/2 tham chiếu dịch                        | O(n²)                    |
| Mã cuốc mới nhất                      | latest.insert(0, mã)                               | Dịch toàn bộ phần tử hiện có                | O(n²) trong trường hợp tất cả cuốc hoàn thành | O(n²)                    |
| Cắt kết quả                            | latest[:top]                                        | Tạo bản sao top phần tử                        | O(top)                                                 | O(top)                    |

Đoạn tốn nhất là các thao tác done = done + [trip], pop(0) và insert(0, ...), đặc biệt khi thực hiện trên dữ liệu lớn.

## 3. remove với cuốc giống hệt nhau

Không làm kết quả khác nhau chỉ vì remove(trip) so sánh theo giá trị bộ dữ liệu: mỗi bộ hủy trong snapshot trùng nhau đều là cùng một tuple. Với snapshot, mỗi lần gặp một tuple hủy sẽ xóa phần tử đầu tiên còn khớp trong done, nên số lần hủy bị đếm đúng và mọi bộ hủy bị loại. Bản nhanh không dùng remove, mà đếm trực tiếp khi trạng thái là "CANCELLED" và chỉ giữ bộ không hủy để tính tổng và mã. Vì vậy kết quả khớp bản cũ cho tuple trùng lặp.

## 4. Thiết kế summary_fast

Bản nhanh chỉ duyệt trips một lần. Nếu trạng thái là "CANCELLED" thì tăng biến đếm hủy; trạng thái khác vẫn được xem là cuốc hoàn thành, cộng tiền và lưu mã theo thứ tự xuất hiện. Sau lượt duyệt, đảo completed_codes để có cuốc mới nhất trước, rồi dùng lát cắt [:top] để khớp latest[:top] của bản cũ. Lát cắt xử lý top=0, top lớn và top âm theo quy tắc list của Python.

## 5. Độ phức tạp

| Bản         | Thời gian                                                                | Bộ nhớ phụ                           |
| ------------ | ------------------------------------------------------------------------- | --------------------------------------- |
| summary_slow | O(n²) do nối list, remove, pop(0) và insert(0, ...)                    | O(n) cho các list done, queue, latest  |
| summary_fast | O(n + top), hoặc O(n) trong trường hợp top âm/rất lớn do lát cắt | O(n) cho completed_codes và list đảo |

## Nghiên cứu mở rộng

tracemalloc:

| n     | Thời gian chậm | Thời gian nhanh | Bộ nhớ đỉnh chậm | Bộ nhớ đỉnh nhanh |
| ----- | ---------------- | ---------------- | --------------------- | --------------------- |
| 2.000 | 0.0108002 giây  | 0.0001075 giây  | 32.168 byte           | 28.104 byte           |
| 4.000 | 0.0534709 giây  | 0.0002224 giây  | 64.168 byte           | 56.792 byte           |
| 8.000 | 0.1973518 giây  | 0.0004440 giây  | 128.168 byte          | 114.624 byte          |

Phiên bản Python và máy đo: Python 3.13.14, Windows 11, máy 64-bit.

Giải thích gửi nhóm sản phẩm: Khi n gấp đôi, thời gian bản cũ tăng khoảng 5 lần rồi 3.7 lần trong ba lần đo, phù hợp xu hướng O(n²). Bản nhanh tăng khoảng 2.1 lần rồi 2.0 lần, phù hợp O(n). Bộ nhớ đỉnh bản cũ tăng đúng 2 lần khi n gấp đôi, trong khi bản nhanh tăng xấp xỉ 2.0 lần. Cả hai đều O(n) bộ nhớ phụ, nhưng bản nhanh đơn giản hơn, ít bản sao trung gian và chạy 200.000 cuốc đủ nhanh.
