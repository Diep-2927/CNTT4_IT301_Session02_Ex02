# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ   | Thông báo trong các bẫy                                                                   |
| --------- | ------------------- | -------------------------- | ----------------------------------------------------------------------------------------- |
| 1         | Không               | Danh sách sách             | Không                                                                                     |
| 2         | str, int, float     | Dữ liệu của sách vừa nhập  | Mã trùng thì cộng thêm sách vào kho, tên sách không được trống, tồn và tiền không được âm |
| 3         | str, int            | Số cuốn còn lại trong kho  | Mã sách phải tồn tại và sách bán ra ít hơn số tồn trong kho                               |
| 4         | Không               | 3 loại sách tồn nhiều nhất | Không                                                                                     |
| Menu      | int                 | Các chức năng trong menu   | Phải là số và chức năng có trong menu                                                     |

## 2. Luồng chương trình

Mở menu

- Chức năng 1:
  - Xem kho sách còn tồn tại những loại sách nào
- Chức năng 2:
  - Nhập mã sách
    - Mã sách đã có
      - Nhập thêm số lượng để cộng vào kho
    - Mã chưa có
      - Nhập tên, số lượng, giá bán để thêm vào kho
- Chức năng 3:
  - Nhập mã và số lượng sách muốn bán
- Chức năng 4:
  - Hiện thị ra 3 loại sách còn nhiều nhất trong kho
- Chức năng 5:
  - Thoát menu

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Chỉ giữ lại tối đa 3 phần tử trong suốt quá trình duyệt qua danh sách

Bộ nhớ phụ: O(n)

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do                                                                                                                                                      |
| --------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1         | O(n)            | Phải duyệt tuyến tính qua toàn bộ danh sách                                                                                                                |
| 2         | O(n)            | Trường hợp mã đã có: Tìm kiếm tuyến tính từ đầu danh sách đến cuối danh sách<br /><br />Trường hợp mã mới: Duyệt hết danh sách để xác nhận mã chưa tồn tại |
| 3         | O(n)            | Tìm kiếm tuyến tính                                                                                                                                        |
| 4         | O(n)            | Duyệt 1 vòng qua danh sách                                                                                                                                 |
