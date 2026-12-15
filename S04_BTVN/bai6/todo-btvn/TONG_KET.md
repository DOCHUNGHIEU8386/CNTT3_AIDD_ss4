# Tổng kết

Họ tên: Đỗ Chung Hiếu
Lớp: CNTT3

## 1. Số liệu

| Bước | Số lượt gửi cho agent | Số lần quay lui | Bộ kiểm tra lúc agent báo xong | Bộ kiểm tra sau xử lý | Tệp bị đổi ngoài `todo.js` |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 10/10 | 10/10 | Không |
| 2 | 1 | 0 | 14/14 | 14/14 | Không |
| 3 | 1 | 0 | 20/20 | 20/20 | Không |

## 2. Thử phá bản cuối

Ít nhất 2 tình huống ngoài bộ kiểm tra. Mỗi tình huống: lệnh, kết quả, và quyết định.

| Tình huống | Lệnh đã chạy | Kết quả | Quyết định (Giữ, Sửa, Loại bỏ) và vì sao |
|---|---|---|---|
| Tên việc rỗng khi chỉ truyền `--han <ngày>` | `node todo.js add --han 2026-12-20` | In `Tên việc không được rỗng.` và thoát mã 1, giữ nguyên `todos.json` | Giữ — xử lý đúng ràng buộc của hợp đồng cũ và mới |
| Ngày nhuận không có thật `2025-02-29` và năm nhuận `2024-02-29` | `node todo.js add "Nhuận" --han 2025-02-29` và `node todo.js add "Nhuận" --han 2024-02-29` | `2025-02-29` báo `Ngày không hợp lệ: "2025-02-29".` (mã 1); `2024-02-29` thêm thành công `#6: Nhuận (hạn 2024-02-29)` (mã 0) | Giữ — `isValidDate` kiểm tra chính xác năm nhuận trên lịch |

## 3. Dự đoán so với thực tế

Quay lại mục 4 của `THIET_KE.md`. Với mỗi rủi ro bạn đoán: nó có xảy ra không, bạn thấy bằng lệnh nào. Rồi nêu **một rủi ro thực tế xảy ra mà bạn không đoán**.

| Rủi ro đã đoán | Có xảy ra không | Bằng chứng |
|---|---|---|
| Chấp nhận ngày không có thật như `2026-02-30` | Không | `node todo.js add A --han 2026-02-30` thoát mã 1; `node kiem_tra.js 1` đạt 10/10 |
| `list` in `(hạn undefined)` hoặc làm đổi kết quả với dữ liệu cũ | Không | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` trống (mã 0) |
| `due` lấy nhầm việc đã xong hoặc đánh dấu nhầm `, quá hạn` cho việc đúng hạn hôm nay | Không | `node todo.js due 2026-12-20` và `node kiem_tra.js 3` đạt 20/20 |
| Sửa hoặc thêm tệp ngoài `todo.js` hoặc để sót `console.log` debug | Không | `git status --short` và `git diff --stat` ở cả 3 bước chỉ có `M todo.js` |

Rủi ro không đoán trước: Khi dùng PowerShell chuyển hướng `node todo.js list > ../ban_sau_b2.txt`, tệp xuất ra mặc định là UTF-16LE nên `git diff --no-index` báo khác mã hóa với `ban_luu_b2.txt` (UTF-8), dù nội dung giống nhau; phải xuất bằng `cmd /c` (UTF-8) để so sánh chính xác.

## 4. Một lần "đã xong" nhưng chưa đúng

Ở lần nộp trước, bài làm dừng ở `Yêu cầu bước 2` (chưa triển khai `list` có hạn và `due`), nên khi chạy `node kiem_tra.js` thực tế chỉ đạt 14/20 dù bước 1 đã chạy tốt; ngoài ra khi đẩy repo cha lên GitHub, thư mục `todo-btvn` chứa `.git` lồng nhau khiến GitHub không hiển thị mã nguồn bên trong. Nếu chỉ nhìn lướt mà không chạy `node kiem_tra.js` và kiểm tra cấu trúc repo sau khi đẩy thì sẽ không phát hiện ra.

## 5. Nếu làm lại

Viết 3 điều bạn sẽ đổi (ở khung, ở cách chia bước, hoặc ở cách kiểm), mỗi điều một câu và nêu lý do dựa trên điều bạn thấy khi làm.

1. Ngay từ đầu sẽ kiểm tra `git status` ở cả repo gốc lẫn thư mục con trước khi đẩy lên GitHub để tránh lỗi lồng `.git` làm mất file khi nộp.
2. Khi chạy lệnh lưu `ban_sau_b*.txt` trên Windows PowerShell sẽ luôn dùng `cmd /c` hoặc Node để xuất đúng UTF-8, tránh sai khác mã hóa khi chạy `git diff --no-index`.
3. Sẽ bổ sung luôn các ca biên như năm nhuận (`2024-02-29` / `2025-02-29`) và tên việc rỗng kèm `--han` vào bảng lệnh kiểm ở `THIET_KE.md` để kiểm tự động ngay sau mỗi bước.

## 6. Kết quả cuối

Dán vào đây: kết quả `git log --oneline` và dòng cuối của `node kiem_tra.js` (phải `20/20`).

```
1798c6c Bước 3: lệnh due
2119086 Yêu cầu bước 3
1873f79 Bước 2: list hiện hạn
d1566f6 Yêu cầu bước 2
eda1042 Bước 1: add có hạn
351271a Yêu cầu bước 1
976cc4c Thiết kế: hạn của việc
1066f03 Điểm xuất phát
(Commit thứ 9: Tổng kết)

20/20 tình huống đạt.
```
