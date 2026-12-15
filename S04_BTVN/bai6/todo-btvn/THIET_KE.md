# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: (Điền họ tên của bạn)
Lớp: (Điền lớp của bạn)

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Thêm tính năng hạn của việc cho app Todo gồm hỗ trợ `--han` trong lệnh `add`, hiển thị hạn trong `list` và lệnh mới `due [<ngày>]` theo `HOP_DONG_V2.md`.
Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục (dữ liệu cũ trong `mau_du_lieu/todos_cu.json` không có trường `due`).
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Giữ nguyên hành vi ba lệnh cũ và dữ liệu cũ không có trường `due`. Ngày phải có định dạng `YYYY-MM-DD` và có thật trên lịch. Lệnh `due` chỉ đọc, không ghi dữ liệu.
Tiêu chí hoàn thành:
- Thêm việc có hạn: `node todo.js add Đặt phòng họp --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu trường `due: "2026-12-20"`.
- Thêm việc không có `--han`: `node todo.js add B` in `Đã thêm #2: B` và trong `todos.json` không có trường `due`.
- Ngày sai hoặc thiếu giá trị sau `--han`: `node todo.js add A --han 2026-02-30` hoặc `node todo.js add A --han` in một dòng lý do, thoát mã 1, giữ nguyên `todos.json`.
- Liệt kê hỗn hợp: `node todo.js list` in `#1 [ ] Đặt phòng họp (hạn 2026-12-20)` và `#2 [ ] B`, dữ liệu cũ in y như bản 1.
- Xem việc đến hạn: `node todo.js due 2026-12-20` chỉ in việc chưa xong có `due <= 2026-12-20`, xếp theo hạn tăng dần rồi số nhỏ trước, việc có hạn nhỏ hơn thêm `, quá hạn`.
- Không đưa ngày cho `due`: `node todo.js due` dùng ngày hôm nay của máy; nếu không có việc nào in `Không có việc đến hạn.` và thoát mã 0.
- Ngày `due` sai: `node todo.js due 2026-13-40` in một dòng lý do và thoát mã 1; chạy `due` không làm thay đổi `todos.json`.
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | Mở rộng `add` để nhận `--han <YYYY-MM-DD>` ở cuối, kiểm tra ngày có thật và lưu trường `due` vào `todos.json` | `node todo.js add Đặt phòng --han 2026-12-20` -> in `Đã thêm #1: Đặt phòng (hạn 2026-12-20)`; `node todo.js add A --han 2026-02-30` -> mã thoát 1 | Có dữ liệu `due` hợp lệ trong `todos.json` trước thì mới hiển thị và truy vấn được ở các bước sau |
| 2 | Cập nhật `list` để in thêm `(hạn <ngày>)` cho việc có trường `due`, giữ nguyên việc không có `due` và dữ liệu cũ | `node todo.js list` -> việc có hạn hiện `(hạn ...)`, dữ liệu từ `todos_cu.json` in y nguyên như bản lưu | Hiển thị phụ thuộc vào dữ liệu `due` đã lưu ở bước 1; tách riêng để đảm bảo không làm hỏng `list` cũ |
| 3 | Thêm lệnh `due [<ngày>]` lọc việc chưa xong, sắp xếp theo hạn tăng dần rồi `id`, đánh dấu `, quá hạn` nếu `< ngày` | `node todo.js due 2026-12-20` -> in đúng danh sách lọc/sắp xếp/quá hạn hoặc `Không có việc đến hạn.` | Logic phức tạp nhất (lọc, so sánh ngày, sắp xếp, mặc định hôm nay) nên làm cuối khi dữ liệu và hiển thị đã ổn định |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Fast | Xin duyệt từng lệnh terminal và từng thay đổi tệp | Yêu cầu rõ ràng, chỉ đụng hàm `add` và hàm kiểm tra ngày; duyệt từng thay đổi để soi kỹ logic kiểm tra ngày |
| 2 | Fast | Xin duyệt từng lệnh terminal và từng thay đổi tệp | Phạm vi rất nhỏ (chỉ sửa hàm `list`), khung đã nêu rõ định dạng nên không cần Planning |
| 3 | Planning | Xin duyệt từng lệnh terminal và từng thay đổi tệp | Lệnh `due` có nhiều nhánh (mặc định hôm nay, lọc, sắp xếp 2 tiêu chí, quá hạn, chỉ đọc) nên cần kế hoạch rõ và duyệt kỹ từng dòng diff |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Chấp nhận ngày không có thật như `2026-02-30` | Dùng `new Date("2026-02-30")` trong JS sẽ tự cuộn sang tháng 3 mà không báo lỗi nếu không kiểm tra lại năm/tháng/ngày | Chạy `node todo.js add A --han 2026-02-30` (hoặc `node kiem_tra.js 1`): nếu không thoát mã 1 là sai |
| `list` in `(hạn undefined)` hoặc làm đổi kết quả với dữ liệu cũ | Quên kiểm tra `if (t.due)` trước khi nối chuỗi `(hạn ...)` khi duyệt mảng `tasks` | Chép `todos_cu.json` sang `todos.json`, chạy `node todo.js list` và so `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` |
| `due` lấy nhầm việc đã xong hoặc đánh dấu nhầm `, quá hạn` cho việc đúng hạn hôm nay | Dễ nhầm `<=` với `<` khi kiểm tra quá hạn hoặc quên lọc `!t.done` | Chạy `node todo.js due 2026-12-20` (hoặc `node kiem_tra.js 3`): việc hạn `2026-12-20` không được có chữ `quá hạn`, việc `[x]` không được xuất hiện |
| Sửa hoặc thêm tệp ngoài `todo.js` (ví dụ `README.md`) hoặc để sót `console.log` debug | Agent thường có thói quen tự thêm tài liệu hoặc log kiểm thử | Chạy `git status --short` và `git diff --stat`: nếu thấy tệp khác ngoài `todo.js` hoặc dòng `DEBUG` sẽ phát hiện ngay |
