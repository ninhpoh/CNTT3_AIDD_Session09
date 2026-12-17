# Spec: Quản lý thư viện sách

Người duyệt: hieunv-0908 · Trạng thái: đã duyệt

## User story

Là chị Ngọc (phụ trách thư viện câu lạc bộ Đọc sách), mình muốn quản lý mượn/trả sách, theo dõi phiếu quá hạn và tìm nhanh sách theo từ khóa không dấu, để không phải dò sổ tay từng dòng khi bạn đọc hỏi hoặc đến mượn/trả sách.

## Tiêu chí chấp nhận

1. Xem danh sách sách và số bản còn: `node scripts/try.js books` → `S01 | Lập trình JavaScript cơ bản | Nguyễn Văn Hùng | còn 1/2` (dòng đầu) và `S08 | Toán rời rạc | Bùi Thanh Tâm | còn 1/2` (dòng cuối) → mã thoát 0.
2. Mượn sách hợp lệ (hạn trả cộng 14 ngày): `node scripts/try.js borrow S03 BD05` → `Đã tạo phiếu PM010: S03 cho BD05, hạn trả 01/01/2027` → mã thoát 0.
3. Mượn sách với mã viết thường và kiểm tra số bản còn giảm: `node scripts/try.js borrow s03 bd05 + books` → `Đã tạo phiếu PM010: S03 cho BD05, hạn trả 01/01/2027` và `S03 | Mạng máy tính nhập môn | Trần Quốc Bảo | còn 1/3` → mã thoát 0.
4. Lỗi mượn sách khi thiếu tham số: `node scripts/try.js borrow S03` → `Cách dùng: node src/app.js borrow <mã sách> <mã bạn đọc>` → mã thoát 1.
5. Lỗi mượn sách khi không có mã sách: `node scripts/try.js borrow S99 BD05` → `Không có sách S99` → mã thoát 1.
6. Lỗi mượn sách khi không có mã bạn đọc: `node scripts/try.js borrow S03 BD09` → `Không có bạn đọc BD09` → mã thoát 1.
7. Lỗi mượn sách khi bạn đọc đang có phiếu quá hạn: `node scripts/try.js borrow S03 BD04` → `BD04 có sách quá hạn, cần trả trước khi mượn` → mã thoát 1.
8. Lỗi mượn sách khi bạn đọc đang giữ đủ 3 cuốn: `node scripts/try.js borrow S01 BD03` → `BD03 đang mượn 3 cuốn, không mượn thêm được` → mã thoát 1.
9. Lỗi mượn sách khi sách đã hết bản: `node scripts/try.js borrow S02 BD05` → `Sách S02 đã hết bản` → mã thoát 1.
10. Trả sách đúng hạn: `node scripts/try.js return PM004` → `Đã trả phiếu PM004: S03 của BD03` → mã thoát 0.
11. Trả sách trễ hạn (tính số ngày trễ): `node scripts/try.js return PM003` → `Đã trả phiếu PM003: S04 của BD04 (trễ 8 ngày)` → mã thoát 0.
12. Lỗi trả sách khi thiếu mã phiếu hoặc không có phiếu hoặc đã trả: `node scripts/try.js return PM999` → `Không có phiếu PM999` → mã thoát 1; `node scripts/try.js return PM001` → `Phiếu PM001 đã trả ngày 02/12/2026` → mã thoát 1.
13. Xem danh sách phiếu quá hạn (sắp theo hạn sớm trước): `node scripts/try.js overdue` → `PM003 | S04 | BD04 | hạn 10/12/2026 | trễ 8 ngày` → mã thoát 0.
14. Tìm sách theo tên hoặc tác giả không dấu (lệnh mới search): `node scripts/try.js search mang` → `S03 | Mạng máy tính nhập môn | Trần Quốc Bảo | còn 2/3` → mã thoát 0.
15. Tìm sách theo tên tác giả viết thường không dấu: `node scripts/try.js search hung` → `S01 | Lập trình JavaScript cơ bản | Nguyễn Văn Hùng | còn 1/2` → mã thoát 0.
16. Tìm sách khi không có kết quả: `node scripts/try.js search python` → `Không tìm thấy sách với từ khóa python` → mã thoát 0.
17. Lỗi tìm sách khi thiếu từ khóa: `node scripts/try.js search` → `Cách dùng: node src/app.js search <từ khóa>` → mã thoát 1.

## Ngoài phạm vi

- Không có lệnh thêm, sửa hoặc xóa sách và bạn đọc (chị Ngọc tự sửa tệp JSON khi cần).
- Không phân trang, không sắp xếp tùy biến kết quả tìm kiếm hay thống kê theo tháng.
- Không xây dựng giao diện web hay gửi thông báo nhắc hạn tự động.
