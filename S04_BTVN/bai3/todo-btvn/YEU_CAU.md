# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo, mở lại một việc đã đánh dấu xong để nó trở lại trạng thái chưa xong.
Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi `list` có dạng `#<số> [ ] <tên việc>` hoặc `#<số> [x] <tên việc>`.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên hay đổi cách lưu của `todos.json`. Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
Tiêu chí hoàn thành:
- Có việc #1 đã xong ("Đặt phòng họp"): `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` và thoát mã 0; chạy `node todo.js list` thấy `#1 [ ] Đặt phòng họp`, các việc khác giữ nguyên.
- Thiếu số: `node todo.js undone` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Số không hợp lệ: `node todo.js undone abc` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Số không có trong danh sách: `node todo.js undone 99` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Việc đó chưa xong: `node todo.js undone 2` (với #2 đang `[ ]`) in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ: `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` in và lưu đúng như trước.
```
