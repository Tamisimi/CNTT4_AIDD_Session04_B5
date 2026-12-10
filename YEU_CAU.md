# Yêu cầu cho lệnh `rename`

Họ tên: Tamisimi
Lớp: CNTT4

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo dòng lệnh để đổi tên một việc đã có.
Bối cảnh: Tệp chính `todo.js` (Node 22, không dùng gói ngoài) hiện có các lệnh `add`, `list`, `done` theo `HOP_DONG.md`; dữ liệu lưu tại `todos.json` cùng thư mục.
Ràng buộc: Chỉ sửa `todo.js`, không thêm tệp mới, không cài gói npm, giữ nguyên cấu trúc `todos.json`, giữ nguyên số việc và trạng thái xong/chưa xong, không làm hỏng `add`/`list`/`done`.
Tiêu chí hoàn thành:
- `node todo.js rename 1 Đặt phòng họp lớn` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn` và `node todo.js list` hiện `#1 [ ] Đặt phòng họp lớn` (hỗ trợ tên mới nhiều từ không cần dấu nháy).
- `node todo.js rename 1 A mới` trên việc đã `done` giữ nguyên `[x]` khi chạy `node todo.js list`.
- `node todo.js rename 99 X` in 1 dòng lỗi ra stderr, thoát mã 1, giữ nguyên `todos.json`.
- `node todo.js rename abc X` in 1 dòng lỗi ra stderr, thoát mã 1, giữ nguyên `todos.json`.
- `node todo.js rename 1` hoặc `node todo.js rename 1 "   "` in 1 dòng lỗi ra stderr, thoát mã 1, giữ nguyên `todos.json`.
- `node todo.js add`, `node todo.js list`, `node todo.js done` vẫn chạy đúng và `node kiem_tra.js` đạt 9/9.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
