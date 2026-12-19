# TMS — Hệ thống Quản lý Đào tạo (ICTU)

> Quản lý yêu cầu cho dự án **Hệ thống Quản lý Đào tạo (TMS — Training Management System)** sử dụng **GitHub Issues, GitHub Projects & GitHub Actions** (Thực hành Chương 5 — Môn Phân tích và Quản lý Yêu cầu, AMS331).

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng (3 Phases)
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (Upfront planning + Agile/Scrum)

---

## Cấu trúc quản lý yêu cầu

### 1. Phân cấp yêu cầu (NEED → FEAT → UC → SUPL)
- **NEED** → Epic issue với nhãn `need` + `NEED-01/02/03` (gắn với Milestone tương ứng)
- **FEAT** → Epic issue với nhãn `feature` (chứa task list liên kết tới các UC con)
- **UC** → User Story issue với nhãn `use-case` (chứa `FEAT ID`, Acceptance Criteria, Main/Exception Flows)
- **SUPL** → Yêu cầu phi chức năng với nhãn `non-functional` + phân loại `FURPS-F/U/R/P/S`
- **CR** → Change Request với nhãn `change-request`

### 2. Trạng thái yêu cầu (Kanban Board — 6 cột)

| Cột Projects | Ý nghĩa | Số lượng hiện tại |
|--------------|---------|-------------------|
| **Backlog** | Chưa được ưu tiên cho sprint hiện tại | 3 |
| **In Analysis** | BA đang phân tích, làm rõ yêu cầu | 6 |
| **Specified** | Đã có đầy đủ Acceptance Criteria (`ready-for-dev`) | 8 |
| **In Development** | Developer đang code (có branch/PR liên kết) | 5 (1 `blocked`) |
| **In Review** | QA đang kiểm thử / PR đang review | 3 |
| **Done** | Đã hoàn thành, đã merge & nghiệm thu | 3 |

### 3. Traceability & Tự động hóa
- Mỗi **NEED** chứa task list liên kết các **FEAT** con; mỗi **FEAT** chứa task list liên kết các **UC** con.
- Mỗi **UC** và **SUPL** đều ghi rõ `FEAT ID` / `NEED ID` / `UC liên quan` để duy trì truy vết hai chiều.
- Mỗi Pull Request phải mention ít nhất 1 issue (vd: `Closes #12`).
- **GitHub Actions** tự động hóa 3 luồng:
  - [`check-traceability.yml`](.github/workflows/check-traceability.yml): Quét định kỳ hằng tuần để phát hiện GAP truy vết.
  - [`auto-label-issue.yml`](.github/workflows/auto-label-issue.yml): Tự động gán `needs-analysis` và gửi checklist cho issue mới (trừ `bug`).
  - [`auto-close-issue.yml`](.github/workflows/auto-close-issue.yml): Tự động đóng và ghi nhận comment vào issue khi PR liên kết được merge.

---

## Liên kết nhanh

### GitHub Issues & Projects (Mục 5.3)
- 📋 [Kanban Board — TMS Requirement Tracker](https://github.com/users/dtc245200494-hue/projects/1)
- 📝 [Tạo yêu cầu mới (Issue Templates)](https://github.com/dtc245200494-hue/tms-requirements/issues/new/choose)
- 🗂️ [Danh sách toàn bộ Issues (28 yêu cầu)](https://github.com/dtc245200494-hue/tms-requirements/issues)
- 🎯 [Milestones (3 Phases)](https://github.com/dtc245200494-hue/tms-requirements/milestones)
- 🏷️ [Bộ Labels chuẩn hóa (22 nhãn)](https://github.com/dtc245200494-hue/tms-requirements/labels)
- 🔗 [Traceability Matrix (NEED → FEAT → UC → SUPL)](docs/TRACEABILITY.md)
- ⚙️ [GitHub Actions Workflows](https://github.com/dtc245200494-hue/tms-requirements/actions)

### Jira Cloud — `TMS — Quản lý Đào tạo` (Mục 5.4)
- 📌 [Jira Board — TMS (RE Lifecycle 7 trạng thái)](https://nhom02.atlassian.net/jira/core/projects/TMS/board)
- 📄 [Jira List — Toàn bộ 20 Issues (3 Epic, 5 FEAT, 7 UC, 4 SUPL, 1 CR)](https://nhom02.atlassian.net/jira/core/projects/TMS/list)
- 📊 [Jira Dashboard — TMS RE Dashboard (5 Gadgets)](https://nhom02.atlassian.net/jira/dashboards/10001)
- 🔍 [Jira JQL Filters — 6 bộ lọc & kiểm tra Traceability GAP](https://nhom02.atlassian.net/jira/filters)
