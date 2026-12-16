# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động và trưởng nhóm, mình muốn tìm kiếm việc theo tên và lọc danh sách việc theo người phụ trách, trạng thái xong và khoảng hạn trên `GET /tasks`, để tìm nhanh việc cần xem và theo dõi việc trong tuần khi họp nhóm.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).

1. Tìm theo một phần tên có dấu: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, trả về `#1`, `#5`.
2. Tìm không phân biệt chữ hoa, chữ thường (Caps Lock): `node scripts/try-request.js GET "/tasks?q=DEMO"` → HTTP 200, trả về `#2`.
3. Tìm gõ không dấu tiếng Việt: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, trả về `#1`, `#5`.
4. Tìm gõ không dấu chữ `đ`: `node scripts/try-request.js GET "/tasks?q=dat"` → HTTP 200, trả về `#4`, `#6`.
5. Tìm có khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "` → HTTP 200, trả về `#1`, `#5`.
6. Tham số tìm rỗng (xóa hết chữ trong ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trả về đủ 6 việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.
7. Tìm không khớp việc nào (không tìm theo tên người phụ trách): `node scripts/try-request.js GET "/tasks?q=Nam"` → HTTP 200, mảng rỗng `[]`.
8. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, trả về `#2`, `#3`.
9. Lọc theo người phụ trách không có việc nào: `node scripts/try-request.js GET "/tasks?assignee_id=99"` → HTTP 200, mảng rỗng `[]`.
10. Lọc theo khoảng hạn `due_from` và `due_to` (bỏ qua việc chưa đặt hạn `#4`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, trả về `#2`, `#3`, `#5`.
11. Lọc chỉ theo mốc bắt đầu `due_from` (bỏ qua `#4`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, trả về `#3`, `#6`.
12. Lọc chỉ theo mốc kết thúc `due_to` (bỏ qua `#4`): `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, trả về `#1`, `#2`.
13. Kết hợp tìm không dấu, trạng thái `done` và người phụ trách: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"` → HTTP 200, trả về `#5`.
14. Kết hợp người phụ trách và khoảng hạn (họp đầu tuần): `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, trả về `#3`.
15. Đầu vào sai — `assignee_id` không phải số nguyên dương: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
16. Đầu vào sai — ngày `due_from` không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY`.
17. Đầu vào sai — khoảng hạn ngược (`due_from` lớn hơn `due_to`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY`.
18. Tham số lạ (không hỗ trợ, ví dụ gõ nhầm tên tham số): `node scripts/try-request.js GET "/tasks?status=open"` → HTTP 400, mã lỗi `INVALID_QUERY`.
19. Giữ nguyên lọc `done` hiện có: `node scripts/try-request.js GET "/tasks?done=true"` → HTTP 200, trả về `#1`.
20. Giữ phần cũ chạy đúng: `npm run check` → `Kiểm tên: 0 lỗi.`, toàn bộ bài kiểm thử hiện có qua hết (mã thoát 0).

## Ngoài phạm vi
- Tìm kiếm theo tên người phụ trách (chị Linh chốt để lần sau).
- Sắp xếp danh sách việc (chị Linh chốt giữ nguyên thứ tự hiện nay).
- Chia trang (pagination) danh sách việc.
- Lọc riêng việc chưa đặt hạn (`due_date: null`) hoặc chưa giao ai.
- Giao diện ô tìm kiếm và nút lọc trên app di động (việc của Hà).

## Quy ước và ràng buộc (từ AGENTS.md)
- Tên tham số query và trường JSON dùng `snake_case` (`q`, `done`, `assignee_id`, `due_from`, `due_to`); giữ nguyên dạng mảng phản hồi của `GET /tasks`.
- Dùng lại `parseId`, `parseFlag` trong `src/utils/input.js`, `isValidDate` trong `src/utils/date.js`, và `sendError` với mã lỗi `INVALID_QUERY` đã có trong `docs/api.md`.
- Cập nhật dòng `GET /tasks` trong `docs/api.md` khi triển khai; không sửa `data/`, test có sẵn; không cài gói npm; không tự commit.
