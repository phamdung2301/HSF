# Reflection Report — [Mã lớp]_Nhóm[XX]_[Tên dự án]

**Thành viên:** [A (Leader), B, C, D]  
**Tuần:** [Final / Tuần N] | **Ngày:** YYYY-MM-DD

---

## 1. Nhóm đã xây dựng được gì?

<!-- Mô tả ngắn gọn:
     - Các tính năng / module đã hoàn thành
     - Những gì còn thiếu / chưa làm được
     - Kết quả CI (test pass bao nhiêu %, coverage đạt mức nào)
-->

---

## 2. Phần AI đã hỗ trợ như thế nào?

<!-- Liệt kê theo từng công cụ:
     - [Tên tool]: hữu ích cho việc gì, ví dụ cụ thể
     - Đánh giá tổng thể: AI giúp tiết kiệm bao nhiêu thời gian? Có xứng đáng không?
-->

---

## 3. AI đã sai / thiếu ở đâu?

<!-- Bắt buộc có ít nhất 2–3 điểm cụ thể:
     - AI gợi ý gì sai? (trích dẫn cụ thể nếu nhớ được)
     - Tại sao sai? (lý do kỹ thuật)
     - Nhóm phát hiện bằng cách nào? (test fail, review code, chạy thử...)
-->

---

## 4. Khó khăn lớn nhất?

<!-- Mô tả 1–2 khó khăn lớn nhất:
     - Vấn đề là gì?
     - Nhóm đã giải quyết thế nào?
     - Nếu chưa giải quyết được, kế hoạch tiếp theo là gì?
-->

---

## 5. Đóng góp từng thành viên

| TV | Vai trò | PR đã merge | Commits | Ghi chú |
|----|---------|------------|---------|---------|
| A  | [Leader / Role] | #..., #... | [số] | |
| B  | [Role] | #..., #... | [số] | |
| C  | [Role] | #..., #... | [số] | |
| D  | [Role] | #..., #... | [số] | |

> **Lưu ý:** Số liệu phải khớp với GitHub Insights — giảng viên sẽ đối chiếu.

---

## 6. Nếu làm lại sẽ cải thiện gì?

<!-- Ít nhất 3 điểm cụ thể — không được chung chung như "làm việc tốt hơn":
     - Về kỹ thuật: thư viện / pattern / cách tiếp cận sẽ chọn khác?
     - Về quy trình: phân công / giao tiếp / review code sẽ thay đổi gì?
     - Về sử dụng AI: sẽ dùng AI khác đi thế nào?
-->

---

<!--
VÍ DỤ ĐÃ ĐIỀN (xóa khi nộp bài thật):

## 1. Nhóm đã xây dựng được gì?
Hệ thống quản lý tài khoản ngân hàng với: BankAccount, Transaction, AccountService.
Tất cả phương thức nghiệp vụ có unit test, coverage đạt 78%.
Chưa làm được: export báo cáo CSV (thiếu thời gian).

## 2. Phần AI đã hỗ trợ như thế nào?
- Copilot: hữu ích cho autocomplete getter/setter, vòng lặp đơn giản → tiết kiệm ~30%
- ChatGPT: giải thích exception hierarchy Java, gợi ý cấu trúc test AAA
- Claude: debug lỗi khó hiểu khi mock với Mockito — giải thích tốt lý do

## 3. AI đã sai / thiếu ở đâu?
- ChatGPT gợi ý dùng `double` cho số tiền → sai (floating-point), phải dùng BigDecimal
- AI tạo test chỉ kiểm tra happy path, không có edge case (số âm, null, overflow)
- Copilot tự động thêm import cũ `junit.framework.TestCase` thay vì JUnit 5

## 4. Khó khăn lớn nhất?
- Tuần 2: Conflict khi A và C cùng sửa AccountService.java
  → Fix: phân công rõ ai sở hữu file nào, dùng PR nhanh (< 1 ngày)
- Tuần 3: CI fail vì test dùng `new Date()` không deterministic
  → Fix: mock Clock, inject thay vì dùng trực tiếp System.currentTimeMillis()

## 5. Đóng góp từng thành viên
| TV | Vai trò | PR đã merge | Commits | Ghi chú |
|----|---------|------------|---------|---------|
| A | Leader + BankAccount | #1,#5,#8 | 28 | Review tất cả PR |
| B | Transaction | #2,#6 | 19 | Test coverage tốt |
| C | AccountService | #3,#7,#9 | 24 | Logic phức tạp nhất |
| D | Utils + CI fix | #4 | 15 | Fix CI workflow |

## 6. Nếu làm lại sẽ cải thiện gì?
- Dùng BigDecimal từ đầu, không phải refactor giữa chừng
- Viết test TRƯỚC khi code (TDD) — phát hiện lỗi sớm hơn
- Họp nhanh 10 phút sau mỗi buổi lab thay vì nhắn tin rời rạc
-->
