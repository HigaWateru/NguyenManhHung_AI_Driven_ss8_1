# Plan tự viết: tìm kiếm và lọc danh sách việc (GET /tasks)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Chuẩn hóa từ khóa và kiểm tra tham số truy vấn trong `src/utils/task-query.js`

**Files:**
- Create: `src/utils/task-query.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`); `isValidDate` (`src/utils/date.js`).
- Produces: `normalizeSearchText(text) -> string`, `parseTaskQuery(query) -> { filters, error }`.

- [ ] **Step 1: Tạo `src/utils/task-query.js`**
Viết `normalizeSearchText(text)` bỏ dấu tiếng Việt (NFD, đổi `đ`/`Đ` thành `d`), hạ chữ thường, thu gọn khoảng trắng. Viết `parseTaskQuery(query)` kiểm tra danh sách tham số cho phép (`done`, `q`, `assignee_id`, `due_from`, `due_to`), kiểm tra kiểu từng tham số và kiểm tra `due_from <= due_to`; trả `{ error }` khi sai.
- [ ] **Step 2: Kiểm tra**

Run: `node -e "const { normalizeSearchText, parseTaskQuery } = require('./src/utils/task-query'); console.log(normalizeSearchText('  Đăng   Nhập  '), JSON.stringify(parseTaskQuery(new URLSearchParams('q=dang nhap&assignee_id=3'))))"`
Expected: in `dang nhap` và đối tượng không có `error`, `filters.q` là `"dang nhap"`, `filters.assigneeId` là `3`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 2: Áp dụng tìm kiếm và lọc trong `handleListTasks` (`src/routes/tasks.js`)

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText`, `parseTaskQuery` (Task 1); `readTasks` (`src/store.js`); `sendJson`, `sendError` (`src/utils/http.js`).
- Produces: `GET /tasks` hỗ trợ `q`, `done`, `assignee_id`, `due_from`, `due_to` và trả HTTP 400 `INVALID_QUERY` khi sai.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**
Gọi `parseTaskQuery(query)`; nếu có `error` trả `sendError(res, 400, 'INVALID_QUERY', error)`. Lọc tuần tự theo `done`, `q` (bỏ qua nếu rỗng), `assignee_id`, `due_from` và `due_to` (loại việc có `due_date === null`).
- [ ] **Step 2: Kiểm tra các trường hợp chính và lỗi**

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

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc `#2`, `#3`, `#5`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&assignee_id=3"`
Expected: HTTP 200, việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?status=open"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 3: Cập nhật `docs/api.md` và viết bộ test `test/task-search-filter.test.js`

**Files:**
- Modify: `docs/api.md`
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `GET /tasks` (Task 2); `startApp` (`test/test-helpers.js`).
- Produces: dòng `GET /tasks` cập nhật trong `docs/api.md` và tệp test mới `test/task-search-filter.test.js`.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong `docs/api.md` với các tham số mới**
- [ ] **Step 2: Viết `test/task-search-filter.test.js` phủ các trường hợp tìm kiếm, lọc kết hợp và lỗi 400**
- [ ] **Step 3: Kiểm tra**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"`
Expected: HTTP 200, việc `#3`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, toàn bộ test cũ và `test/task-search-filter.test.js` qua hết (`fail 0`).

- [ ] **Step 4: Dừng để đọc diff** (không commit)
