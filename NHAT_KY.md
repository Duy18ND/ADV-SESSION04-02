# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Duy18ND
- Lớp: ADV-K24
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước từng lệnh terminal và từng thay đổi tệp)
- Ngày làm: 2026-12-10

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` (trước khi thêm lệnh `undone` là `5/8`) |
| Sau khi agent xong: bản sau | `node todo.js done 1` rồi `node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp`; `list` in lại đúng `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 16 ++++++++++++++--` (`1 file changed, 14 insertions(+), 2 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay sau khi agent sửa `todo.js` | Đạt 8/8 tình huống (lệnh cũ giữ nguyên, `undone` mở lại đúng việc, không đụng việc khác, đủ 4 trường hợp lỗi thoát mã 1 và giữ nguyên `todos.json`) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có duy nhất `M todo.js` (+14/-2 dòng); không thêm tệp lạ, không sửa `HOP_DONG.md` hay `kiem_tra.js`, không có dòng `console.log` debug thừa |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, và trường hợp lỗi `node todo.js undone 2` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`, `list` đổi `#1` về `[ ]`; `undone 2` (việc chưa xong) in 1 dòng lỗi `Việc #2 chưa được đánh dấu xong.` ra stderr với mã thoát 1 |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone(args)` và đăng ký lệnh `undone` trong `todo.js` | Giữ | Đạt 8/8 tình huống trong `node kiem_tra.js`, xử lý đủ 4 trường hợp lỗi (thiếu số, không phải số, không tồn tại, việc chưa xong) và giữ nguyên dữ liệu |
| Cập nhật dòng hướng dẫn cách dùng thêm `undone <số>` | Giữ | Đồng bộ với lệnh mới, không ảnh hưởng 3 lệnh cũ (`ban_luu.txt` và `ban_sau.txt` giống nhau hoàn toàn) |
| Không thấy chỗ hỏng, tệp thừa hay dòng in thừa | Giữ | `git status --short` chỉ có `M todo.js`, `git diff --no-index ../ban_luu.txt ../ban_sau.txt` rỗng (mã thoát 0) |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không

## 5. Lịch sử Git (git log --oneline)

```text
4a3adc2 Thêm lệnh undone
b76a87c Yêu cầu: lệnh undone
2a2bae0 Điểm xuất phát
```
