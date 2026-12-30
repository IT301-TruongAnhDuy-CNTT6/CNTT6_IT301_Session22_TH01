# Phân tích và thiết kế: ghép sách dùng hết phiếu quà tặng Fahasa

## 1. Input / Output

| Hàm / chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Trường hợp biên và thông báo |
|---|---|---|---|
| `make_books()` | Không có | Trả danh sách 8 bộ `(mã, tên, giá)` theo thứ tự nhập kho, chưa sắp xếp theo giá. | Có thể thay bằng danh sách rỗng để kiểm tra kho rỗng. |
| `money(value)` | `value`: số nguyên tiền | Trả chuỗi có dấu chấm phân cách hàng nghìn và hậu tố `đ`, ví dụ `200000` thành `200.000đ`. | Chỉ dùng để định dạng kết quả; không thay đổi giá trị tiền. |
| `check_amount(text)` | `text`: chuỗi số tiền, có thể có dấu chấm phân cách | Trả số nguyên trong khoảng 1.000 đến 5.000.000. | Chuỗi có chữ, rỗng hoặc ngoài khoảng gây `ValueError("Số tiền phải là số nguyên từ 1000 đến 5000000")`. |
| `find_pair(books, voucher)` | `books`: list các bộ `(mã, tên, giá)`; `voucher`: số nguyên | Trả `(cuốn trước, cuốn sau)` theo thứ tự xuất hiện trong kho nếu tổng giá bằng phiếu. | Không có cặp hoặc kho rỗng trả `None`. Không được dùng một cuốn hai lần. Hai cuốn khác nhau cùng giá vẫn ghép được. Không sửa danh sách sách. |
| `find_many(books, text)` | `books`: danh sách sách; `text`: các phiếu dạng chuỗi, ngăn cách bằng `;` | Trả list `(giá trị phiếu, cặp sách hoặc None)` theo thứ tự phiếu nhập. Bỏ qua mục rỗng giữa các dấu `;`. | Chuỗi chỉ có khoảng trắng/dấu `;` gây `ValueError("Chưa nhập phiếu nào")`. Phiếu sai thứ k gây `ValueError("Phiếu thứ k: Số tiền phải là số nguyên từ 1000 đến 5000000")`; hàm không trả danh sách kết quả một phần. |
| `add_book(books, codes, code, name, price_text)` | Danh sách sách, set mã đang có, mã, tên và giá dạng chuỗi | Chuẩn hóa mã thành chữ hoa, bỏ khoảng trắng thừa ở mã/tên; thêm bộ sách vào cuối `books`, cập nhật `codes`, trả bộ vừa thêm. | Mã sai: `Mã sách phải có dạng FH và 3 chữ số`; mã trùng: `Mã sách đã có: <mã>`; tên rỗng hoặc dài hơn 40 ký tự: `Tên sách phải có từ 1 đến 40 ký tự`; giá sai dùng thông báo của `check_amount`. Chỉ cập nhật hai cấu trúc sau khi tất cả dữ liệu hợp lệ. |
| Chức năng 1 — Xem sách | Chọn `1` | In từng sách theo thứ tự nhập kho, STT bắt đầu từ 1, sau đó in `Có <n> cuốn`. | Kho rỗng in `Có 0 cuốn`. |
| Chức năng 2 — Tìm một phiếu | Chọn `2`, nhập một giá trị phiếu | In cặp sách hoặc `Phiếu <giá>: không có hai cuốn nào vừa đúng`. | Giá sai in `Lỗi: Số tiền phải là số nguyên từ 1000 đến 5000000`. |
| Chức năng 3 — Tìm nhiều phiếu | Chọn `3`, nhập các giá trị cách nhau bằng `;` | In một dòng cho mỗi phiếu theo đúng thứ tự nhập. | Danh sách rỗng in `Lỗi: Chưa nhập phiếu nào`. Phiếu thứ k sai in `Lỗi: Phiếu thứ k: ...` và không in dòng kết quả nào của lượt đó. |
| Chức năng 4 — Thêm sách | Chọn `4`, nhập mã, tên, giá | Thêm sách vào cuối kho và in `Đã thêm <mã> \| <tên> \| <giá>`. | Dữ liệu sai in đúng thông báo lỗi tương ứng; kho và set mã không bị cập nhật. |
| Chức năng 5 — Thoát | Chọn `5` | In `Kho có <n> cuốn. Tạm biệt!` rồi kết thúc. | Lựa chọn ngoài `1` đến `5` in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và tiếp tục menu. |

## 2. Luồng chương trình

1. Tạo `books` bằng `make_books()` và tạo `codes` từ mã của các sách ban đầu.
2. In menu và đọc lựa chọn.
3. Nếu chọn xem sách, duyệt danh sách theo thứ tự hiện tại, đánh STT từ 1 và in số lượng.
4. Nếu chọn tìm một phiếu, kiểm tra chuỗi tiền bằng `check_amount()`, gọi `find_pair()`, sau đó dùng `show_pair()` để in kết quả. Bắt `ValueError` và in sau tiền tố `Lỗi:`.
5. Nếu chọn nhiều phiếu, gọi `find_many()` trước. Chỉ khi hàm trả về thành công mới duyệt kết quả để in. Vì vậy nếu một phiếu sai, không có phiếu nào trong lượt đó được in ra.
6. Nếu chọn thêm sách, đọc đủ mã, tên, giá; gọi `add_book()`. Hàm chỉ thêm vào `books` và `codes` sau khi mọi bước kiểm tra hoàn tất.
7. Nếu chọn thoát, in tổng số sách và `break`. Lựa chọn khác chỉ in thông báo không hợp lệ rồi quay lại menu.

Mã giả:

```text
books = make_books()
codes = tập mã của books
lặp:
    in menu, đọc choice
    nếu choice == 1: in từng sách và số lượng
    nếu choice == 2: kiểm tra một phiếu, tìm cặp, in kết quả
    nếu choice == 3: kiểm tra toàn bộ phiếu, tìm và in từng kết quả
    nếu choice == 4: kiểm tra và thêm sách
    nếu choice == 5: in số sách, kết thúc vòng lặp
    nếu khác: in lựa chọn không hợp lệ
    nếu dữ liệu không hợp lệ: in "Lỗi: <thông báo>" và tiếp tục
```

## 3. Các bước và lưu đồ của `find_pair`; chạy tay phiếu 200.000đ

### Các bước thuật toán

- **B1:** Tạo từ điển rỗng `seen`. Khóa là giá sách đã gặp, giá trị là bộ thông tin của cuốn sách đầu tiên có giá đó.
- **B2:** Duyệt từng cuốn theo thứ tự nhập kho, lấy `price`.
- **B3:** Tính `need = voucher - price`.
- **B4:** Tra `need` trong `seen`. Nếu đã có, trả về `(seen[need], book)` ngay. Cuốn trong từ điển xuất hiện trước cuốn hiện tại nên thứ tự cặp đúng thứ tự kho.
- **B5:** Nếu chưa có cặp, ghi `price` vào `seen` nếu giá đó chưa xuất hiện. Không ghi đè cuốn đầu tiên cùng giá.
- **B6:** Hết danh sách mà không tìm thấy thì trả `None`.

### Lưu đồ

```text
                 Bắt đầu
                    |
              seen = {} ; j = 0
                    |
             Còn cuốn sách?
              /          \
            Không         Có
             |             |
          Trả None     Lấy book, price
                           |
                   need = voucher - price
                           |
                 need có trong seen?
                    /          \
                  Có           Không
                  |              |
          Trả seen[need],   Ghi price -> book
                book        nếu chưa có khóa
                  |              |
                Kết thúc      Xét cuốn kế tiếp
                                 |
                        quay lại kiểm tra
```

### Bảng chạy tay với phiếu 200.000đ

Từ điển trong bảng viết dạng `{giá: mã sách}`. Thuật toán dừng ngay khi tìm được cặp ở FH104.

| Cuốn đang xét | Giá cần tìm `200.000 - giá` | Đã có trong từ điển? | Từ điển sau bước |
|---|---:|---|---|
| FH101 — Dế Mèn phiêu lưu ký, 65.000đ | 135.000 | Chưa | `{65000: FH101}` |
| FH102 — Tuổi thơ dữ dội, 120.000đ | 80.000 | Chưa | `{65000: FH101, 120000: FH102}` |
| FH103 — Số đỏ, 85.000đ | 115.000 | Chưa | `{65000: FH101, 120000: FH102, 85000: FH103}` |
| FH104 — Đất rừng phương Nam, 135.000đ | 65.000 | Có, FH101 | Từ điển không đổi; trả `(FH101, FH104)` và dừng |

Kết quả là `FH101` giá 65.000đ cộng `FH104` giá 135.000đ bằng đúng 200.000đ. Các cuốn được trả theo thứ tự xuất hiện trong kho.

## 4. Tra trước, ghi sau; hai cuốn cùng giá

### Vì sao phải tra trước rồi mới ghi?

Nếu ghi giá hiện tại vào `seen` trước khi tra `need`, một cuốn có thể tự ghép với chính nó. Ví dụ phiếu 240.000đ, kho chỉ có một cuốn giá 120.000đ là FH102. Khi duyệt theo thứ tự ngược, trước khi xét FH102, từ điển chưa có giá 120.000đ. Nếu thuật toán ghi `seen[120000] = FH102` trước, rồi tra `need = 240000 - 120000 = 120000`, nó lập tức tìm thấy chính FH102 và trả về `(FH102, FH102)`. Đây không phải hai cuốn khác nhau. Khi tra trước, khóa 120.000đ chưa có nên không ghép được; sau đó mới ghi FH102. Không có cuốn 120.000đ thứ hai thì kết quả cuối cùng là `None`.

### Vì sao hai cuốn cùng giá vẫn ghép được?

Với phiếu 170.000đ, FH103 và FH105 đều có giá 85.000đ. Khi gặp FH103, `need` cũng là 85.000đ nhưng từ điển chưa có khóa này; sau bước tra, FH103 được ghi vào `seen`. Khi gặp FH105, phép tra 85.000đ tìm thấy FH103 và trả `(FH103, FH105)`. Hai cuốn là hai phần tử khác nhau, dù giá giống nhau. Từ điển giữ cuốn đầu tiên của mỗi mức giá để thứ tự ghép ổn định.

### Các bẫy dữ liệu

- **Một cuốn không được dùng hai lần:** `find_pair()` chỉ tìm trong các cuốn đã xét trước cuốn hiện tại, do thao tác tra luôn đứng trước thao tác ghi.
- **Không có cặp hoặc kho rỗng:** vòng lặp không tìm thấy thì trả `None`, không truy cập chỉ số nào ngoài danh sách.
- **Dữ liệu nhập sai:** `check_amount()` xác thực giá; `find_many()` bỏ mục rỗng nhưng báo lỗi có số thứ tự cho phiếu sai; `add_book()` chuẩn hóa và xác thực mã, tên, giá trước khi cập nhật.
- **Kho lớn:** `find_pair()` không sắp xếp, không sửa list sách và chỉ duyệt một lượt.

## 5. Số cặp của vét cạn và Big-O

Với `n` cuốn sách, số cặp khác nhau cần thử trong cách vét cạn là:

\[
\frac{n(n-1)}{2}
\]

- Với 8 cuốn: `8 × 7 / 2 = 28` cặp.
- Với 200.000 cuốn: `200.000 × 199.999 / 2 = 19.999.900.000` cặp, xấp xỉ 20 tỷ cặp.

| Cách làm | Thời gian tìm một phiếu | Bộ nhớ phụ | Giải thích |
|---|---|---|---|
| Vét cạn | `O(n²)` | `O(1)` | Thử từng cặp `i < j` cho đến khi thấy cặp hoặc hết danh sách. |
| Bảng băm duyệt một lượt | `O(n)` trung bình | `O(n)` | Mỗi cuốn tính một giá còn thiếu, tra từ điển trung bình `O(1)`, rồi ghi giá đã gặp. |

Với 200.000 cuốn, vét cạn có thể phải xét gần 20 tỷ cặp nên không phù hợp cho mỗi lượt tìm tại quầy. Cách bảng băm chỉ đi qua tối đa 200.000 cuốn, đổi lại cần bộ nhớ cho từ điển `seen` tối đa khoảng `n` khóa. Nếu tìm `m` phiếu lần lượt, thời gian trung bình là `O(m × n)`; mỗi lần tìm tạo từ điển phụ tối đa `O(n)`.

## 6. Kết quả chạy và đối chiếu

Kịch bản kiểm tra trong `kiem_tra.py` có bốn mục:

1. Tìm hai cuốn: cặp 200.000đ, cặp hai cuốn cùng giá 85.000đ, phiếu 240.000đ chỉ có một cuốn 120.000đ, phiếu không có cặp và kho rỗng; đồng thời kiểm tra list sách không bị sửa.
2. Tìm nhiều phiếu, bỏ qua mục rỗng, báo lỗi phiếu thứ 2, thêm FH109, cập nhật set mã và không thêm dữ liệu sai.
3. Tìm trên kho 200.000 cuốn với thời hạn 2 giây, kiểm tra cả trường hợp không có cặp và cặp nằm ở cuối danh sách.
4. Chạy `main.py` tự động để kiểm tra thứ tự hiển thị, các thông báo lỗi và thao tác thoát.

Kết quả mong đợi khi chạy `python kiem_tra.py`:

```text
ĐẠT      | Tìm hai cuốn: cùng giá, không ghép một cuốn với chính nó, không có cặp, kho rỗng
ĐẠT      | Tìm cho nhiều phiếu, thêm sách và kiểm tra dữ liệu
ĐẠT      | Kho 200.000 cuốn trong 2 giây
ĐẠT      | Chạy thử main.py theo kịch bản phím
Kết quả: 4/4 mục đạt
```

## 7. Kết luận

Bảng băm duyệt một lượt giải quyết được hạn chế tốc độ của vét cạn. Điều kiện quan trọng là **tra giá còn thiếu trước khi ghi giá hiện tại** để bảo đảm hai cuốn là hai cuốn khác nhau. Cách làm vẫn giữ nguyên thứ tự nhập kho, xử lý được hai cuốn cùng giá, trả `None` khi không có cặp và không làm thay đổi danh sách sách trong quá trình tìm kiếm.
