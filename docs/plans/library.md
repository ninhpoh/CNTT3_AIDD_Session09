# Plan: Quản lý thư viện sách

**Spec:** `docs/specs/library.md`

### Task 1: Hàm dùng chung và lệnh `books`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `readData`, `writeData` (`src/store.js`); `today`, `addDays`, `daysBetween`, `formatDate` (`src/dates.js`).
- Produces: `normalizeCode`, `availableCopies`, `formatBookLine`, `handleBooks`, bộ định tuyến lệnh trong `run(params)`.

**Các bước:**
1. Thêm hàm `normalizeCode(s)` chuẩn hóa chuỗi bỏ khoảng trắng hai đầu và viết hoa; hàm `availableCopies(book, loans)` tính `book.copies` trừ số phiếu có `return_date === null` của sách đó; hàm `formatBookLine(book, loans)` trả `<mã> | <tên> | <tác giả> | còn <còn>/<tổng>`.
2. Thêm `handleBooks()` đọc `books` và `loans` qua `readData`, trả `{ code: 0, lines }` theo thứ tự trong `books.json`.
3. Cập nhật `run(params)` để nhận lệnh `books` (lệnh khác tạm giữ trả `USAGE`, mã thoát 1).
4. Dừng để người duyệt đọc diff (không commit).

- Run: `node scripts/try.js books`
- Expected: `S01 | Lập trình JavaScript cơ bản | Nguyễn Văn Hùng | còn 1/2` (dòng đầu), `S08 | Toán rời rạc | Bùi Thanh Tâm | còn 1/2` (dòng cuối), `mã thoát 0`

### Task 2: Lệnh `borrow` và 6 bước kiểm lỗi

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `normalizeCode`, `availableCopies` (Task 1).
- Produces: `nextLoanCode(loans)`, `handleBorrow(args)`.

**Các bước:**
1. Thêm `nextLoanCode(loans)` tìm số lớn nhất từ mã `PMxxx`, cộng 1 và đệm 3 chữ số (`PM009` → `PM010`).
2. Thêm `handleBorrow(args)` kiểm tra đúng thứ tự 6 lỗi theo `docs/contract.md`: thiếu tham số → `Cách dùng: node src/app.js borrow <mã sách> <mã bạn đọc>`; không có sách → `Không có sách <chữ nhập>`; không có bạn đọc → `Không có bạn đọc <chữ nhập>`; bạn đọc có phiếu quá hạn (`return_date === null && due_date < today()`) → `<mã> có sách quá hạn, cần trả trước khi mượn`; đang giữ đủ 3 cuốn → `<mã> đang mượn 3 cuốn, không mượn thêm được`; hết bản → `Sách <mã> đã hết bản`.
3. Khi hợp lệ: tạo phiếu mới với `borrow_date: today()`, `due_date: addDays(today(), 14)`, `return_date: null`, ghi `loans` qua `writeData`, trả `Đã tạo phiếu <mã phiếu>: <mã sách> cho <mã bạn đọc>, hạn trả <dd/mm/yyyy>`, mã thoát 0.
4. Nối lệnh `borrow` vào `run(params)` và dừng để đọc diff.

- Run: `node scripts/try.js borrow S03 BD05` và `node scripts/try.js borrow s03 bd05 + books` và `node scripts/try.js borrow S03 BD04` và `node scripts/try.js borrow S01 BD03` và `node scripts/try.js borrow S02 BD05` và `node scripts/try.js borrow S99 BD05` và `node scripts/try.js borrow S03 BD09` và `node scripts/try.js borrow S03`
- Expected: `Đã tạo phiếu PM010: S03 cho BD05, hạn trả 01/01/2027` (`mã thoát 0`), `S03 | Mạng máy tính nhập môn | Trần Quốc Bảo | còn 1/3`, `BD04 có sách quá hạn, cần trả trước khi mượn` (`mã thoát 1`), `BD03 đang mượn 3 cuốn, không mượn thêm được` (`mã thoát 1`), `Sách S02 đã hết bản` (`mã thoát 1`), `Không có sách S99` (`mã thoát 1`), `Không có bạn đọc BD09` (`mã thoát 1`), `Cách dùng: node src/app.js borrow <mã sách> <mã bạn đọc>` (`mã thoát 1`)

### Task 3: Lệnh `return` và tính số ngày trễ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `normalizeCode` (Task 1).
- Produces: `handleReturn(args)`.

**Các bước:**
1. Thêm `handleReturn(args)` kiểm tra thứ tự: thiếu mã phiếu → `Cách dùng: node src/app.js return <mã phiếu>`; không có phiếu → `Không có phiếu <chữ nhập>`; phiếu đã trả (`return_date !== null`) → `Phiếu <mã> đã trả ngày <dd/mm/yyyy>`.
2. Khi hợp lệ: gán `return_date = today()`, ghi `loans` qua `writeData`. Tính `late = daysBetween(loan.due_date, today())`; nếu `late > 0` thì thêm ` (trễ <late> ngày)` vào câu `Đã trả phiếu <mã>: <sách> của <bạn đọc>`.
3. Nối lệnh `return` vào `run(params)` và dừng để đọc diff.

- Run: `node scripts/try.js return PM004` và `node scripts/try.js return PM003` và `node scripts/try.js return PM999` và `node scripts/try.js return PM001`
- Expected: `Đã trả phiếu PM004: S03 của BD03` (`mã thoát 0`), `Đã trả phiếu PM003: S04 của BD04 (trễ 8 ngày)` (`mã thoát 0`), `Không có phiếu PM999` (`mã thoát 1`), `Phiếu PM001 đã trả ngày 02/12/2026` (`mã thoát 1`)

### Task 4: Lệnh `overdue` liệt kê phiếu quá hạn

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `today`, `daysBetween`, `formatDate` (`src/dates.js`).
- Produces: `handleOverdue()`.

**Các bước:**
1. Thêm `handleOverdue()` lọc các phiếu có `return_date === null && due_date < today()`.
2. Nếu không có phiếu quá hạn thì trả `Không có phiếu quá hạn` (mã thoát 0); ngược lại sắp xếp theo `due_date` tăng dần rồi `code` tăng dần và định dạng `<mã phiếu> | <mã sách> | <mã bạn đọc> | hạn <dd/mm/yyyy> | trễ <n> ngày`.
3. Nối lệnh `overdue` vào `run(params)` và dừng để đọc diff.

- Run: `node scripts/try.js overdue` và `npm test`
- Expected: `PM003 | S04 | BD04 | hạn 10/12/2026 | trễ 8 ngày` (`mã thoát 0`) và `npm test` đạt `18/18` ca qua.

### Task 5: Lệnh `search` tìm sách không dấu và cập nhật `AGENTS.md`

**Files:**
- Modify: `src/app.js`
- Modify: `AGENTS.md`

**Interfaces:**
- Consumes: `availableCopies`, `formatBookLine` (Task 1).
- Produces: `unaccent(text)`, `handleSearch(args)`.

**Các bước:**
1. Thêm hàm `unaccent(text)` bỏ dấu tiếng Việt, chuyển chữ thường, chuẩn hóa khoảng trắng; thêm dòng hướng dẫn lệnh `search <từ khóa>` vào `USAGE`.
2. Thêm `handleSearch(args)`: thiếu từ khóa trả `Cách dùng: node src/app.js search <từ khóa>` (mã thoát 1); ghép từ khóa nếu có nhiều từ, tìm sách có `name` hoặc `author` chứa từ khóa không dấu; không có kết quả trả `Không tìm thấy sách với từ khóa <từ khóa>` (mã thoát 0); có kết quả trả danh sách theo định dạng `formatBookLine` (mã thoát 0).
3. Thêm dòng lệnh thử `search` vào mục `## Lệnh` của `AGENTS.md`.
4. Dừng để đọc diff.

- Run: `node scripts/try.js search mang` và `node scripts/try.js search hung` và `node scripts/try.js search python` và `node scripts/try.js search` và `npm test`
- Expected: `S03 | Mạng máy tính nhập môn | Trần Quốc Bảo | còn 2/3` (`mã thoát 0`), `S01 | Lập trình JavaScript cơ bản | Nguyễn Văn Hùng | còn 1/2` (`mã thoát 0`), `Không tìm thấy sách với từ khóa python` (`mã thoát 0`), `Cách dùng: node src/app.js search <từ khóa>` (`mã thoát 1`), `npm test` đạt `18/18` ca qua.
