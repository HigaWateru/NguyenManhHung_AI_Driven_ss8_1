# AIDD Session 08 — Bài nộp

- **Họ tên:** Nguyễn Mạnh Hùng
- **Lớp:** HN-K24-CNTT1

Do Session 08 gồm 3 repo Git độc lập có mã commit gốc cố định (`setup-repo.js`), mỗi repo được đẩy lên một nhánh riêng để giữ nguyên vẹn lịch sử commit và tránh lồng `.git`:

| Phần bài tập | Nhánh GitHub | Nội dung | Kết quả tự kiểm |
|---|---|---|---|
| **In-Class** (`group-fund`) | [`in-class-group-fund`](https://github.com/HigaWateru/NguyenManhHung_AI_Driven_ss8_1/tree/in-class-group-fund) | Duyệt spec và plan cho lệnh `unpaid` | `check.py`: **24/24 đạt** |
| **Lab — Chặng 1–4 & Nâng cao** (`todo-api`) | [`lab-todo-api`](https://github.com/HigaWateru/NguyenManhHung_AI_Driven_ss8_1/tree/lab-todo-api) | Brainstorm, Spec, Plan tự viết, Plan agent, So sánh plan (`GET /tasks` tìm kiếm & lọc) | `check.mjs todo-api`: **31/31 đạt**; `advanced`: **14/14 đạt** |
| **Lab — Chặng 5 Phản biện** (`todo-sort`) | [`lab-todo-sort`](https://github.com/HigaWateru/NguyenManhHung_AI_Driven_ss8_1/tree/lab-todo-sort) | Phản biện và sửa spec, plan sắp xếp `GET /tasks` kèm `LOG.md` | `check.mjs critique`: **24/24 đạt** |

## Cách clone để chấm tự động

```bash
# 1. In-Class (đặt trong thư mục in-class/starter/)
git clone -b in-class-group-fund https://github.com/HigaWateru/NguyenManhHung_AI_Driven_ss8_1.git group-fund

# 2. Lab todo-api (đặt trong thư mục lab/)
git clone -b lab-todo-api https://github.com/HigaWateru/NguyenManhHung_AI_Driven_ss8_1.git todo-api

# 3. Lab phản biện todo-sort (đặt trong thư mục lab/ai-critique/)
git clone -b lab-todo-sort https://github.com/HigaWateru/NguyenManhHung_AI_Driven_ss8_1.git todo-sort
```
