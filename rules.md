Giải thích code bằng Tiếng Việt
Ghi code đơn giản, dễ đọc và không lỗi

Giao diện và hành vi:

- Phần trên: hiển thị bảng chứa dữ liệu (ID, Tiêu đề, Nội dung, số bình luận, trạng thái). Phần này **không thực hiện CRUD** (chỉ để xem và chọn bài).
- Phần dưới: bảng **Comments** cho bài được chọn — tại đây có thể **tạo / sửa / xoá mềm** bình luận.

Quy tắc dữ liệu:

- Comments: khi xoá, đặt `isDeleted: true` cho đối tượng comment (xoá mềm). Comment bị xoá mềm **không hiển thị** ở Bảng 2.
- Posts: khi có comment bị xoá mềm (hoặc khi xoá một comment), **đặt `post.isDeleted = true`** để Bảng 1 hiển thị post đó ở trạng thái xoá mềm (gạch ngang). Post vẫn tồn tại trong DB nhưng được hiển thị khác để biểu thị trạng thái.
- ID: khi tạo mới, ID tự tăng bằng `maxId + 1` và lưu dưới dạng chuỗi.
- Thực hiện toàn bộ thao tác CRUD với comments (tạo/sửa/xoá mềm).
