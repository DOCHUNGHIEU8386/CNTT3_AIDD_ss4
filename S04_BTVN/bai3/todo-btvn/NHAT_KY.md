# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Đỗ Chung Hiếu
- Lớp: CNTT3
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Xin duyệt từng lệnh terminal và thay đổi tệp (không để Auto/Turbo)
- Ngày làm: 2026-12-10

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list` > `../ban_luu.txt` | Lưu 2 dòng: `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js list` > `../ban_sau.txt` | Lưu 2 dòng sau khi chạy lại `node todo.js done 1` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js | 16 ++++++++++++++--` (1 file changed, 14 insertions(+), 2 deletions(-)) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay khi agent xong | `8/8 tình huống đạt.` (tăng từ 5/8 ở điểm xuất phát lên 8/8) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có 1 tệp bị sửa là ` M todo.js` (+14/-2 dòng). Không có tệp mới hay dòng debug thừa |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, và `node todo.js undone 1` (trường hợp lỗi) | Lần 1 in `Đã mở lại #1: Đặt phòng họp`; `list` in `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`; lần lỗi in `Việc #1 chưa xong.` (mã thoát 1) |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ sửa duy nhất `todo.js`, thêm hàm `undone` theo mẫu `done` và đăng ký vào `commands` | Giữ | Đúng phạm vi khung yêu cầu, không thêm tệp lạ hay in dòng debug |
| Lệnh cũ `add`, `list`, `done` và bản lưu trước/sau giống hệt nhau (`git diff --no-index` trống) | Giữ | Không làm đổi hành vi các lệnh cũ và giữ nguyên định dạng `todos.json` |
| Không thấy chỗ hỏng qua cả 3 nguồn kiểm chứng và 8/8 tình huống | Giữ | Mọi tiêu chí trong `YEU_CAU.md` đều đạt (đã kiểm đủ cả thành công và 4 trường hợp lỗi) |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không

## 5. Lịch sử Git (`git log --oneline`)

```
97aefc4 Thêm lệnh undone
0f0dd65 Yêu cầu: lệnh undone
ab9bdd2 Điểm xuất phát
```
