# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Nguyễn Mạnh Hùng
- Lớp: HN-K24-CNTT1
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đã đọc `AGENTS.md`, `docs/api.md`, `src/routes/tasks.js`, `data/tasks.json`. Hỏi: "Hà và chị Linh cần tìm kiếm và lọc danh sách việc để làm gì trên app?" | Câu mở | Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. | Lời Hà |
| 2 | Hỏi: "Ô tìm nên tìm theo trường nào và có hỗ trợ gõ không dấu, không phân biệt hoa thường, bỏ khoảng trắng thừa không? (A) Tìm một phần tên việc, không dấu, không phân biệt hoa thường, gọn khoảng trắng; (B) Khớp chính xác có dấu. Đề xuất A." | Lựa chọn | Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. | Lời Hà |
| 3 | Hỏi: "Các nút lọc cần lọc theo những tiêu chí nào, và việc chưa đặt hạn (`due_date: null`) có nằm trong kết quả lọc theo khoảng hạn không? Đề xuất loại việc `due_date: null` khi lọc theo hạn." | Lựa chọn | Hà: Nút lọc gồm theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (API đã có), và theo hạn "từ ngày ... đến ngày ...". Bật nhiều nút cùng lúc thì kết quả phải thỏa hết. Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. | Lời chị Linh |
| 4 | Hỏi: "Khi xóa hết ô tìm gửi giá trị rỗng, không có kết quả, hoặc gửi tham số lạ/sai giá trị thì API nên phản hồi thế nào? Đề xuất: `q=` trả đủ danh sách, không khớp trả `[]`, tham số lạ hoặc sai kiểu trả HTTP 400 `INVALID_QUERY`." | Lựa chọn | Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng, lúc đó hiện cả danh sách như chưa tìm. Không tìm thấy gì thì trả mảng rỗng. App rẽ nhánh theo mã lỗi như hiện nay (`done=maybe` trả 400 `INVALID_QUERY`); gửi tham số server không hiểu thì báo lỗi giúp mình. | Lời Hà |
| 5 | Nêu 2 cách làm: (1) Mở rộng `GET /tasks` với các tham số snake_case `q`, `assignee_id`, `due_from`, `due_to` cùng `done` có sẵn, giữ nguyên dạng mảng phản hồi; (2) Tạo route mới `GET /tasks/search`. Đề xuất Cách 1. Hỏi: "Bạn chọn cách nào?" | Cách làm | Chọn Cách 1: mở rộng `GET /tasks` với `q`, `assignee_id`, `due_from`, `due_to`, giữ đúng dạng mảng trả về và cập nhật `docs/api.md`. | Mình quyết (đúng yêu cầu mở rộng `GET /tasks` và giữ hợp đồng với app của Hà) |
| 6 | Trình bày lại thiết kế (User story, tham số và quy tắc chuẩn hóa `q`, lọc `assignee_id`, `due_from`, `due_to`, lỗi 400 `INVALID_QUERY`, ngoài phạm vi chưa sắp xếp hay chia trang). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Đúng rồi. Chị Linh: Lần này chưa cần sắp xếp hay chia trang, thứ tự cứ như danh sách hiện nay. Hà: Phản hồi giữ nguyên dạng mảng việc như `GET /tasks` hiện nay. | Lời chị Linh |
| 7 | Báo đã ghi spec vào `docs/specs/task-search-filter.md`, chưa sửa mã, chưa commit, dừng chờ duyệt. | Khác | Đã nhận tệp spec, dừng để tự kiểm và duyệt trước khi lập plan. | Đồng ý đề xuất |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Mở rộng trực tiếp `GET /tasks` bằng các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` viết `snake_case`, giữ nguyên dạng mảng trả về và thứ tự gốc (lời Hà, lời chị Linh, mình quyết).
- Tham số `q` chỉ tìm theo một phần `title`, không phân biệt hoa thường, bỏ dấu tiếng Việt (kể cả `đ`/`Đ` thành `d`), và thu gọn khoảng trắng thừa ở đầu, cuối, giữa hai chữ (lời Hà, lời chị Linh).
- `q=` (rỗng hoặc chỉ có khoảng trắng) được xem như không tìm, trả đầy đủ danh sách như chưa truyền `q` (lời Hà).
- Lọc `assignee_id` theo số nguyên dương ID thành viên; lọc `due_from` và `due_to` theo ngày `YYYY-MM-DD` bao gồm cả hai mốc; việc có `due_date: null` bị loại khi có `due_from` hoặc `due_to` (lời Hà, lời chị Linh).
- Kết hợp nhiều tham số lọc cùng lúc theo phép AND (phải thỏa đồng thời mọi bộ lọc đang bật) (lời Hà).
- Không có việc nào khớp thì trả HTTP 200 với mảng rỗng `[]` (lời Hà).
- Tham số không hợp lệ (`assignee_id` không phải số nguyên dương, ngày `due_from`/`due_to` sai định dạng hoặc không tồn tại, `due_from > due_to`, `done` sai) hoặc tham số lạ không hỗ trợ đều trả HTTP 400 với mã lỗi `INVALID_QUERY` (lời Hà, đề xuất của agent mình đồng ý).
- Ngoài phạm vi lần này: tìm theo tên người phụ trách, sắp xếp, chia trang, lọc việc chưa đặt hạn/chưa giao, và giao diện app di động (lời chị Linh, lời Hà).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 7/7 mục đạt.
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự đối chiếu tay toàn bộ 20 tiêu chí với `requester-notes.md` và đếm trên `data/tasks.json` (xác nhận `#4` bị loại khi lọc `due_from`/`due_to`, `q=dat` khớp `#4` và `#6`, `q=Nam` trả `[]`, đủ cả 7 loại trường hợp biên và lỗi 400 `INVALID_QUERY`), giữ nguyên bản đã kiểm đạt.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt.
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Plan chia 4 task nhỏ đúng thứ tự phụ thuộc (Task 1 tạo `src/utils/task-filter.js`, Task 2 nối `q`/`assignee_id`/`done` vào `src/routes/tasks.js`, Task 3 bổ sung `due_from`/`due_to` và kiểm tra lỗi ngày, Task 4 cập nhật `docs/api.md` và thêm `test/task-search-filter.test.js`); mọi task đều có lệnh `Run:` và `Expected:` cụ thể, phủ đủ tiêu chí spec và dừng để đọc diff theo `AGENTS.md`.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 7 | 0 | Không |
| Plan | 1 | 0 | Không |
