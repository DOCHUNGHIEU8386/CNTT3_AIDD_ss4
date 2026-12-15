# Lời giao cho từng bước

Họ tên: (Điền họ tên của bạn)
Lớp: (Điền lớp của bạn)

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Mở rộng lệnh `add` trong app Todo để hỗ trợ thêm `--han <YYYY-MM-DD>` ở cuối lệnh và lưu trường `due` vào `todos.json`.
Bối cảnh: App Todo chạy bằng Node 22, tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Khi không có `--han`, lệnh `add` lưu `{ id, title, done }` và in `Đã thêm #<số>: <tên việc>`.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Giữ nguyên hành vi `add` khi không có `--han` (không thêm trường `due` vào object việc). Ngày phải đúng định dạng `YYYY-MM-DD` và có thật trên lịch (ví dụ `2026-02-30` là sai). Nếu có `--han` nhưng thiếu ngày hoặc ngày sai thì in một dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
Tiêu chí hoàn thành:
- Thêm việc có hạn nhiều từ: `node todo.js add Đặt phòng họp --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due: "2026-12-20"` trong `todos.json`.
- Thêm việc không có `--han`: `node todo.js add Việc B` in `Đã thêm #2: Việc B` và không có trường `due` trong `todos.json`.
- Ngày sai định dạng hoặc không có thật: `node todo.js add A --han 20-12-2026` hoặc `node todo.js add A --han 2026-02-30` in một dòng lý do, thoát mã 1, giữ nguyên dữ liệu.
- Thiếu giá trị sau `--han`: `node todo.js add A --han` in một dòng lý do, thoát mã 1, giữ nguyên dữ liệu.
- Lệnh cũ `list` và `done`: `node todo.js list` và `node todo.js done 1` chạy y như trước.
```

## Bước 2

```text
Mục tiêu: Cập nhật lệnh `list` trong `todo.js` để in thêm `(hạn <ngày>)` cho các việc có trường `due`, đồng thời giữ nguyên cách in đối với việc không có hạn và dữ liệu cũ.
Bối cảnh: Bước 1 đã hoàn thành: lệnh `add` đã hỗ trợ `--han <YYYY-MM-DD>`, kiểm tra ngày hợp lệ và lưu trường `due` vào `todos.json`; việc không có `--han` và dữ liệu cũ trong `mau_du_lieu/todos_cu.json` không có trường `due`.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không làm thay đổi lệnh `add` và `done` (lệnh `done` không được làm mất trường `due`). Việc không có trường `due` phải in y như bản cũ (`#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`).
Tiêu chí hoàn thành:
- Liệt kê việc có hạn và không hạn: có #1 "A" (`due: "2026-12-20"`) và #2 "B" (không `due`), `node todo.js list` in `#1 [ ] A (hạn 2026-12-20)` và `#2 [ ] B`.
- Việc đã xong vẫn hiện hạn: sau `node todo.js done 1`, `node todo.js list` in `#1 [x] A (hạn 2026-12-20)` và `todos.json` vẫn giữ `due`.
- Dữ liệu cũ không có `due`: chép `mau_du_lieu/todos_cu.json` sang `todos.json`, `node todo.js list` in đúng 3 dòng như bản cũ, không sập.
- Lệnh `add` có hạn ở bước 1 vẫn hoạt động đúng: `node todo.js add Việc mới --han 2026-12-25` in `Đã thêm #<số>: Việc mới (hạn 2026-12-25)`.
```

## Bước 3

```text
Mục tiêu: Thêm lệnh `due [<ngày>]` vào `todo.js` để liệt kê các việc chưa xong có hạn đến hoặc trước `<ngày>` (mặc định là ngày hôm nay của máy), sắp xếp theo hạn tăng dần rồi theo số thứ tự và đánh dấu quá hạn.
Bối cảnh: Bước 1 và Bước 2 đã hoàn thành: lệnh `add` đã hỗ trợ `--han <YYYY-MM-DD>` và kiểm tra ngày hợp lệ bằng `isValidDate`; lệnh `list` đã hiển thị `(hạn <ngày>)` cho các việc có `due` và giữ nguyên việc không có `due`. Dữ liệu lưu trong `todos.json`.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Lệnh `due` chỉ đọc `todos.json`, tuyệt đối không ghi hay sửa dữ liệu. Không làm thay đổi hành vi các lệnh `add`, `list`, `done`. Nếu `<ngày>` sai định dạng `YYYY-MM-DD` hoặc không có thật trên lịch thì in một dòng lý do ra stderr và thoát mã 1.
Tiêu chí hoàn thành:
- Lọc và sắp xếp đúng hạn: với #1 hạn `2026-12-10` chưa xong, #2 hạn `2026-12-20` chưa xong, #3 hạn `2026-12-20` đã xong, #4 không có hạn, chạy `node todo.js due 2026-12-20` chỉ in `#1 [ ] ... (hạn 2026-12-10, quá hạn)` rồi `#2 [ ] ... (hạn 2026-12-20)`.
- Không đưa ngày lấy hôm nay: `node todo.js due` tự lấy ngày hôm nay theo máy (`YYYY-MM-DD`) để lọc và đánh dấu quá hạn.
- Không có việc nào đến hạn: `node todo.js due 2026-01-01` in đúng `Không có việc đến hạn.` và thoát mã 0.
- Ngày truyền vào không hợp lệ: `node todo.js due 2026-02-30` in một dòng lý do, thoát mã 1 và không sửa `todos.json`.
```
