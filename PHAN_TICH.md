# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output


| Chức năng                              | Dữ liệu nhập (kiểu)     | Kết quả in ra khi hợp lệ                                                                                                                                         | Thông báo trong các bẫy                                                                                                                                           |
| ---------------------------------------- | --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Chức năng 1 (Xem lịch sử và điểm) | không có                  | In từng hóa đơn dạng "<stt>. <tiền>đ", cuối cùng in "Điểm: <p> - Hạng: <hạng>"                                                                          | Nếu danh sách rỗng, in "Chưa có hóa đơn nào.                                                                                                                 |
| Chức năng 2 (Thêm hóa đơn)         | Chuỗi số tiền hóa đơn | Thêm vào cuối danh sách và in "Đã thêm hóa đơn <tiền>. Điểm mới:<p>."                                                                                 | Nếu không phải số nguyên hoặc nằm ngoài [1.000, 5.000.000], in "Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000" và giữ nguyên danh sách. |
| Chức năng 3 (Đếm hóa đơn lớn)    | Chuỗi ngưỡng tiền       | In "Có<k> hóa đơn từ <ngưỡng> trở lên.". - Thông báo bẫy: Nếu không phải số nguyên dương (> 0), in "Lỗi: Ngưỡng phải là số nguyên dương" | Nếu không phải số nguyên dương (> 0), in "Lỗi: Ngưỡng phải là số nguyên dương"                                                                        |
| Chức năng 4 (Hóa đơn lớn nhất)    | Không có                  | In "Hóa đơn lớn nhất: <tiền>"                                                                                                                                  | Nếu danh sách rỗng, in "Chưa có hóa đơn nào."                                                                                                                |
| Chức năng 5 (Thoát)                   | Không có                  | In "Cảm ơn quý khách. Hẹn gặp lại!" và kết thúc chương trình                                                                                            |                                                                                                                                                                       |

## 2. Luồng chương trình

1. Khởi tạo danh sách mẫu từ make\_bills().
2. 2. Lặp vô hạn: in menu -> đọc lựa chọn -> rẽ nhánh gọi hàm xử lý tương ứng (bắt lỗi ValueError khi nhập sai tiền/ngưỡng để không sập chương trình) -> lặp lại cho đến khi chọn "5" thì thoát.

## 3. Ba hàm đệ quy


| Hàm         | Trường hợp cơ sở                            | Bước đệ quy                                                        | Vì sao dừng                                                                               |
| ------------ | ------------------------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| total_points | bills == [] -> 0                                 | (bills[0] // 10000) + total\_points(bills[1:])                         | Độ dài list giảm 1 mỗi bước, chắc chắn tiến về 0. - count\_big(bills, threshold) |
| count_big    | bills == [] -> 0                                 | (1 if bills[0] >= threshold else 0) + count\_big(bills[1:], threshold) | Độ dài list giảm 1 mỗi bước, chắc chắn tiến về 0. - largest(bills)               |
| largest      | bills == [] -> None; len(bills) == 1 -> bills[0] | So sánh bills[0] với largest(bills[1:]) để lấy số lớn hơn      | Độ dài list giảm 1 mỗi bước, chắc chắn chạm len == 1                              |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

total\_points([45000, 120000, 59000]) -> 4 + total\_points([120000, 59000]) -> trả về 21

total\_points([120000, 59000]) -> 12 + total\_points([59000]) -> trả về 17

total\_points([59000]) -> 5 + total\_points([]) -> trả về 5

total\_points([]) -> trả về 0

## 4. Hội viên có 5.000 hóa đơn

Gây lỗi RecursionError tràn ngăn xếp đệ quy vì 5.000 hóa đơn cần tới \~5.000 tầng gọi đệ quy, vượt quá giới hạn mặc định của Python (\~1.000 tầng).
