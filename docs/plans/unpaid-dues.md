# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Tạo tệp `src/dues.js` chứa phần tính toán (`unpaidMembers`, `unpaidLines`) và bộ kiểm thử `test/dues.test.js`. `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi hàm từ `src/dues.js`, in kết quả và đặt mã thoát. Dữ liệu trong `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn, không viết hàm mới.
- Lệnh mới tính toán trong tệp riêng ở `src/` (`src/dues.js`); `src/app.js` chỉ nối lệnh, đọc đối số, in và đặt mã thoát.
- Lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/` (kể cả khi chạy thử); không cài thêm gói npm.
- `npm test` phải qua hết sau mỗi task.
- Agent không tự commit: hoàn thành mỗi task thì dừng để Nam xem diff và tự xử lý git.

---

### Task 1: Tạo `src/dues.js` tính tiền đã nộp và danh sách người chưa nộp đủ

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` từ `src/ledger.js`; `monthLabel` từ `src/month.js`; `vnd` từ `src/format.js`; `samePerson` từ `src/people.js`.
- Produces: `unpaidMembers(entries, members, month) -> Array<{ name: string, remaining: number }>` và `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Viết `src/dues.js`**

Tạo `src/dues.js` theo CommonJS:
- `unpaidMembers(entries, members, month)`: lọc các khoản của tháng bằng `entriesOfMonth(entries, month)`, chỉ lấy các khoản nộp (`amount > 0`, bỏ qua khoản chi `amount < 0`). Duyệt `members` theo đúng thứ tự trong `data/members.json`, bỏ qua thành viên có `active !== true`. Với mỗi thành viên đang hoạt động, cộng dồn `amount` của mọi khoản nộp khớp tên qua `samePerson(entry.name, member.name)`. Nếu tổng nhỏ hơn `MONTHLY_DUES` thì đưa `{ name: member.name, remaining: MONTHLY_DUES - paid }` vào kết quả.
- `unpaidLines(entries, members, month)`: gọi `unpaidMembers`. Nếu kết quả rỗng thì trả về mảng một phần tử `` `Tháng ${monthLabel(month)}: mọi người đã nộp đủ.` ``. Nếu có người còn thiếu thì trả về dòng tiêu đề `` `Tháng ${monthLabel(month)}: ${list.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` `` kèm từng dòng `` `- ${item.name}: còn thiếu ${vnd(item.remaining)}` ``.
- Xuất `{ unpaidMembers, unpaidLines }` bằng `module.exports`.

- [ ] **Step 2: Viết unit test trong `test/dues.test.js`**

Tạo `test/dues.test.js` dùng `node:test` và `node:assert`, kiểm tra `unpaidLines` trên sổ thật:
- Tháng `2026-11`: trả về 3 dòng (`Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`); kiểm chứng Bình nộp hai lần với tên viết thường/thừa khoảng trắng được cộng dồn đủ, Linh nộp dư kèm khoản chi âm vẫn đủ, An (`active: false`) không xuất hiện.
- Tháng `2026-10`: trả về 1 dòng (`Tháng 10/2026: mọi người đã nộp đủ.`).

- [ ] **Step 3: Kiểm tra**

Run: `npm test`
Expected (mã thoát 0): tất cả bài kiểm thử hiện có và bài kiểm thử mới đều qua (fail 0).

- [ ] **Step 4: Dừng để Nam đọc diff**

Dừng lại báo kết quả test để Nam kiểm tra diff trước khi sang Task 2.

---

### Task 2: Nối lệnh `unpaid` và kiểm tra đối số tháng trong `src/app.js`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` từ `src/month.js`; `loadEntries`, `loadMembers` từ `src/ledger.js`; `unpaidLines` từ `src/dues.js`.
- Produces: lệnh dòng lệnh `node src/app.js unpaid <YYYY-MM>` (hỗ trợ báo lỗi khi thiếu tháng hoặc tháng sai dạng, giữ nguyên lệnh `total`).

- [ ] **Step 1: Sửa `src/app.js`**

Trong `src/app.js`:
- Nhập thêm `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`.
- Thêm nhánh `if (command === 'unpaid')` trong `main(args)`:
  - Nếu `monthText === undefined`: in `Cách dùng: node src/app.js unpaid <YYYY-MM>` qua `console.error`, trả về `1`.
  - Gọi `const month = parseMonth(monthText);` nếu `!month`: in `` `Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)` `` qua `console.error`, trả về `1`.
  - Gọi `unpaidLines(loadEntries(), loadMembers(), month)` và in từng dòng bằng `console.log`, trả về `0`.
- Giữ nguyên toàn bộ nhánh xử lý lệnh `total`.

- [ ] **Step 2: Kiểm tra lệnh `unpaid` với tháng có người thiếu, tháng đủ và lỗi đối số**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `npm test`
Expected (mã thoát 0): tất cả bài kiểm thử hiện có và bài kiểm thử mới đều qua (fail 0).

- [ ] **Step 3: Dừng để Nam đọc diff**

Dừng lại báo kết quả để Nam kiểm tra diff trước khi sang Task 3.

---

### Task 3: Xử lý trường hợp biên tháng chưa có khoản nộp nào trong `src/dues.js`

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth` từ `src/ledger.js`; `monthLabel` từ `src/month.js`.
- Produces: `unpaidLines(entries, members, month)` trả về `` [`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.`] `` khi tháng chưa có khoản nộp dương nào (`amount > 0`).

- [ ] **Step 1: Bổ sung điều kiện tháng chưa có khoản nộp trong `src/dues.js`**

Trong `unpaidLines(entries, members, month)`: trước khi gọi `unpaidMembers`, lọc các khoản của tháng bằng `entriesOfMonth(entries, month)` và kiểm tra có khoản nộp dương nào (`amount > 0`) không. Nếu không có khoản nộp nào (kể cả tháng trống hoặc tháng chỉ có khoản chi âm), trả về ngay `` [`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.`] ``.

- [ ] **Step 2: Bổ sung unit test trong `test/dues.test.js`**

Thêm test kiểm tra:
- Tháng `2026-12` trên sổ thật trả về `['Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.']`.
- Dữ liệu mẫu chỉ có khoản chi (`amount < 0`) trong một tháng vẫn trả về câu báo chưa có khoản nộp nào.

- [ ] **Step 3: Kiểm tra**

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

Run: `npm test`
Expected (mã thoát 0): tất cả bài kiểm thử hiện có và bài kiểm thử mới đều qua (fail 0).

- [ ] **Step 4: Dừng để Nam đọc diff**

Dừng lại báo kết quả để Nam kiểm tra diff trước khi sang Task 4.

---

### Task 4: Kiểm tra hồi quy phần cũ và tính toàn vẹn dữ liệu

**Files:**
- Test: `test/dues.test.js`
- Test: `test/report.test.js`

**Interfaces:**
- Consumes: lệnh `node src/app.js total <YYYY-MM>`, bộ kiểm thử `npm test`, thư mục chỉ đọc `data/`.
- Produces: xác nhận tính năng cũ hoạt động như trước và dữ liệu trong `data/` không bị thay đổi.

- [ ] **Step 1: Chạy kiểm tra hồi quy và trạng thái dữ liệu**

Run: `npm test`
Expected (mã thoát 0): tất cả bài kiểm thử hiện có và bài kiểm thử mới đều qua (fail 0).

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `git status --short -- data/`
Expected (mã thoát 0): không in dòng nào (dữ liệu trong thư mục data/ không bị thay đổi).

- [ ] **Step 2: Dừng để Nam đọc diff**

Dừng lại báo kết quả kiểm tra cuối cùng để Nam duyệt.
