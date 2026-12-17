# Quy ước làm việc: Thư viện sách

## Lệnh
- Chạy bộ test hợp đồng: `npm test`
- Chạy thử ứng dụng trên bản sao dữ liệu: `node scripts/try.js books`
- Chạy thử nhiều lệnh nối nhau trên cùng bản sao: `node scripts/try.js borrow S03 BD05 + books`
- Tìm sách theo từ khóa không dấu: `node scripts/try.js search mang`

## Cấu trúc thư mục
- `src/app.js`: điểm vào CLI (`run(params)`), xử lý các lệnh.
- `src/store.js`: `readData`, `writeData` đọc/ghi JSON theo `APP_DATA` hoặc `data/`.
- `src/dates.js`: `today()`, `isDate`, `addDays`, `daysBetween`, `formatDate`, `weekday`.
- `data/`: dữ liệu thật (`books.json`, `readers.json`, `loans.json`).
- `docs/contract.md`: hợp đồng cố định 4 lệnh (`books`, `borrow`, `return`, `overdue`).
- `test/contract.test.js`: bộ test hợp đồng gốc (18 ca).
- `scripts/try.js`: chạy thử app trên bản sao `data/` với `TODAY=2026-12-18`.

## Quy ước code
- Node.js thuần (CommonJS), giữ `run(params)` trả `{ code, lines, errors }`.
- Đọc và ghi dữ liệu chỉ qua `readData` và `writeData` của `src/store.js`.
- Lấy ngày hôm nay chỉ qua `today()` của `src/dates.js`.
- Thành công in qua `lines` (`console.log`, mã thoát 0); lỗi in qua `errors` (`console.error`, mã thoát 1) và giữ nguyên dữ liệu.
- Mã sách, bạn đọc, phiếu không phân biệt hoa thường và bỏ khoảng trắng hai đầu.
- Câu in ra, câu lỗi và thứ tự kiểm lỗi tuân thủ đúng từng chữ trong `docs/contract.md`.

## Không được làm
- Không sửa tay các tệp trong `data/`.
- Không sửa `test/contract.test.js`, `docs/contract.md`, `scripts/try.js`, `package.json`.
- Không cài thêm gói npm (`npm install`).
- Không tự chạy `git add` hoặc `git commit`.
