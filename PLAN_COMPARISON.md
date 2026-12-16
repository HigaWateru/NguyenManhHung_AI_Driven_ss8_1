# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 17/19 | 19/19 |
| Số dòng của plan | 103 | 167 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Độ chi tiết chia nhỏ phạm vi (Số task: 3 vs 4) | Task 2 (tự viết) vs Task 2 và Task 3 (agent) | Plan tự viết gộp cả tìm kiếm `q`, lọc `assignee_id`, `done` và lọc khoảng hạn `due_from`/`due_to` vào một Task 2 lớn; plan của agent tách riêng lọc khoảng hạn và kiểm tra lỗi ngày sang Task 3 giúp diff nhỏ và dễ soát hơn. |
| Độ phủ tiêu chí của spec (17/19 vs 19/19) | Task 2, Task 3 (tự viết) vs Task 2, Task 3 (agent) | Plan tự viết bỏ sót lệnh kiểm riêng cho `due_from` đơn lẻ, `due_to` đơn lẻ, `assignee_id=99` và `done=true`; plan của agent kiểm đủ từng tiêu chí có truy vấn của spec. |
| Độ gọn và khả năng đọc nhanh (Số dòng: 103 vs 167) | Task 1 và Task 3 (tự viết) vs Task 1 và Task 4 (agent) | Plan tự viết ngắn gọn hơn (103 dòng), giúp xem nhanh cấu trúc tổng thể, nhưng thiếu mục `Global Constraints` nhắc lại ràng buộc từ `AGENTS.md` như ở đầu plan của agent. |

## 3. Kết luận

Từ 3 đến 5 câu, mỗi câu một gạch đầu dòng và dẫn ít nhất một con số trong bảng mục 1. Có một câu nói lần sau mình tự viết plan sẽ làm khác điều gì.

- Cả hai plan đều đạt 0 task kiểm mơ hồ và 0 lỗi thứ tự phụ thuộc trên tổng số 3 task (tự viết) và 4 task (agent).
- Plan của agent đạt độ phủ tiêu chí cao hơn (19/19 so với 17/19) nhờ tách riêng phần lọc hạn sang Task 3 và liệt kê đầy đủ lệnh kiểm cho từng trường hợp biên.
- Plan tự viết gọn hơn (103 dòng so với 167 dòng) nhưng gộp nhiều đầu việc vào Task 2 khiến mỗi lần kiểm diff nặng hơn.
- Lần sau khi tự viết plan, mình sẽ tách riêng từng nhóm bộ lọc thành task độc lập (nâng từ 3 lên 4 task) và đối chiếu lại từng tiêu chí trong spec để đạt độ phủ 19/19 thay vì 17/19.
