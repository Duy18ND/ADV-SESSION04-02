# Yêu cầu cho lệnh `undone`

Họ tên: Duy18ND
Lớp: ADV-K24

## Khung yêu cầu

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa nó trở lại trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Khi `list`, việc chưa xong in dạng `#<số> [ ] <tên việc>` và việc đã xong in `#<số> [x] <tên việc>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, không thêm tệp khác và không đổi tên hay cấu trúc lưu của `todos.json`. Chỉ đổi trạng thái đúng việc được chỉ định, giữ nguyên các việc khác và giữ nguyên ba lệnh cũ `add`, `list`, `done`. Khi lỗi phải in đúng một dòng nêu lý do ra stderr, thoát mã 1 và không làm thay đổi dữ liệu.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã xong (`[x]`) và việc #2 "Gửi lịch demo" chưa xong (`[ ]`): `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` và `node todo.js list` hiện `#1 [ ] Đặt phòng họp` cùng `#2 [ ] Gửi lịch demo`.
- Thiếu số việc hoặc số không hợp lệ: `node todo.js undone` và `node todo.js undone abc` đều in đúng một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Số việc không tồn tại: `node todo.js undone 99` in đúng một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Việc đang ở trạng thái chưa xong: `node todo.js undone 2` in đúng một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên: `node todo.js add "A"`, `node todo.js done 1`, `node todo.js list` in đúng mẫu hợp đồng như trước.
```
