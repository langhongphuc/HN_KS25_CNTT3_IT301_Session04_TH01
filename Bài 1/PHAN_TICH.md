# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) |       Kết quả in ra khi hợp lệ        | Thông báo trong các bẫy |
|-----------|---------------------|---------------------------------------|-------------------------|
|     1     |      Không nhập     |      Lịch sử mua hàng và số điểm      |       Lịch sử rỗng      |
|     2     |     Nhập số tiền    | Đã thêm hóa đơn <tiền>. Điểm mới: <p> | Số tiền ngoài 1.000–    |
|           |                     |                                       | 5.000.000 hoặc không    |
|           |                     |                                       | phải số nguyên          |             
|     3     |      Nhập ngưỡng    | in Có <k> hóa đơn từ <ngưỡng> trở lên | Ngưỡng không phải số    |
|           |                     |                                       | nguyên dương            |
|     4     |      Không nhập     |      In Hóa đơn lớn nhất: <tiền>      |       Lịch sử rỗng      |
|     5     |      Không nhập     |   In Cảm ơn quý khách. Hẹn gặp lại!   |         Không có        |
|    Menu   |      Không nhập     |     Hiển thị menu của chương trình    | Menu sai. In Lựa chọn   |
|           |                     |                                       | không hợp lệ, vui lòng  |
|           |                     |                                       | nhập số từ 1 đến 5      |

## 2. Luồng chương trình
- Chương trình chạy hàm make_bills(), sau đó hiển thị menu.
- Chức năng 1: Hiển thị lịch sử mua hàng và số điểm của khách hàng.
- Chức năng 2: Yêu cầu nhập số tiền, sau đó thêm hóa đơn mới vào danh sách và tính số điểm. Nếu số tiền không hợp 
  lệ thì in thông báo lỗi.
- Chức năng 3: Yêu cầu người dùng nhập ngưỡng, sau đó hiển thị những hóa đơn từ số ngưỡng đó trở lên. Nếu ngưỡng 
  không hợp lệ thì in thông báo lỗi.
- Chức năng 4: Hiển thị ra hóa đơn có số tiền lớn nhất.
- Chức năng 5: Thoát chương trình.

## 3. Ba hàm đệ quy

|      Hàm     |    Trường hợp cơ sở     |       Bước đệ quy       |              Vì sao dừng             |
|--------------|-------------------------|-------------------------|--------------------------------------|
| total_points | bills rỗng thì trả 0    | bills[0] // 10000 +     | Mỗi lần gọi list ngắn đi 1 phần tử,  |
|              |                         | total_points(bills[1:]) | rồi sẽ thành rỗng và chạm trường hợp |
|              |                         |                         | cơ sở                                |
|  count_big   | bills rỗng thì trả 0    | (1 nếu bills[0] >=      | Giống trường hợp trên, độ dài giảm 1 |
|              |                         | threshold, ngược lại 0) | sau mỗi lần gọi, threshold không đổi |
|              |                         | + count_big(bills[1:],  |                                      |
|              |                         | threshold)              |                                      |
|   largest    | bills rỗng thì trả None | Lấy largest(bills[1:])  | Giống trường hợp trên, độ dài giảm 1 |
|              |                         | làm kết quả của phần còn| sau mỗi lần gọi, ngắn dần đến  rỗng  |
|              |                         | lại; nếu nó là None hoặc|                                      |
|              |                         | bills[0] lớn hơn thì trả|                                      |
|              |                         | bills[0], ngược lại trả |                                      |
|              |                         | kết quả phần còn lại    |                                      |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):
total_points([45000, 120000, 59000])
= 4  + total_points([120000, 59000])
= 4  + (12 + total_points([59000]))
= 4  + (12 + (5 + total_points([])))
= 4  + (12 + (5 + 0))        <- trường hợp cơ sở, bắt đầu trả giá trị về
= 4  + (12 + 5)
= 4  + 17
= 21

## 4. Hội viên có 5.000 hóa đơn
Mỗi lời gọi đệ quy chiếm một khung (frame) trên ngăn xếp gọi hàm. Với 5.000 hóa đơn, mỗi hàm cần khoảng 5.001 lời gọi lồng nhau. Python mặc định giới hạn độ sâu đệ quy khoảng 1.000, nên cả ba hàm sẽ báo RecursionError và chương trình dừng vì lỗi (500 hóa đơn thì còn chạy được, vì 500 < 1.000).

Ngoài ra, mỗi lần bills[1:] sao chép gần toàn bộ list nên tổng thời gian và bộ nhớ tăng theo bình phương số hóa đơn (khoảng n²/2 phần tử được chép).

Cách khắc phục:
Dùng vòng lặp (bài này cấm vì mục đích luyện đệ quy, nhưng thực tế nên dùng).
Truyền chỉ số index thay vì cắt lát để khỏi sao chép list.
Chia đôi list rồi đệ quy hai nửa (độ sâu chỉ khoảng log₂ n, nên 5.000 phần tử chỉ sâu khoảng 13 tầng).
Tăng sys.setrecursionlimit là cách kém an toàn, vì nếu quá sâu thì tràn ngăn xếp và chương trình có thể sập hẳn.