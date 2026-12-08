# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ              | Thông báo trong các bẫy                                                                   |
| --------- | ------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------- |
| 1         | không               | hiển thị danh sách đơn và tiền thu hộ | không                                                                                     |
| 2         | string, int         | thêm đơn thành công                   | mã trống, mã đã tồn tại, tên trống, quận trống, tiền thu hộ không phải số nguyên không âm |
| 3         | string              | hiển thị mã cần tìm và số lần so sánh | không tìm thấy mã                                                                         |
| 4         | string              | hiển thị tên quận và tổng số đơn      | quận trống, quận không tồn tại                                                            |
| Menu      | string              | hiển thị chức năng                    | lựa chọn không hợp lệ: 6, abc, 2.5                                                        |

## 2. Luồng chương trình

sử dụng vòng lặp vô hạn để chạy menu bao giờ người dùng chọn thoát thì ngừng vòng lặp
chức năng 1: duyệt qua toàn bộ danh sách và in ra màn hình
chức năng 2: kiểm tra xem mã đã tồn tại chưa, nếu chưa thêm vào cuối danh sách
chức năng 3: duyệt qua toàn bộ danh sách và tìm mã cần tìm
chức năng 4: duyệt qua toàn bộ danh sách và kiểm tra quận có tồn tại không
chức năng 5: thoát chương trình

## 3. Số lần so sánh của tra cứu

| Trường hợp  | 5 đơn mẫu | n đơn |
| ----------- | --------- | ----- |
| Mã ở đầu    | 1         | 1     |
| Mã ở cuối   | 5         | n     |
| Mã không có | 5         | n     |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do                                                                                          |
| --------- | --------------- | ---------------------------------------------------------------------------------------------- |
| 1         | n               | chương trình phải duyệt qua hết tất cả danh sách rồi mới in                                    |
| 2         | n               | vì thêm vào cuối danh sách nên chỉ tốn 1 bước và phải duyệt danh sách xem mã đã tồn tại chưa   |
| 3         | n               | chương trình phải duyệt hết tất cả danh sách và phải so sánh mã                                |
| 4         | n               | chương trình phải duyệt hết tất cả danh sách và phải so sánh với quận xem có tồn tại hay không |
| 5         | 1               | vì chỉ cần thoát chương trình                                                                  |
