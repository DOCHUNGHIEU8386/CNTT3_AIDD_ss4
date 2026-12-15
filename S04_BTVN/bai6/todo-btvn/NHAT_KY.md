# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: (Điền họ tên của bạn)
- Lớp: (Điền lớp của bạn)
- Ngày làm: 2026-12-10

Mỗi bước điền một khối. Cột "Quyết định" chỉ ghi Giữ, Sửa hoặc Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

## Bước 1: add có hạn

- Chế độ và mức hỏi trước đã dùng: Fast, xin duyệt từng lệnh terminal và từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | 10/10 đạt; hỏng (nếu có): không |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ ` M todo.js` (`20 insertions(+), 3 deletions(-)`) |
| Chạy thật | `node todo.js add Đặt phòng --han 2026-12-20`, `node todo.js add A --han 2026-02-30` | Lần 1 in `Đã thêm #4: Đặt phòng (hạn 2026-12-20)`; lần 2 in `Ngày không hợp lệ: "2026-02-30".` (mã thoát 1) |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không in gì (mã thoát 0, hai bản giống nhau) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng: chỉ sửa `todo.js`, thêm `isValidDate` kiểm ngày thật trên lịch và giữ nguyên `add` cũ | Giữ | Đạt 10/10 ở `kiem_tra.js 1`, bản lưu dữ liệu cũ không đổi |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 10/10 | Sau khi xử lý: 10/10

## Bước 2: list hiện hạn

- Chế độ và mức hỏi trước đã dùng: Fast, xin duyệt từng lệnh terminal và từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | 14/14 tình huống đạt; hỏng (nếu có): không |
| Diff | `git status --short`, `git diff --stat` | Chỉ có ` M todo.js` (`2 insertions(+), 1 deletion(-)`) |
| Chạy thật | `node todo.js add "Kiểm thử" --han 2026-12-20`, `node todo.js done 4`, `node todo.js list` | In `#4 [x] Kiểm thử (hạn 2026-12-20)` và các việc cũ không hạn vẫn in nguyên |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng: chỉ sửa `todo.js`, thêm `(hạn ${t.due})` khi có `t.due` và giữ nguyên việc không có `due` | Giữ | Đạt 14/14 ở `kiem_tra.js 2`, dữ liệu cũ in y như bản lưu |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 14/14 | Sau khi xử lý: 14/14

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: Planning, xin duyệt từng lệnh terminal và từng thay đổi tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` (và `node kiem_tra.js`) | `20/20 tình huống đạt.` (6/6 tình huống bước 3 đều ĐẠT) |
| Diff | `git status --short`, `git diff --stat` | Chỉ có ` M todo.js` (`27 insertions(+), 2 deletions(-)`) |
| Chạy thật | `node todo.js due 2026-12-20`, `node todo.js due 2026-02-30` | In `#4 [ ] Hạn cũ (hạn 2026-12-10, quá hạn)` và `#5 [ ] Hạn đúng (hạn 2026-12-20)`; ngày sai in `Ngày không hợp lệ: "2026-02-30".` (mã 1) |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng: chỉ sửa `todo.js`, `due` lọc `!t.done && t.due && t.due <= targetDate`, sắp xếp theo hạn rồi `id`, không ghi `todos.json` | Giữ | Đạt 20/20 ở `kiem_tra.js`, bản lưu dữ liệu cũ không đổi |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 20/20 | Sau khi xử lý: 20/20
