# [Mã lớp]\_Nhóm[XX]\_[Tên dự án]

> **Môn:** SWT301 — Software Testing | **GVHD:** [Tên giảng viên]

<!-- Sau khi nhóm được tạo repo, thay <org> và <repo> bằng đường dẫn thực -->
![CI Status](https://github.com/<org>/<repo>/actions/workflows/ci.yml/badge.svg)

---

## 👥 Thành viên nhóm

| MSSV | Họ tên | GitHub | Vai trò |
|------|--------|--------|---------|
| DE190526 | Phạm Hà Đắc Dũng | @phamdung2301 | Leader |
| DE190515 | Nguyễn Đức Lộc   | @CooLD-29 | Dev     |
| DE190236 | Nguyễn Hữu Phát     | @Phat12042005 | Dev     |
| DE190076 | Ngô Quốc Thành Luân   | @ThanhLuan-2005 | Dev     |

---

## 📋 Mô tả dự án

<!-- Mô tả ngắn gọn (2–4 câu):
     - Hệ thống/tính năng nhóm xây dựng là gì?
     - Công nghệ sử dụng (Java 21 LTS, Maven, JUnit 5, ...)
-->

---

## 📁 Cấu trúc thư mục

```
project-root/
├── src/                          ← Source code Java (nhóm viết)
├── tests/                        ← Unit tests JUnit 5 (nhóm viết)
│
├── README.md                     ← File này — điền thông tin nhóm
├── AI_AUDIT_LOG.md               ← Nhật ký dùng AI — cập nhật sau mỗi lần dùng
├── PROMPTS.md                    ← Chi tiết từng prompt đã dùng với AI
├── REFLECTION.md                 ← Phản ánh nhóm — nộp cuối kỳ
├── CHANGELOG.md                  ← Nhật ký thay đổi theo sprint
│
├── SV_guide.md                   ← 📖 Hướng dẫn làm việc nhóm (ĐỌC TRƯỚC)
├── pom.xml                       ← Maven: JUnit 5 + JaCoCo + Checkstyle
├── checkstyle.xml                ← Quy tắc coding style
└── .github/
    ├── pull_request_template.md  ← Form tự động điền khi tạo PR
    ├── ISSUE_TEMPLATE/           ← 4 loại issue: feature/bug/test/refactor
    └── workflows/
        └── ci.yml                ← CI tự động chạy khi push / PR
```

---

## ⚡ Bắt đầu nhanh

> **Đọc [`SV_guide.md`](SV_guide.md) trước** — có hướng dẫn từng bước và code mẫu AccountService.

### Yêu cầu môi trường

| Công cụ | Phiên bản | Tải về |
|---------|-----------|--------|
| Java JDK | 21 (LTS) | https://adoptium.net |
| Maven | 3.8+ | https://maven.apache.org |
| IDE | IntelliJ IDEA | https://jetbrains.com/idea |
| Git | 2.x+ | https://git-scm.com |

### Mở project lần đầu

```bash
# 1. Clone repo về máy
git clone <link-repo-github-classroom-của-nhóm>
cd <tên-repo>

# 2. Mở IntelliJ: File → Open → chọn thư mục → Open as Project
#    IntelliJ tự nhận pom.xml và tải dependencies

# 3. Kiểm tra project chạy được
mvn compile
```

### Lệnh Maven thường dùng

```bash
mvn compile              # Biên dịch source code
mvn test                 # Chạy tất cả unit tests
mvn test jacoco:report   # Test + tạo báo cáo coverage HTML
mvn checkstyle:check     # Kiểm tra coding style
mvn verify               # Tất cả trong một lệnh
```

Xem coverage: mở `target/site/jacoco/index.html` sau khi chạy `mvn test jacoco:report`.

---

## 🔄 CI/CD — Tự động kiểm tra

Mỗi khi **push code** hoặc **tạo Pull Request**, GitHub Actions tự chạy 4 bước:

| Bước | Kiểm tra gì | Kết quả |
|------|------------|---------|
| ① Build + Checkstyle | Biên dịch + coding style | Artifact: `checkstyle-report` |
| ② Tests + Coverage | JUnit 5 + JaCoCo coverage | Artifact: `jacoco-coverage-report` |
| ③ Docs Check | 5 file markdown có nội dung không | Cảnh báo nếu thiếu |
| ④ Summary | Tổng hợp kết quả | Comment tự động lên PR |

Xem kết quả: tab **Actions** → chọn workflow run → xem từng job.

---

## 🌿 Quy tắc làm việc nhóm

### Branch & Pull Request
```
❌ KHÔNG push thẳng vào main
✅ Tạo branch → code → commit → push → tạo PR → 1 người review → merge
```

| Loại công việc | Tên branch |
|---------------|-----------|
| Tính năng mới | `feature/tên-tính-năng` |
| Sửa lỗi | `fix/mô-tả-lỗi` |
| Viết test | `test/tên-class` |
| Tài liệu | `docs/tên-file` |

### Commit message
Dùng format: `type: mô tả ngắn gọn bằng tiếng Anh hoặc Việt`

```
feat: add BankAccount with deposit/withdraw
test: add unit tests for AccountService transfer
fix: handle null input in withdraw()
docs: update AI_AUDIT_LOG with ChatGPT session
refactor: extract validateAmount() from placeOrder()
chore: update pom.xml groupId to se1801.nhom05
```

### Quy tắc dùng AI
- Mọi lần dùng AI → cập nhật **`AI_AUDIT_LOG.md`** ngay trong ngày
- Prompt đáng chú ý → thêm vào **`PROMPTS.md`** với đầy đủ 4 phần
- Không được dùng code AI mà không hiểu — giảng viên sẽ hỏi trong buổi báo cáo

---

## 📝 Tài liệu bắt buộc

| File | Ai điền | Khi nào |
|------|---------|---------|
| [`AI_AUDIT_LOG.md`](AI_AUDIT_LOG.md) | Tất cả | Sau mỗi lần dùng AI |
| [`PROMPTS.md`](PROMPTS.md) | Tất cả | Khi có prompt đáng ghi lại |
| [`REFLECTION.md`](REFLECTION.md) | Leader tổng hợp | Cuối kỳ |
| [`CHANGELOG.md`](CHANGELOG.md) | D (hoặc phân công) | Sau mỗi sprint / PR merge |

---

## ❓ Câu hỏi thường gặp

**Q: Làm thế nào để xem coverage của nhóm mình?**  
A: Chạy `mvn test jacoco:report` → mở `target/site/jacoco/index.html`.  
Hoặc vào GitHub → Actions → Artifacts → tải `jacoco-coverage-report`.

**Q: CI báo "No tests found" là sao?**  
A: Thư mục `tests/` chưa có file Java. Tạo file test đầu tiên là CI sẽ xanh.

**Q: Muốn thêm thư viện Mockito?**  
A: Thêm vào `pom.xml` phần `<dependencies>` (xem hướng dẫn trong `SV_guide.md`).

**Q: Push bị từ chối `remote: error: protected branch`?**  
A: Không được push thẳng vào `main`. Tạo branch mới → push → tạo PR.

**Q: Mình không biết viết AI Audit Log như thế nào?**  
A: Xem ví dụ có comment trong file `AI_AUDIT_LOG.md` và `PROMPTS.md`.
