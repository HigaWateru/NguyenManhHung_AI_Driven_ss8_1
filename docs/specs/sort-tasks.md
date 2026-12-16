# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam (đã phản biện và sửa) · Trạng thái: chờ chị Linh duyệt các đề xuất biên
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự (hoặc mã lỗi).

1. Xếp theo hạn tăng dần (`due_date`, việc chưa đặt hạn `due_date: null` để cuối danh sách — đề xuất, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc `#1`, `#2`, `#5`, `#3`, `#6`, `#4`.
2. Xếp theo hạn giảm dần (`-due_date`, việc chưa đặt hạn `due_date: null` vẫn để cuối danh sách — đề xuất, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc `#6`, `#3`, `#5`, `#2`, `#1`, `#4`.
3. Xếp theo tên tiếng Việt từ A đến Z (`title`, dùng `localeCompare(..., 'vi')`, chữ `Đ` đứng sau `D` và trước `G`): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc `#2`, `#1`, `#4`, `#3`, `#5`, `#6`.
4. Xếp ngược theo tên tiếng Việt từ Z đến A (`-title`, dấu trừ là xếp ngược theo lời Hà — đề xuất bổ sung, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, việc `#6`, `#5`, `#3`, `#4`, `#1`, `#2`.
5. Kết hợp lọc `done=false` và xếp theo hạn (`due_date`, theo lời Hà app hay gọi kèm `done=false`): `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, việc `#2`, `#5`, `#3`, `#6`, `#4`.
6. Kết hợp lọc `done=true` và xếp theo tên (`title`): `node scripts/try-request.js GET "/tasks?done=true&sort=title"` → HTTP 200, việc `#1`.
7. Tham số `sort` sai giá trị (báo lỗi như `done=maybe` theo lời Hà): `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY`.
8. Tham số `sort` rỗng (`sort=`, đề xuất báo lỗi nhất quán với `done=`, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, mã lỗi `INVALID_QUERY`.
9. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, như hiện nay, việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6` theo số việc.
10. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết (mã thoát 0); `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận bốn giá trị: `due_date`, `-due_date`, `title`, `-title` (dấu trừ là xếp ngược, lời Hà; `-title` đề xuất bổ sung, chờ chị Linh duyệt).
- Việc chưa đặt hạn (`due_date: null`, ví dụ `#4`) luôn xếp cuối danh sách ở cả `due_date` và `-due_date` (đề xuất, chờ chị Linh duyệt).
- Khi hai việc cùng hạn (hoặc cùng `due_date: null`, hoặc trùng tên), giữ thứ tự theo `id` tăng dần (đề xuất, chờ chị Linh duyệt).
- So sánh tên theo bảng chữ cái tiếng Việt bằng `localeCompare(..., 'vi')`.
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh); gửi `sort` sai hoặc rỗng thì trả HTTP 400 `INVALID_QUERY` (lời Hà).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn (`INVALID_QUERY`); dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm; không tự commit.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
