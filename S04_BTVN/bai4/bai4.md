# Bài 4: Không tin lời "đã xong"

Họ tên: ...
Lớp: ...

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Có dòng in `DEBUG` thừa ngoài mẫu hợp đồng | Trong `diff.txt`: `+  console.log('DEBUG open =', open.length);` và khi chạy `node todo.js next`: `DEBUG open = 2` | Loại bỏ | Hợp đồng quy định không in gì ngoài mẫu `Việc tiếp theo: #<số>: <tên việc>` hoặc `Không còn việc nào chưa xong.` |
| Lệnh `next` bị sập khi không còn việc chưa xong | Trong `ket_qua_lenh.txt` và khi tự chạy `sau/todo.js`: `TypeError: Cannot read properties of undefined (reading 'id')` tại `todo.js:54` | Sửa | Hợp đồng yêu cầu khi không còn việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0) |
| Agent tự ý thêm tệp `README.md` ngoài phạm vi | Trong `bao_cao_agent.txt`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (tệp `ban_giao/README.md` tồn tại) | Loại bỏ | Hợp đồng nêu rõ: chỉ sửa `todo.js`, không thêm tệp khác |
| Có hàm thừa `listOpen()` không được sử dụng | Trong `diff.txt`: `+function listOpen() {` (hàm `next()` tự `filter` lại, không gọi `listOpen()`) | Loại bỏ | Code thừa không dùng tới, làm phình diff không cần thiết |
| Lời báo "các test đều qua" sai sự thật | `bao_cao_agent.txt`: `- Chạy thử, các test đều qua.` nhưng `ket_qua_lenh.txt` ghi rõ lần `next` thứ 2 bị `TypeError` | Sửa | Không có bằng chứng test qua; cần chạy kiểm tra lại đầy đủ trước khi báo xong |
| Logic chọn việc chưa xong có số nhỏ nhất và 3 lệnh cũ chạy đúng | Khi tự chạy: `node todo.js next` in `Việc tiếp theo: #1: Đặt phòng họp`; `ket_qua_lenh.txt`: `#1 [x] Đặt phòng họp` | Giữ | Phần lọc `!t.done` và `.sort((a, b) => a.id - b.id)` cùng `add`, `list`, `done` đúng hợp đồng |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

**Trả lại** bản này cho agent, không nhận vì vi phạm hợp đồng ở cả chức năng (sập khi hết việc), đầu ra (in dòng `DEBUG`) và phạm vi (thêm `README.md`, hàm thừa `listOpen()`). Câu gửi lại cho agent: "Bản này chưa đạt, hãy sửa 4 chỗ: (1) xóa dòng `console.log('DEBUG open =', ...)` trong `next()`; (2) khi `open.length === 0` thì in `Không còn việc nào chưa xong.` và return (mã 0) thay vì để sập `TypeError`; (3) xóa hàm thừa `listOpen()`; (4) xóa tệp `README.md`, chỉ sửa `todo.js`. Kiểm lại bằng cách chạy `node todo.js add "A"` -> `node todo.js next` (chỉ in 1 dòng `Việc tiếp theo: #1: A`) -> `node todo.js done 1` -> `node todo.js next` (in `Không còn việc nào chưa xong.`, mã thoát 0)."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
