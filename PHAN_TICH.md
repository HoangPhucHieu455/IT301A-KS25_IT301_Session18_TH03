# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem lịch theo tiêu chí** | Tiêu chí (`str`: `"1"`, `"2"` hoặc `"3"`, bỏ khoảng trắng hai đầu) | Trả list mới xếp theo tiêu chí đã chọn, in dạng `<i>. <Mã> \| <Giờ> \| P<Phòng> \| <Phim> \| <Ghế> ghế`; `shows` gốc giữ nguyên thứ tự lên lịch | - **Bẫy 1 (cùng 42 ghế):** `S03 (09:15)` trước `S06 (19:30, P1)` trước `S01 (19:30, P3)`.<br>- **Bẫy 2 (cùng giờ):** phòng nhỏ hơn trước.<br>- Tiêu chí khác `1, 2, 3` (`"5"`, `"0"`, `""`): `Lỗi: Tiêu chí phải là 1, 2 hoặc 3`. |
| **2. Đặt vé** | `Mã suất` (`str`, không phân biệt hoa thường), `Số vé` (`str` số nguyên `1..ghế_trống`) | Trừ số ghế trống của suất đó, in `Đã đặt vé suất <MÃ>, còn <n> ghế` | - Mã không tồn tại (`"s09"`): `Lỗi: Không có suất S09`.<br>- **Bẫy 4 (suất `0` ghế):** `Lỗi: Suất <MÃ> đã hết vé`.<br>- Số vé `<= 0`, `> ghế trống`, thập phân, chữ, rỗng: `Lỗi: Số vé phải từ 1 đến <ghế trống>`. |
| **3. Xem suất còn vé** | Chọn `"3"` (`str`) | Lọc các suất có `ghế trống > 0`, xếp theo tiêu chí `"1"` (`giờ tăng, phòng tăng`) và hiển thị | - Suất vừa đặt về `0` ghế (`S05`, `S06`) không còn hiện.<br>- Nếu toàn bộ hết vé: in `Không còn suất nào có vé.` |
| **4. Thoát** | Chọn `"4"` (`str`) | In `Tạm biệt!` và kết thúc | - Chọn menu ngoài `1..4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. **Khởi tạo:** Gọi `shows = make_shows()` tạo danh sách 6 suất chiếu mẫu theo thứ tự lên lịch.
2. **Vòng lặp chính (`while True`):**
   - Gọi `show_menu()` và đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - **Chọn `"1"`:** In menu con 3 tiêu chí, đọc `criterion` → gọi `sort_shows(shows, criterion)` (kiểm tra tiêu chí rồi gọi `sorted()` với khóa tuple tương ứng) → hiển thị bằng `show_rows(...)` hoặc in `Lỗi: ...`.
   - **Chọn `"2"`:** Đọc `code`, `seats_text` → gọi `book(shows, code, seats_text)` (tìm suất, kiểm tra `> 0` ghế, kiểm tra `1 <= seats <= available`, trừ ghế) → in `Đã đặt vé suất ...` hoặc `Lỗi: ...`.
   - **Chọn `"3"`:** Gọi `still_open(shows)` lọc các suất `seats > 0` và gọi `sort_shows(..., "1")` → hiển thị kết quả.
   - **Chọn `"4"`:** In `Tạm biệt!` và `break`.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Khóa `tuple` của từng tiêu chí (với mỗi suất `s = [mã, phim, giờ, phòng, ghế_trống]`):
- **Tiêu chí `"1"` (giờ tăng, cùng giờ phòng tăng):** `key = lambda s: (s[2], s[3])` → `(giờ, phòng)`.
- **Tiêu chí `"2"` (ghế trống giảm, cùng ghế giờ tăng, phòng tăng):** `key = lambda s: (-s[4], s[2], s[3])` → `(-ghế_trống, giờ, phòng)`.
- **Tiêu chí `"3"` (tên phim A–Z, cùng phim giờ tăng):** `key = lambda s: (s[1], s[2])` → `(phim, giờ)`.

**Cách Python so sánh hai tuple:** Python so sánh từng cặp phần tử tương ứng từ **trái sang phải**:
1. So sánh phần tử đầu tiên (tiêu chí chính); phần tử nào nhỏ hơn thì tuple đó đứng trước.
2. Nếu phần tử đầu **bằng nhau**, mới xét tiếp phần tử thứ hai (tiêu chí phụ 1); nếu vẫn bằng nhau thì xét tiếp phần tử thứ ba (tiêu chí phụ 2).

**Chạy tay tiêu chí `"2"` (`(-ghế_trống, giờ, phòng)`) trên 6 suất mẫu:**

| Suất | Dữ liệu | Khóa `(-s[4], s[2], s[3])` | Thứ tự kết quả |
|---|---|---|---|
| `S01` | `Lật Mặt 8`, `19:30`, `P3`, `42` | `(-42, "19:30", 3)` | `5` |
| `S02` | `Doraemon`, `09:15`, `P1`, `120` | `(-120, "09:15", 1)` | `1` (`-120` nhỏ nhất) |
| `S03` | `Lật Mặt 8`, `09:15`, `P2`, `42` | `(-42, "09:15", 2)` | `3` (cùng `-42`, `"09:15" < "19:30"`) |
| `S04` | `Mai`, `21:50`, `P1`, `0` | `(0, "21:50", 1)` | `6` (`0` lớn nhất) |
| `S05` | `Doraemon`, `14:00`, `P2`, `80` | `(-80, "14:00", 2)` | `2` |
| `S06` | `Mai`, `19:30`, `P1`, `42` | `(-42, "19:30", 1)` | `4` (cùng `-42` và `"19:30"`, `1 < 3`) |

Kết quả theo tiêu chí `"2"`: **`S02, S05, S03, S06, S01, S04`**.

## 4. Vì sao reverse=True sai

Nếu dùng khóa `(ghế_trống, giờ, phòng)` kèm `reverse=True`, Python sẽ **đảo chiều toàn bộ các thành phần trong tuple** (tức xếp `ghế_trống` giảm dần, **giờ giảm dần**, **phòng giảm dần**).
- Hậu quả ở nhóm cùng **`42` ghế** (`S03`, `S06`, `S01`):
  - `(42, "19:30", 3)` (`S01`) > `(42, "19:30", 1)` (`S06`) > `(42, "09:15", 2)` (`S03`).
  - Kết quả sai cụ thể là: **`S02, S05, S01, S06, S03, S04`** (trong nhóm `42` ghế, suất tối muộn `19:30 P3` bị đẩy lên trước `19:30 P1` và trước suất sáng `09:15`!).
- Đổi dấu phần tử số `(-s[4], s[2], s[3])` giúp chỉ cột ghế trống đảo chiều giảm dần còn giờ và phòng vẫn giữ chiều tăng dần.

## 5. Big-O, sorted và list.sort()

- **Độ phức tạp của `sort_shows` (với `n` suất chiếu):**
  - **Thời gian:** **`O(n log n)`** trung bình và xấu nhất (`O(n)` tốt nhất nếu dữ liệu đã có sẵn thứ tự) nhờ thuật toán Timsort của `sorted()`. Với `n = 20.000` suất, `sorted()` chạy xong trong vài mili-giây (`< 2` giây).
  - **Bộ nhớ phụ:** **`O(n)`** để tạo list kết quả mới độ dài `n` và vùng đệm cho Timsort.
- **Sự khác biệt giữa `sorted()` và `list.sort()`:**
  - `sorted(shows, ...)` tạo và **trả về một `list` mới** đã sắp xếp, **không làm thay đổi** `shows` gốc (giữ nguyên thứ tự lên lịch ban đầu).
  - `shows.sort(...)` sắp xếp **tại chỗ (in-place)** trực tiếp trên `shows` và **trả về `None`**, làm mất thứ tự lên lịch gốc và sẽ gây `TypeError` nếu truyền thẳng kết quả vào `show_rows(...)`.
