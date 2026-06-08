# AI Audit Log — [Mã lớp]_Nhóm[XX]_[Tên dự án]

> **Hướng dẫn:**
> - Cập nhật **ngay trong ngày** sau mỗi lần dùng AI
> - Mỗi lần dùng = 1 dòng trong bảng
> - **Mức hỗ trợ:** Low (AI gợi ý nhỏ) / Medium (AI viết phần lớn, nhóm chỉnh sửa) / High (AI viết phần lớn, nhóm chỉ dùng)
> - Cột **Đã chỉnh sửa gì?** bắt buộc — không được để "Dùng nguyên"

---

| Ngày | TV | Công cụ | Mục đích | File | Mức hỗ trợ | Đã chỉnh sửa gì? | Kiểm chứng |
|------|----|---------|----------|------|-----------|-----------------|-----------|
| DD-MM-YY | ? | ChatGPT / Copilot / Claude / Gemini | Mô tả ngắn mục đích dùng AI | Tên file | Low / Medium / High | Mô tả cụ thể đã sửa gì so với output AI | Test pass / kiểm tra thủ công / review |

<!-- 
HƯỚNG DẪN ĐIỀN:
- Cột TV: ký tự đại diện thành viên (A, B, C, D...)
- Cột Công cụ: ChatGPT, GitHub Copilot, Claude, Gemini, Grok, v.v.
- Cột Mức hỗ trợ:
    Low    = AI gợi ý 1–2 dòng / autocomplete nhỏ — bạn tự viết phần lớn
    Medium = AI viết bản nháp — bạn hiểu và chỉnh sửa đáng kể trước khi dùng
    High   = AI viết phần lớn logic — bạn dùng với ít chỉnh sửa (cần giải thích rõ)
- Cột Kiểm chứng: mô tả cách bạn xác nhận code đúng (test pass, chạy thử, review với GV...)

VÍ DỤ (xóa khi nộp bài thật):
| 26-05-20 | A | ChatGPT | Hỏi cách viết BankAccount với kiểm tra số dư âm | BankAccount.java | Medium | Thêm throws IllegalArgumentException, sửa điều kiện withdraw | JUnit test 4/4 pass |
| 26-05-21 | B | Copilot | Autocomplete vòng lặp tính tổng mảng | Calculator.java | Low | Đổi tên biến cho rõ nghĩa | Unit test pass |
| 26-05-22 | C | Claude | Giải thích cách mock dependency trong JUnit 5 | AccountServiceTest.java | High | Tự viết lại test cases theo ý hiểu riêng | 6/6 test pass, review với giảng viên |
-->
