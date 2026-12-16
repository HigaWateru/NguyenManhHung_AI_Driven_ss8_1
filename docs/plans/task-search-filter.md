# Plan: tìm kiếm và lọc danh sách việc (GET /tasks)

**Spec:** `docs/specs/task-search-filter.md`

> Làm từng task theo thứ tự; xong mỗi task chạy lệnh kiểm và dừng để người giao việc đọc diff, không tự commit.

**Goal:** Mở rộng `GET /tasks` hỗ trợ tìm kiếm theo tên (`q`) và lọc theo `assignee_id`, `done`, `due_from`, `due_to`, đồng thời báo lỗi HTTP 400 `INVALID_QUERY` với tham số lạ hoặc sai giá trị.

**Architecture:** Tách phần chuẩn hóa chữ tiếng Việt, phân tích tham số truy vấn và hàm lọc thuần vào `src/utils/task-filter.js`. `handleListTasks` trong `src/routes/tasks.js` chỉ gọi các hàm này, trả JSON hoặc `sendError`. Cập nhật hợp đồng ở `docs/api.md` và thêm tệp test mới `test/task-search-filter.test.js`.

**Tech Stack:** Node 22, CommonJS, `node:http`, `node:test`, không cài gói npm.

## Global Constraints
- Tên tệp trong `src/` viết thường nối gạch ngang (`task-filter.js`); `src/routes/*.js` chỉ xuất hàm `handle...`.
- Trường và tham số dùng `snake_case`; lỗi trả bằng `sendError(res, 400, 'INVALID_QUERY', message)`.
- Tận dụng `parseId`, `parseFlag` (`src/utils/input.js`) và `isValidDate` (`src/utils/date.js`).
- Không sửa `data/`, test có sẵn, `scripts/`, `package.json`; không cài gói npm; không tự commit.

---

### Task 1: Tạo hàm chuẩn hóa chuỗi và lọc danh sách việc trong `src/utils/task-filter.js`

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`); `isValidDate` (`src/utils/date.js`).
- Produces: `normalizeText(text) -> string`, `parseTaskFilters(query) -> { filters, error }`, `filterTasks(tasks, filters) -> Task[]`.

- [ ] **Step 1: Viết `normalizeText(text)` trong `src/utils/task-filter.js`**
Chuyển chuỗi sang `NFD`, xóa dấu thanh/mũ, đổi `đ`/`Đ` thành `d`, hạ chữ thường, cắt khoảng trắng hai đầu và gom nhiều khoảng trắng liên tiếp thành một dấu cách.
- [ ] **Step 2: Viết `parseTaskFilters(query)` và `filterTasks(tasks, filters)`**
Danh sách tham số hợp lệ gồm `done`, `q`, `assignee_id`, `due_from`, `due_to`; bất kỳ khóa nào ngoài danh sách này trả `{ error }`.
Kiểm tra `done` bằng `parseFlag`, `assignee_id` bằng `parseId`, `q` chuẩn hóa bằng `normalizeText` (nếu rỗng thì không lọc). Hàm `filterTasks` lọc tuần tự theo phép AND trên bản sao mảng, giữ nguyên thứ tự gốc.
- [ ] **Step 3: Kiểm tra**

Run: `node -e "const { normalizeText, parseTaskFilters, filterTasks } = require('./src/utils/task-filter'); const tasks = require('./data/tasks.json'); const r = parseTaskFilters(new URLSearchParams('q=  Đăng   Nhập  &done=false&assignee_id=3')); console.log(normalizeText('Đặt'), r.error || filterTasks(tasks, r.filters).map(t => t.id).join(','))"`
Expected: in `dat 5`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)

---

### Task 2: Nối tìm kiếm `q`, lọc `assignee_id`, `done` và kiểm tra tham số lạ trong `src/routes/tasks.js`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseTaskFilters`, `filterTasks` (Task 1); `readTasks` (`src/store.js`); `sendJson`, `sendError` (`src/utils/http.js`).
- Produces: `handleListTasks` hỗ trợ `q`, `assignee_id`, `done` và trả HTTP 400 `INVALID_QUERY` khi sai kiểu hoặc tham số lạ.

- [ ] **Step 1: Sửa `handleListTasks` trong `src/routes/tasks.js`**
Gọi `parseTaskFilters(query)`. Nếu có `error`, trả `sendError(res, 400, 'INVALID_QUERY', error)`. Ngược lại lọc `readTasks()` bằng `filterTasks` và trả `sendJson(res, 200, result)`.
- [ ] **Step 2: Kiểm tra tìm kiếm, lọc người phụ trách, `done` và lỗi tham số**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, việc `#1`, `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=DEMO"`
Expected: HTTP 200, việc `#2`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, việc `#1`, `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=dat"`
Expected: HTTP 200, việc `#4`, `#6`.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`
Expected: HTTP 200, việc `#1`, `#5`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.

Run: `node scripts/try-request.js GET "/tasks?q=Nam"`
Expected: HTTP 200, mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, việc `#2`, `#3`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=99"`
Expected: HTTP 200, mảng rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"`
Expected: HTTP 200, việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?status=open"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?done=true"`
Expected: HTTP 200, việc `#1`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 3: Hỗ trợ lọc khoảng hạn `due_from`, `due_to` và kiểm tra lỗi ngày trong `src/utils/task-filter.js`

**Files:**
- Modify: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseTaskFilters`, `filterTasks` (Task 1); `handleListTasks` (Task 2); `isValidDate` (`src/utils/date.js`).
- Produces: lọc theo `due_from`, `due_to` (bao gồm cả hai mốc, loại việc có `due_date === null`) và báo lỗi HTTP 400 `INVALID_QUERY` khi ngày sai hoặc `due_from > due_to`.

- [ ] **Step 1: Hoàn chỉnh kiểm tra ngày và lọc hạn trong `src/utils/task-filter.js`**
Trong `parseTaskFilters`: kiểm tra `due_from` và `due_to` bằng `isValidDate`; nếu cả hai đều có và `due_from > due_to` thì trả `{ error }`.
Trong `filterTasks`: nếu có `dueFrom` hoặc `dueTo` thì loại mọi việc có `due_date === null`; giữ các việc thỏa `due_date >= dueFrom` (khi có `dueFrom`) và `due_date <= dueTo` (khi có `dueTo`).
- [ ] **Step 2: Kiểm tra lọc khoảng hạn và lỗi ngày**

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc `#2`, `#3`, `#5` (không có `#4`).

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, việc `#3`, `#6`.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, việc `#1`, `#2`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"`
Expected: HTTP 200, việc `#3`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 4: Cập nhật `docs/api.md` và viết bộ test tự động `test/task-search-filter.test.js`

**Files:**
- Modify: `docs/api.md`
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `GET /tasks` đã cập nhật (Task 2, Task 3); `startApp` (`test/test-helpers.js`).
- Produces: hợp đồng `GET /tasks` đầy đủ trong `docs/api.md` và bộ kiểm thử tự động `test/task-search-filter.test.js`.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong `docs/api.md`**
Bổ sung mô tả các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và quy tắc lỗi `400 INVALID_QUERY` cho tham số sai hoặc không hỗ trợ.
- [ ] **Step 2: Viết `test/task-search-filter.test.js`**
Dùng `node:test`, `node:assert` và `startApp` kiểm tra tự động: tìm kiếm có dấu/không dấu/`đ`/hoa thường/khoảng trắng thừa/`q=` rỗng/không khớp; lọc `assignee_id`, `due_from`, `due_to` (bỏ `due_date: null`), kết hợp nhiều bộ lọc; lỗi `400 INVALID_QUERY` cho đầu vào sai và tham số lạ.
- [ ] **Step 3: Kiểm tra hồi quy và dữ liệu**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, mọi bài test trong `test/tasks.test.js`, `test/reports.test.js` và `test/task-search-filter.test.js` qua hết (`fail 0`).

Run: `git status --short data/`
Expected: không in gì (dữ liệu trong `data/` không bị thay đổi).

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)
