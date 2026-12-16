# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → kết quả in ra đúng từng chữ → mã thoát.

1. Tháng có người chưa nộp đủ (2026-11: chỉ tính thành viên `active: true` theo thứ tự trong `data/members.json`; cộng dồn các khoản nộp dương cùng người qua `samePerson`; khoản chi âm không trừ vào phần đã nộp; bỏ qua An đã rời nhóm): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi người đang trong nhóm đã nộp đủ (2026-10): `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ quỹ (2026-12): `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Thiếu tham số tháng: `node src/app.js unpaid` → in lỗi ra stderr `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
5. Tháng gõ sai dạng (2026-13): `node src/app.js unpaid 2026-13` → in lỗi ra stderr `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
6. Phần cũ không đổi: `npm test` qua hết các bài kiểm thử hiện có → mã thoát 0; `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0.
7. Dữ liệu trong thư mục data/ không bị thay đổi sau khi chạy lệnh unpaid: `git status --short -- data/` → không in dòng nào → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc (chị Linh tự nhắn riêng cho từng người).
- Ghi hay sửa sổ quỹ trong `data/` (lệnh chỉ đọc dữ liệu).
- Chuyển tiền nộp dư của tháng trước sang tháng sau.
- Tính theo ngày vào nhóm hoặc ngày rời nhóm (chỉ xét trạng thái `active` lúc chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; agent không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
