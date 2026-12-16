# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) để app xếp danh sách việc theo hạn hoặc theo tên, hỗ trợ kết hợp với `done`, và báo lỗi HTTP 400 `INVALID_QUERY` khi giá trị không hợp lệ.

**Architecture:** Tạo `src/utils/sort.js` chứa các hàm so sánh theo hạn (đặt `due_date: null` xuống cuối), theo tên tiếng Việt (`localeCompare('vi')`), và hàm `sortTasks` không làm đột biến mảng gốc. `handleListTasks` trong `src/routes/tasks.js` kiểm tra giá trị `sort`, lọc `done` trước rồi xếp kết quả. Cập nhật `docs/api.md` và viết bộ test riêng `test/sort-tasks.test.js`.

**Tech Stack:** Node 22, CommonJS, `node:http`, `node:test`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`).
- Tệp mới trong `src/` viết thường nối gạch ngang (`sort.js`); `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Viết hàm so sánh theo hạn và theo tên trong `src/utils/sort.js`

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `VALID_SORTS`, `compareByDue(a, b, desc) -> number`, `compareByTitle(a, b, desc) -> number`, `sortTasks(tasks, sortKey) -> Task[]`.

- [ ] **Step 1: Viết `src/utils/sort.js`**
- `compareByDue(a, b, desc = false)`: nếu cả hai đều `due_date === null` thì trả `a.id - b.id`; nếu chỉ `a.due_date === null` thì trả `1` (để cuối); nếu chỉ `b.due_date === null` thì trả `-1`; nếu cả hai có hạn thì so `a.due_date.localeCompare(b.due_date)` (đảo dấu khi `desc === true`), bằng nhau thì `a.id - b.id`.
- `compareByTitle(a, b, desc = false)`: so `a.title.localeCompare(b.title, 'vi')` (đảo dấu khi `desc === true`), bằng nhau thì `a.id - b.id`.
- `sortTasks(tasks, sortKey)`: sao chép mảng `[...tasks]` rồi xếp theo `due_date`, `-due_date`, `title`, hoặc `-title`.

- [ ] **Step 2: Kiểm bằng lệnh trên đủ 6 việc (kể cả `#4` có `due_date: null` và chữ `Đ`)**

Run: `node -e "const { sortTasks } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log('due:', sortTasks(t, 'due_date').map(x => x.id).join(','), '| -due:', sortTasks(t, '-due_date').map(x => x.id).join(','), '| title:', sortTasks(t, 'title').map(x => x.id).join(','), '| -title:', sortTasks(t, '-title').map(x => x.id).join(','))"`
Expected: `due: 1,2,5,3,6,4 | -due: 6,3,5,2,1,4 | title: 2,1,4,3,5,6 | -title: 6,5,3,4,1,2`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 2: Nối tham số `sort` và kiểm tra giá trị hợp lệ trong `src/routes/tasks.js`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `VALID_SORTS`, `sortTasks` (Task 1); `sendError`, `sendJson` (`src/utils/http.js`).
- Produces: `handleListTasks` hỗ trợ `sort` (`due_date`, `-due_date`, `title`, `-title`) và trả HTTP 400 `INVALID_QUERY` khi `sort` rỗng hoặc sai giá trị.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**
Giữ nguyên phần lọc `done`. Nếu `query.has('sort')`, lấy `sortKey = query.get('sort')`; nếu không nằm trong `VALID_SORTS` (bao gồm chuỗi rỗng `""`) thì trả `sendError(res, 400, 'INVALID_QUERY', 'Tham số sort chỉ nhận due_date, -due_date, title hoặc -title.')`. Ngược lại gọi `tasks = sortTasks(tasks, sortKey)`.

- [ ] **Step 2: Kiểm tra từng kiểu xếp và trường hợp lỗi**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, việc `#1`, `#2`, `#5`, `#3`, `#6`, `#4`.

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, việc `#6`, `#3`, `#5`, `#2`, `#1`, `#4`.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, việc `#2`, `#1`, `#4`, `#3`, `#5`, `#6`.

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, việc `#6`, `#5`, `#3`, `#4`, `#1`, `#2`.

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 3: Kiểm tra kết hợp `done` với `sort` và cập nhật `docs/api.md`

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` (Task 2).
- Produces: dòng `GET /tasks` trong `docs/api.md` mô tả đầy đủ tham số `sort` và mã lỗi `400 INVALID_QUERY`.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong `docs/api.md`**
Bổ sung tham số `sort` (`due_date`, `-due_date`, `title`, `-title`), ghi chú việc chưa có hạn đứng cuối danh sách và kết hợp được với `done`.

- [ ] **Step 2: Kiểm tra kết hợp `done` với `sort` và gọi không có `sort`**

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, việc `#2`, `#5`, `#3`, `#6`, `#4`.

Run: `node scripts/try-request.js GET "/tasks?done=true&sort=title"`
Expected: HTTP 200, việc `#1`.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 4: Viết bộ test tự động `test/sort-tasks.test.js` và kiểm tra hồi quy

**Files:**
- Create: `test/sort-tasks.test.js`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` (Task 2); `startApp` (`test/test-helpers.js`).
- Produces: bộ kiểm thử tự động kiểm tra các kiểu xếp, `due_date: null`, tiếng Việt `Đ`, kết hợp `done`, và lỗi `400 INVALID_QUERY`.

- [ ] **Step 1: Viết `test/sort-tasks.test.js`**
Tạo tệp test mới (không sửa `test/tasks.test.js` và `test/reports.test.js`) dùng `node:test`, `node:assert`, `startApp` để kiểm tự động cả 10 tiêu chí của spec.

- [ ] **Step 2: Chạy kiểm tra tên, bộ test và trạng thái dữ liệu**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, các bài test trong `test/tasks.test.js`, `test/reports.test.js` và `test/sort-tasks.test.js` qua hết (`fail 0`).

Run: `git status --short data/`
Expected: không in gì (dữ liệu trong `data/` không bị thay đổi).

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)
