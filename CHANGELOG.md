# Changelog — [Mã lớp]_Nhóm[XX]_[Tên dự án]

> Format: [Semantic Versioning](https://semver.org) | [Keep a Changelog](https://keepachangelog.com)  
> Cập nhật mỗi khi merge Pull Request vào `main`.

---

## [Unreleased]
<!-- Các thay đổi đang làm, chưa release -->

---

## [0.1.0] — YYYY-MM-DD
> *Mô tả ngắn sprint/tuần này làm gì*

### Added — Thêm mới
- [TV-A] Tạo cấu trúc project, cấu hình Maven và CI
- [TV-?] ...

### Changed — Thay đổi
- ...

### Fixed — Sửa lỗi
- ...

### Removed — Xóa
- ...

---

<!--
HƯỚNG DẪN ĐIỀN:

Mỗi mục [X.Y.Z] — YYYY-MM-DD tương ứng với 1 sprint / milestone.
Ghi theo category: Added / Changed / Fixed / Removed.
Thêm [TV-X] đầu dòng để biết thành viên nào làm.

VÍ DỤ ĐÃ ĐIỀN (xóa khi nộp bài thật):

## [0.3.0] — 2026-06-01
> Sprint 3: AccountService + Integration

### Added
- [TV-C] AccountService với deposit, withdraw, transfer giữa tài khoản
- [TV-C] Validation: số tiền phải > 0, không transfer cho chính mình
- [TV-D] Unit tests AccountService: 12 test cases, coverage 85%
- [TV-A] CI badge vào README.md

### Fixed
- [TV-D] Fix CI fail do test dùng System.currentTimeMillis() không deterministic → mock Clock
- [TV-B] Sửa NullPointerException khi accountId = null trong BankAccount constructor

---

## [0.2.0] — 2026-05-25
> Sprint 2: Transaction + BankAccount hoàn thiện

### Added
- [TV-B] Class Transaction với transactionId, amount, type (DEPOSIT/WITHDRAW), timestamp
- [TV-A] BankAccount.getTransactionHistory() trả về List<Transaction>
- [TV-B] Unit tests Transaction: 8 test cases

### Changed
- [TV-A] BankAccount: đổi balance từ double → BigDecimal (fix floating-point)
- [TV-A] Exception message chi tiết hơn

### Fixed
- [TV-C] Sửa withdraw() không kiểm tra amount <= 0

---

## [0.1.0] — 2026-05-18
> Sprint 1: Setup + BankAccount cơ bản

### Added
- [TV-A] Khởi tạo project Maven, cấu hình pom.xml với JUnit 5 + JaCoCo
- [TV-A] GitHub Actions CI workflow
- [TV-A] Class BankAccount: constructor, deposit(), withdraw(), getBalance()
- [TV-A] Unit tests BankAccount: 6 test cases ban đầu
-->
