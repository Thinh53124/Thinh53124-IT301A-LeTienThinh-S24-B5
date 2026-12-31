# Phân tích và thiết kế: FPT Shop Accessory Match CLI

## 1. Input / Output

1. Xem danh mục
   - Input: Không có.
   - Kết quả thường: In từng món theo thứ tự giá, mã; dòng cuối `Có <n> phụ kiện`.
   - Trường hợp biên: Danh mục rỗng vẫn in `Có 0 phụ kiện`.

2. Ghép vừa đúng
   - Input: Ngân sách nguyên từ 1.000 đến 50.000.000; có thể dùng dấu chấm phân cách.
   - Kết quả thường: In `<ngân sách>: <cặp>, <s> bước`.
   - Trường hợp biên: 800.000đ tìm thấy FS201 + FS202 sau 3 bước; 500.000đ ghép hai món 250.000đ; 180.000đ không ghép được, 7 bước. Danh mục rỗng hoặc có một món trả không có cặp, 0 bước.

3. Ghép sát nhất
   - Input: Ngân sách cùng quy tắc chức năng 2.
   - Kết quả thường: In cặp có tổng lớn nhất không vượt ngân sách và số tiền còn dư.
   - Trường hợp biên: Tổng đúng ngân sách có số dư 0đ. Không đủ hai món hoặc ngân sách thấp hơn tổng hai món rẻ nhất thì in `không đủ mua hai món`.

4. Thêm phụ kiện
   - Input: Giá, mã FS theo sau bởi 3 chữ số, tên.
   - Kết quả thường: Chuẩn hóa mã thành chữ hoa, bỏ khoảng trắng ngoài tên; chèn theo (giá, mã), in vị trí bắt đầu từ 1.
   - Trường hợp lỗi: Giá sai: `Số tiền phải là số nguyên từ 1000 đến 50000000`; mã sai: `Mã phụ kiện phải có dạng FS và 3 chữ số`; mã trùng: `Mã phụ kiện đã có: <mã>`; tên rỗng hoặc dài hơn 40 ký tự: `Tên phụ kiện phải có từ 1 đến 40 ký tự`. Lỗi không thay đổi danh mục hoặc tập mã.

5. Thoát
   - Input: Không có.
   - Kết quả thường: In `Danh mục có <n> phụ kiện. Tạm biệt!` rồi kết thúc.
   - Trường hợp biên: Số lượng phản ánh các món đã thêm thành công.

Mọi lỗi dữ liệu được in sau tiền tố `Lỗi:`; sau đó chương trình trở lại menu. Lựa chọn menu không phải số từ 1 đến 5 in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi tiếp tục.

Các bẫy được xử lý:

1. Không ghép món với chính nó: vòng lặp chỉ chạy khi `lo < hi`.
2. Hai giá bằng nhau vẫn là hai món riêng biệt; thứ tự mã trong danh mục quyết định thứ tự của cặp.
3. Cặp có tổng đúng ngân sách là kết quả sát nhất; nếu ngân sách thấp hơn tổng hai món rẻ nhất thì không có cặp.
4. Món mới cùng giá được đặt theo mã, ví dụ FS208 nằm giữa FS207 và FS209. Dữ liệu sai không được thêm.
5. Hai hàm ghép chỉ có một vòng `while`; với 300.000 món, mỗi lần dịch chuyển làm giảm khoảng cách giữa hai con trỏ.

## 2. Luồng chương trình

1. Tạo danh mục mẫu đã xếp theo `(giá, mã)` và tập mã hiện có.
2. In menu, đọc lựa chọn. Nếu là 1 thì in danh mục; nếu là 2 hoặc 3 thì kiểm tra ngân sách trước khi gọi hàm ghép tương ứng.
3. Nếu là 4 thì kiểm tra giá trước, đọc mã và tên, gọi `add_item`; chỉ cập nhật danh mục và tập mã khi tất cả dữ liệu hợp lệ.
4. Nếu là 5 thì in số món hiện có và kết thúc. Lỗi dữ liệu hoặc lựa chọn sai không kết thúc chương trình.

## 3. Hàm exact_pair và chạy tay

Các bước của `exact_pair`:

- B1. Đặt `lo` ở món đầu, `hi` ở món cuối; khởi tạo số bước bằng 0.
- B2. Trong khi `lo < hi`, tính tổng giá tại hai đầu và tăng số bước lên 1.
- B3. Nếu tổng bằng ngân sách, trả cặp và số bước.
- B4. Nếu tổng nhỏ hơn ngân sách, tăng `lo` để thử món rẻ hơn tiếp theo.
- B5. Nếu tổng lớn hơn ngân sách, giảm `hi` để thử món rẻ hơn tiếp theo.
- B6. Nếu hai con trỏ gặp nhau, trả không có cặp và số bước.

Lưu đồ dạng chữ:

    Bắt đầu
       |
    lo = 0, hi = n - 1, bước = 0
       |
    lo < hi ? ---- Không ----> Trả (None, bước)
       |
      Có
       |
    Tính tổng, bước = bước + 1
       |
    tổng == ngân sách ? -- Có --> Trả (cặp, bước)
       |
      Không
       |
    tổng < ngân sách ? -- Có --> lo = lo + 1
       |                           |
      Không                        |
       |                           |
    hi = hi - 1 <------------------+
       |
       +--------------------> kiểm tra lo < hi

Các vị trí trong bảng là số thứ tự từ 1 trong danh mục ban đầu. “lo ->” hoặc “hi ->” là con trỏ được dịch sau khi tính tổng.

Ngân sách 800.000đ:

| Bước | lo          | hi          | Tổng     | So sánh | Dịch    |
|------|-------------|-------------|----------|---------|---------|
| 1    | 1: 90.000đ  | 8: 890.000đ | 980.000đ | Lớn hơn | hi -> 7 |
| 2    | 1: 90.000đ  | 7: 650.000đ | 740.000đ | Nhỏ hơn | lo -> 2 |
| 3    | 2: 150.000đ | 7: 650.000đ | 800.000đ | Bằng    | Trả cặp |

Kết quả: FS201 Ốp lưng + FS202 Sạc dự phòng; 3 bước.

Ngân sách 180.000đ:

| Bước | lo | hi | Tổng | So sánh | Dịch |
|---:|---|---|---:|---|---|
| 1 | 1: 90.000đ | 8: 890.000đ | 980.000đ | Lớn hơn | hi -> 7       |
| 2 | 1: 90.000đ | 7: 650.000đ | 740.000đ | Lớn hơn | hi -> 6       |
| 3 | 1: 90.000đ | 6: 490.000đ | 580.000đ | Lớn hơn | hi -> 5       |
| 4 | 1: 90.000đ | 5: 390.000đ | 480.000đ | Lớn hơn | hi -> 4       |
| 5 | 1: 90.000đ | 4: 250.000đ | 340.000đ | Lớn hơn | hi -> 3       |
| 6 | 1: 90.000đ | 3: 250.000đ | 340.000đ | Lớn hơn | hi -> 2       |
| 7 | 1: 90.000đ | 2: 150.000đ | 240.000đ | Lớn hơn | hi -> 1, dừng |

Kết quả: không có cặp, 7 bước. Sau bước cuối `lo == hi`, nên không thể sử dụng cùng một món hai lần.

## 4. Vì sao có thể loại bỏ một đầu

Danh mục phải được xếp tăng dần theo giá. Khi tổng ở `lo` và `hi` nhỏ hơn ngân sách, mọi món ở vị trí thấp hơn `lo` còn rẻ hơn nữa; ghép chúng với món `hi` hiện tại cũng không thể đạt ngân sách. Vì vậy loại món tại `lo` và tăng `lo`.

Khi tổng lớn hơn ngân sách, mọi món ở vị trí cao hơn `hi` còn đắt hơn; ghép chúng với món `lo` hiện tại vẫn vượt ngân sách. Vì vậy loại món tại `hi` và giảm `hi`.

Nếu danh mục không có tính chất tăng dần theo giá, các kết luận trên không đúng. Mã phụ kiện được dùng làm tiêu chí phụ để duy trì thứ tự ổn định; việc tìm cặp dựa trên thứ tự giá.

## 5. Hàm closest_pair và chạy tay

`closest_pair` dùng cùng hai con trỏ. Khi tổng không vượt ngân sách, tổng đó là một ứng viên: ghi lại cặp nếu chưa có kỷ lục hoặc nếu tổng mới lớn hơn kỷ lục. Nếu tổng nhỏ hơn hay bằng kỷ lục, giữ cặp gặp trước. Sau đó tăng `lo`: với `hi` hiện tại, các món đứng trước `lo` đã có tổng không lớn hơn ứng viên vừa xét. Khi tổng vượt ngân sách, giảm `hi` vì phải thử món đắt rẻ hơn. Không còn đủ hai vị trí thì trả kỷ lục, hoặc `None` nếu chưa có ứng viên.

Ngân sách 1.000.000đ:

| Bước | lo          | hi          | Tổng       | Kỷ lục sau bước | So sánh / dịch                             |
|------|-------------|-------------|------------|-----------------|--------------------------------------------|
| 1    | 1: 90.000đ  | 8: 890.000đ | 980.000đ   | 980.000đ        | Không vượt; lo -> 2                        |
| 2    | 2: 150.000đ | 8: 890.000đ | 1.040.000đ | 980.000đ        | Vượt; hi -> 7                              |
| 3    | 2: 150.000đ | 7: 650.000đ | 800.000đ   | 980.000đ        | Không vượt, thấp hơn kỷ lục; lo -> 3       |
| 4    | 3: 250.000đ | 7: 650.000đ | 900.000đ   | 980.000đ        | Không vượt, thấp hơn kỷ lục; lo -> 4       |
| 5    | 4: 250.000đ | 7: 650.000đ | 900.000đ   | 980.000đ        | Không vượt, thấp hơn kỷ lục; lo -> 5       |
| 6    | 5: 390.000đ | 7: 650.000đ | 1.040.000đ | 980.000đ        | Vượt; hi -> 6                              |
| 7    | 5: 390.000đ | 6: 490.000đ | 880.000đ   | 980.000đ        | Không vượt, thấp hơn kỷ lục; lo -> 6, dừng |

Kết quả: FS204 Dán màn hình + FS205 Tai nghe không dây, tổng 980.000đ, còn dư 20.000đ. Hai cặp có tổng bằng nhau không thay kỷ lục, do đó cặp gặp trước được giữ lại.

## 6. Độ phức tạp

| Thao tác             | Thời gian | Bộ nhớ phụ   |
|----------------------|-----------|--------------|
| `exact_pair`         | O(n)      | O(1)         |
| `closest_pair`       | O(n)      | O(1)         |
| `add_item`           | O(n)      | O(1)         |
| Thử mọi cặp (bản cũ) | O(n²)     | O(1)         |

Mỗi vòng của hai hàm ghép dịch `lo` hoặc `hi`, nên có tối đa `n - 1` lần tính tổng. Thêm phụ kiện tìm vị trí bằng một lần quét, sau đó chèn vào list; thao tác dịch các phần tử trong list cũng mất O(n). Với 300.000 phụ kiện, hai hàm ghép tăng tuyến tính thay vì kiểm tra xấp xỉ n(n-1)/2 cặp như cách thử mọi cặp.
