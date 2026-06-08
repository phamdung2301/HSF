# Prompt Log — [Mã lớp]_Nhóm[XX]_[Tên dự án]

> **Hướng dẫn:**
> - Mỗi lần dùng AI với mục đích khác nhau → thêm 1 mục `## Prompt #N`
> - Copy **đúng nguyên văn** prompt đã nhập vào AI — không viết tóm tắt
> - Phần "Kết quả AI tạo ra và vấn đề" phải mô tả cụ thể, không ghi "OK" hay "tốt"
> - Phần "Cách nhóm sử dụng" phải chứng minh nhóm hiểu và chủ động điều chỉnh
> - File này là **bằng chứng** quá trình làm việc — giảng viên sẽ đọc kỹ

---

## Prompt #1 — [Tên ngắn mô tả mục đích]

**Ngày:** YYYY-MM-DD | **TV:** [Ký tự thành viên] | **Công cụ:** [ChatGPT / Copilot / Claude / ...]

### Prompt đã dùng:
```
[Dán nguyên văn prompt bạn đã nhập vào AI tại đây]
```

### Kết quả AI tạo ra và vấn đề:
<!-- Mô tả:
     - AI tạo ra gì? (mô tả ngắn output)
     - Điểm đúng / hữu ích là gì?
     - Điểm thiếu / sai / không phù hợp là gì?
-->

### Cách nhóm sử dụng:
<!-- Mô tả cụ thể:
     - Giữ lại phần nào từ output AI?
     - Tự viết lại / thêm / sửa phần nào?
     - Tại sao phải sửa?
-->

### Kiểm chứng:
<!-- Mô tả cách xác nhận code đúng:
     - Chạy test nào? Kết quả ra sao?
     - Kiểm tra thủ công như thế nào?
-->

---

## Prompt #2 — [Tên ngắn mô tả mục đích]

**Ngày:** YYYY-MM-DD | **TV:** [Ký tự thành viên] | **Công cụ:** [...]

### Prompt đã dùng:
```
[Dán nguyên văn prompt]
```

### Kết quả AI tạo ra và vấn đề:


### Cách nhóm sử dụng:


### Kiểm chứng:


---

<!-- Thêm ## Prompt #3, #4, ... tương tự bên trên khi cần -->

<!--
VÍ DỤ ĐÃ ĐIỀN (xóa khi nộp bài thật):

## Prompt #1 — Viết class BankAccount cơ bản

**Ngày:** 2026-05-20 | **TV:** A | **Công cụ:** ChatGPT

### Prompt đã dùng:
```
Tôi cần viết class BankAccount trong Java với các yêu cầu sau:
- Thuộc tính: accountId (String), ownerName (String), balance (double)
- Constructor nhận đủ 3 thuộc tính, balance phải >= 0
- Phương thức deposit(double amount): thêm tiền, amount phải > 0
- Phương thức withdraw(double amount): rút tiền, không cho rút quá số dư
- Phương thức getBalance(): trả về số dư hiện tại
Yêu cầu: ném IllegalArgumentException với thông báo rõ ràng khi input không hợp lệ.
```

### Kết quả AI tạo ra và vấn đề:
AI tạo ra class đúng cấu trúc, constructor và 2 phương thức hoạt động.
Vấn đề phát hiện sau khi đọc kỹ:
1. `withdraw()` kiểm tra `amount > balance` nhưng không kiểm tra `amount <= 0` → có thể rút số âm
2. Exception message quá ngắn: "Invalid amount" → không rõ tại sao invalid
3. Không có `@throws` Javadoc

### Cách nhóm sử dụng:
- Giữ lại: cấu trúc class, logic deposit, kiểm tra balance
- Tự sửa: thêm `if (amount <= 0)` trong withdraw()
- Tự sửa: đổi message thành "Withdrawal amount must be positive and not exceed balance"
- Tự thêm: Javadoc cho từng phương thức

### Kiểm chứng:
- Viết 6 test cases: deposit hợp lệ, deposit âm, withdraw hợp lệ, withdraw quá số dư, withdraw âm, constructor balance âm
- Kết quả: 6/6 pass
-->
