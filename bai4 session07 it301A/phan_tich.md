# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lộ trình | Không nhập thêm | In lộ trình dạng 1. Kho Quận 1 -> 2. Chợ Bến Thành -> ... | Lộ trình rỗng (đã xóa hết điểm): Lộ trình trống. |
| 2. Chèn điểm dừng | Vị trí chèn (int từ 1 đến n + 1), tên điểm dừng (str dài 1–40 ký tự) | Đã chèn vào vị trí <i> (dịch <k> điểm). | Vị trí không phải số nguyên: Lỗi: Vị trí phải là số nguyên; vị trí ngoài khoảng: Lỗi: Vị trí phải từ 1 đến <n + 1>; tên trống hoặc quá 40 ký tự: Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự |
| 3. Xóa điểm dừng | Vị trí xóa (int từ 1 đến n) | Đã xóa <tên> (dịch <k> điểm). | Vị trí không phải số nguyên: Lỗi: Vị trí phải là số nguyên; lộ trình rỗng hoặc vị trí ngoài khoảng: Lỗi: Vị trí phải từ 1 đến <n> |
| 4. Sắp lại lộ trình | Chọn menu phụ: 1 đảo ngược; 2 bắt đầu từ điểm thứ k (int từ 1 đến n) | Chọn 1: Đã đảo ngược (<k> lần đổi chỗ).; chọn 2: Đã xoay (<k> lần đổi chỗ). | Menu phụ sai: Lựa chọn không hợp lệ.; k không phải số nguyên: Lỗi: Vị trí phải là số nguyên; k ngoài khoảng hoặc lộ trình rỗng: Lỗi: Vị trí phải từ 1 đến <n> |
| 5. Thoát & Menu chính | Lựa chọn menu (str 1–5) | Chọn 5: Chúc tài xế giao hàng thuận lợi! | Nhập sai menu chính: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình
1. Khởi tạo lộ trình ban đầu route = make_route() gồm 5 điểm dừng mẫu.
2. Vòng lặp gọi show_menu() và đọc lựa chọn choice = input("Chọn chức năng (1-5): ").strip().
3. Nếu choice không thuộc {"1", "2", "3", "4", "5"}, in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và lặp lại.
4. Thực hiện từng chức năng:
   - Chọn 1: nếu route rỗng thì in Lộ trình trống., ngược lại nối các phần tử theo định dạng "{i}. {stop}" cách nhau bởi " -> " và in ra màn hình.
   - Chọn 2: gọi read_pos("Vị trí chèn: "), đọc tên điểm dừng, gọi moved = insert_stop(route, pos, name) và in Đã chèn vào vị trí {pos} (dịch {moved} điểm).; nếu gặp ValueError thì in Lỗi: {error}.
   - Chọn 3: gọi read_pos("Vị trí xóa: "), gọi removed_name, moved = remove_stop(route, pos) và in Đã xóa {removed_name} (dịch {moved} điểm).; nếu gặp ValueError thì in Lỗi: {error}.
   - Chọn 4: in menu phụ "1. Đảo ngược lộ trình  2. Bắt đầu từ điểm thứ k"; nếu chọn 1 thì gọi swaps = reverse_route(route) và in Đã đảo ngược ({swaps} lần đổi chỗ).; nếu chọn 2 thì đọc k qua read_pos("Bắt đầu từ điểm thứ: "), gọi swaps = rotate_route(route, k) và in Đã xoay ({swaps} lần đổi chỗ).; nếu nhập sai menu phụ thì in Lựa chọn không hợp lệ.; nếu gặp ValueError thì in Lỗi: {error}.
   - Chọn 5: in Chúc tài xế giao hàng thuận lợi! và thoát vòng lặp.

## 3. Số điểm phải dịch

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | n | n - pos + 1 | 0 (vị trí n + 1) | O(n) |
| Xóa | n - 1 | n - pos | 0 (vị trí n) | O(n) |

## 4. Xoay bằng ba lần đảo
Chạy tay rotate_route(route, 3) trên 5 điểm mẫu ["Kho Quận 1", "Chợ Bến Thành", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"] (k = 3, chỉ số cắt từ 0 đến k - 2 = 1 và từ k - 1 = 2 đến 4):

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu | ["Chợ Bến Thành", "Kho Quận 1", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"] (1 lần đổi chỗ đoạn 0..1) |
| Đảo đoạn sau | ["Chợ Bến Thành", "Kho Quận 1", "Thảo Điền", "Landmark 81", "Nhà thờ Đức Bà"] (1 lần đổi chỗ đoạn 2..4) |
| Đảo cả list | ["Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền", "Kho Quận 1", "Chợ Bến Thành"] (2 lần đổi chỗ đoạn 0..4) |

Số lần đổi chỗ, bộ nhớ phụ:
- Vì sao ba lần đảo cho đúng kết quả: chia mảng thành hai phần A (k - 1 phần tử đầu) và B (n - k + 1 phần tử sau). Đảo từng phần thu được A^R B^R; đảo toàn bộ thu được (A^R B^R)^R = B A, đưa đoạn B lên đầu và đẩy đoạn A xuống cuối mà vẫn bảo toàn thứ tự tương đối bên trong mỗi đoạn.
- Số lần đổi chỗ theo n: đoạn đầu có k - 1 phần tử tốn (k - 1) // 2 lần đổi chỗ; đoạn sau có n - k + 1 phần tử tốn (n - k + 1) // 2 lần đổi chỗ; cả danh sách tốn n // 2 lần đổi chỗ. Tổng số lần đổi chỗ xấp xỉ n (tối đa n lần đổi chỗ).
- Bộ nhớ phụ so với cách cắt lát: cách đảo tại chỗ chỉ dùng biến tạm và hai chỉ số nên bộ nhớ phụ là O(1), trong khi cách cắt lát route[k - 1:] + route[:k - 1] tạo ra các bản sao list mới tốn O(n) bộ nhớ phụ.