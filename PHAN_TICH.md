# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|Xem lịch theo tiêu chí | criterion (str) | In từng dòng <stt>. <mã> \| <giờ> \| P<phòng> \| <phim> \| <ghế> ghế | Lỗi: Tiêu chí phải là 1, 2 hoặc 3. Không sửa lịch gốc |
|Đặt vé | code (str), seats_text (str) | Đã đặt vé suất <MÃ>, còn <n> ghế | Lỗi: Không có suất <MÃ>; Lỗi: Suất <MÃ> đã hết vé;Lỗi: Số vé phải từ 1 đến <ghế trống> |
|Xem suất còn vé | str | Danh sách suất có ghế > 0 xếp theo tiêu chí 1 | Suất về 0 ghế không xuất hiện trong danh sách |
|Thoát | str | Tạm biệt! | Menu chính khác 1-4: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4 |

## 2. Luồng chương trình
1. Khởi tạo `shows = make_shows()`.
2. Lặp vô hạn:
   - Gọi show_menu() và đọc choice
   - Nếu choice == "1": in menu phụ (1-3), đọc criterion, gọi sort_shows(shows, criterion) và show_rows(rows) trong try...except ValueError
   - Nếu choice == "2": nhập code, seats_text, gọi book(shows, code, seats_text) trong try...except ValueError
   - Nếu choice == "3": gọi still_open(shows) và show_rows(rows)
   - Nếu choice == "4": in Tạm biệt! và break
   - Khác 1-4: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2
- Cách Python so sánh hai tuple: so sánh lần lượt từng phần tử từ trái sang phải và phần tử đầu tiên khác nhau quyết định thứ tự. Nếu bằng nhau thì xét tiếp phần tử kế tiếp
- Ba khóa tuple:
  - Tiêu chí 2: (s[2], s[3])
  - Tiêu chí 2: (-s[4], s[2], s[3])
  - Tiêu chí 3: (s[1], s[2])
- Chạy tay tiêu chí 2 trên 6 suất mẫu:
  - S01: (-42, "19:30", 3)
  - S02: (-120, "09:15", 1)
  - S03: (-42, "09:15", 2)
  - S04: (0, "21:50", 1)
  - S05: (-80, "14:00", 2)
  - S06: (-42, "19:30", 1)
  - Thứ tự sau khi xếp tăng dần theo khóa: S02 -> S05 -> S03 -> S06 -> S01 -> S04

## 4. Vì sao reverse=True sai
Nếu dùng khóa (s[4], s[2], s[3]) kèm reverse=True, Python sẽ đảo ngược cả ba thành phần trong tuple. Với nhóm cùng 42 ghế, kết quả bị sai thành:
- S01 (42, "19:30", 3)
- S06 (42, "19:30", 1)
- S03 (42, "09:15", 2)

## 5. Big-O, sorted và list.sort()
- Big-O của sort_shows: O(n log n) 
- sorted(shows, ...) trả về một list mới và giữ nguyên list gốc shows không đổi.
- shows.sort(...) sắp xếp tại chỗ và trả về None để tránh nhầm lẫn rằng hàm tạo ra list mới.
