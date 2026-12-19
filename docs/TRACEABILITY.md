# 🔗 Traceability Matrix — Hệ thống Quản lý Đào tạo (TMS — ICTU)

Ma trận truy vết hai chiều **NEED → FEAT → UC → SUPL → CR** cho toàn bộ 28 yêu cầu trong repository `tms-requirements`.

## 1. Tổng quan độ phủ Traceability

| Loại yêu cầu | Số lượng | Độ phủ liên kết | GAP phát hiện |
|--------------|----------|-----------------|---------------|
| **NEED** (Nhu cầu nghiệp vụ) | 3 | 3/3 (100% có FEAT con) | 0 |
| **FEAT** (Tính năng sản phẩm) | 8 | 8/8 (100% liên kết NEED & có UC con) | 0 |
| **UC** (Ca sử dụng / User Story) | 11 | 11/11 (100% liên kết FEAT & NEED) | 0 |
| **SUPL** (Yêu cầu phi chức năng — FURPS+) | 5 | 5/5 (100% liên kết FEAT & UC) | 0 |
| **CR** (Change Request) | 1 | 1/1 (100% liên kết UC & FEAT bị ảnh hưởng) | 0 |
| **Tổng cộng** | **28** | **100%** | **0 GAP** |

---

## 2. Ma trận truy vết chi tiết (NEED → FEAT → UC → SUPL)

| Issue | Mã yêu cầu | Loại | NEED | FEAT | UC / SUPL liên quan | Ưu tiên (MoSCoW) | Trạng thái Kanban | Milestone |
|-------|------------|------|------|------|---------------------|------------------|-------------------|-----------|
| [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | **NEED-01** | NEED | NEED-01 | #4, #5, #6 | — | P0-Critical (Must-have) | In Development | Phase 1 — MVP |
| [#2](https://github.com/dtc245200494-hue/tms-requirements/issues/2) | **NEED-02** | NEED | NEED-02 | #7, #8, #9 | — | P1-High (Must-have) | Specified | Phase 2 — Enhanced |
| [#3](https://github.com/dtc245200494-hue/tms-requirements/issues/3) | **NEED-03** | NEED | NEED-03 | #10, #11 | — | P2-Medium (Should-have) | In Analysis | Phase 3 — Advanced |
| [#4](https://github.com/dtc245200494-hue/tms-requirements/issues/4) | **FEAT-01** | FEAT | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | FEAT-01 | #12, #13, #14; #23, #24, #26 | P0-Critical (Must-have) | In Development | Phase 1 — MVP |
| [#5](https://github.com/dtc245200494-hue/tms-requirements/issues/5) | **FEAT-02** | FEAT | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | FEAT-02 | #15, #16; #23, #26 | P1-High (Must-have) | Specified | Phase 1 — MVP |
| [#6](https://github.com/dtc245200494-hue/tms-requirements/issues/6) | **FEAT-04** | FEAT | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | FEAT-04 | #17; #24, #25 | P0-Critical (Must-have) | **Done** (Closed) | Phase 1 — MVP |
| [#7](https://github.com/dtc245200494-hue/tms-requirements/issues/7) | **FEAT-03** | FEAT | [#2](https://github.com/dtc245200494-hue/tms-requirements/issues/2) | FEAT-03 | #18; #26 | P1-High (Must-have) | Specified | Phase 2 — Enhanced |
| [#8](https://github.com/dtc245200494-hue/tms-requirements/issues/8) | **FEAT-06** | FEAT | [#2](https://github.com/dtc245200494-hue/tms-requirements/issues/2) | FEAT-06 | #19; #25 | P1-High (Must-have) | In Review | Phase 2 — Enhanced |
| [#9](https://github.com/dtc245200494-hue/tms-requirements/issues/9) | **FEAT-07** | FEAT | [#2](https://github.com/dtc245200494-hue/tms-requirements/issues/2) | FEAT-07 | #20; #27 | P2-Medium (Should-have) | In Analysis | Phase 2 — Enhanced |
| [#10](https://github.com/dtc245200494-hue/tms-requirements/issues/10) | **FEAT-05** | FEAT | [#3](https://github.com/dtc245200494-hue/tms-requirements/issues/3) | FEAT-05 | #21; #27 | P1-High (Should-have) | In Analysis | Phase 3 — Advanced |
| [#11](https://github.com/dtc245200494-hue/tms-requirements/issues/11) | **FEAT-08** | FEAT | [#3](https://github.com/dtc245200494-hue/tms-requirements/issues/3) | FEAT-08 | #22; #27 | P3-Low (Could-have) | Backlog | Phase 3 — Advanced |
| [#12](https://github.com/dtc245200494-hue/tms-requirements/issues/12) | **UC-DK-01** | UC | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | [#4](https://github.com/dtc245200494-hue/tms-requirements/issues/4) | SUPL: #23, #24, #26; CR: #28 | P0-Critical (Must-have) | In Development | Phase 1 — MVP |
| [#13](https://github.com/dtc245200494-hue/tms-requirements/issues/13) | **UC-DK-02** | UC | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | [#4](https://github.com/dtc245200494-hue/tms-requirements/issues/4) | SUPL: #23, #24 | P1-High (Must-have) | Specified | Phase 1 — MVP |
| [#14](https://github.com/dtc245200494-hue/tms-requirements/issues/14) | **UC-DK-03** | UC | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | [#4](https://github.com/dtc245200494-hue/tms-requirements/issues/4) | SUPL: #26 | P2-Medium (Should-have) | In Review | Phase 1 — MVP |
| [#15](https://github.com/dtc245200494-hue/tms-requirements/issues/15) | **UC-TKB-01** | UC | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | [#5](https://github.com/dtc245200494-hue/tms-requirements/issues/5) | SUPL: #23 (`blocked`) | P1-High (Must-have) | In Development (Blocked) | Phase 1 — MVP |
| [#16](https://github.com/dtc245200494-hue/tms-requirements/issues/16) | **UC-TKB-02** | UC | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | [#5](https://github.com/dtc245200494-hue/tms-requirements/issues/5) | SUPL: #26 | P1-High (Must-have) | Specified | Phase 1 — MVP |
| [#17](https://github.com/dtc245200494-hue/tms-requirements/issues/17) | **UC-DM-01** | UC | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | [#6](https://github.com/dtc245200494-hue/tms-requirements/issues/6) | SUPL: #24, #25 | P0-Critical (Must-have) | **Done** (Closed) | Phase 1 — MVP |
| [#18](https://github.com/dtc245200494-hue/tms-requirements/issues/18) | **UC-CTDT-01** | UC | [#2](https://github.com/dtc245200494-hue/tms-requirements/issues/2) | [#7](https://github.com/dtc245200494-hue/tms-requirements/issues/7) | SUPL: #26 | P1-High (Must-have) | Specified | Phase 2 — Enhanced |
| [#19](https://github.com/dtc245200494-hue/tms-requirements/issues/19) | **UC-BD-01** | UC | [#2](https://github.com/dtc245200494-hue/tms-requirements/issues/2) | [#8](https://github.com/dtc245200494-hue/tms-requirements/issues/8) | SUPL: #25 | P1-High (Must-have) | In Review | Phase 2 — Enhanced |
| [#20](https://github.com/dtc245200494-hue/tms-requirements/issues/20) | **UC-DB-01** | UC | [#2](https://github.com/dtc245200494-hue/tms-requirements/issues/2) | [#9](https://github.com/dtc245200494-hue/tms-requirements/issues/9) | SUPL: #27 | P2-Medium (Should-have) | In Analysis | Phase 2 — Enhanced |
| [#21](https://github.com/dtc245200494-hue/tms-requirements/issues/21) | **UC-CB-01** | UC | [#3](https://github.com/dtc245200494-hue/tms-requirements/issues/3) | [#10](https://github.com/dtc245200494-hue/tms-requirements/issues/10) | SUPL: #27 | P1-High (Should-have) | In Analysis | Phase 3 — Advanced |
| [#22](https://github.com/dtc245200494-hue/tms-requirements/issues/22) | **UC-AI-01** | UC | [#3](https://github.com/dtc245200494-hue/tms-requirements/issues/3) | [#11](https://github.com/dtc245200494-hue/tms-requirements/issues/11) | SUPL: #27 | P3-Low (Could-have) | Backlog | Phase 3 — Advanced |
| [#23](https://github.com/dtc245200494-hue/tms-requirements/issues/23) | **SUPL-P-01** | SUPL (`FURPS-P`) | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | #4, #5 | UC: #12, #13, #15 | P0-Critical (Must-have) | Specified | Phase 1 — MVP |
| [#24](https://github.com/dtc245200494-hue/tms-requirements/issues/24) | **SUPL-R-01** | SUPL (`FURPS-R`) | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | #4, #6 | UC: #12, #13, #17 | P0-Critical (Must-have) | Specified | Phase 1 — MVP |
| [#25](https://github.com/dtc245200494-hue/tms-requirements/issues/25) | **SUPL-F-01** | SUPL (`FURPS-F`) | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | #6, #8 | UC: #17, #19 | P0-Critical (Must-have) | **Done** (Closed) | Phase 1 — MVP |
| [#26](https://github.com/dtc245200494-hue/tms-requirements/issues/26) | **SUPL-U-01** | SUPL (`FURPS-U`) | [#2](https://github.com/dtc245200494-hue/tms-requirements/issues/2) | #4, #5, #7 | UC: #12, #14, #16, #18 | P1-High (Should-have) | In Development | Phase 2 — Enhanced |
| [#27](https://github.com/dtc245200494-hue/tms-requirements/issues/27) | **SUPL-S-01** | SUPL (`FURPS-S`) | [#3](https://github.com/dtc245200494-hue/tms-requirements/issues/3) | #9, #10, #11 | UC: #20, #21, #22 | P2-Medium (Should-have) | Backlog | Phase 3 — Advanced |
| [#28](https://github.com/dtc245200494-hue/tms-requirements/issues/28) | **CR-01** | CR | [#1](https://github.com/dtc245200494-hue/tms-requirements/issues/1) | [#4](https://github.com/dtc245200494-hue/tms-requirements/issues/4) | UC: #12, #13 | P2-Medium (Should-have) | In Analysis | Phase 1 — MVP |

---

## 3. Tự động kiểm tra Traceability

Repository đã thiết lập GitHub Actions workflow [`.github/workflows/check-traceability.yml`](../.github/workflows/check-traceability.yml) chạy định kỳ lúc **09:00 thứ Hai hằng tuần** (và có thể chạy thủ công qua `workflow_dispatch`) để tự động phát hiện:
- UC thiếu `FEAT ID:`
- SUPL thiếu `FEAT ID:` hoặc `UC liên quan:`
- FEAT thiếu `NEED ID:`
