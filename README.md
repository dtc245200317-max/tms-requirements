# TMS - Hệ thống Quản lý Đào tạo (ICTU)

Repository quản lý yêu cầu cho dự án **Hệ thống Quản lý Đào tạo (TMS)** — thực hành **Mục 5.3 (GitHub Issues & Projects)** và **tương đương Mục 5.4 (Jira RM: Custom Fields, RE Lifecycle, JQL, Traceability, Dashboard)** thuộc Chương 5.

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng (3 Phase: MVP / Enhanced / Advanced)
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu (NEED → FEAT → UC → SUPL)
- **NEED** → Milestone + Issue Epic (`feature` + `NEED-0x`)
- **FEAT** → Label `feature` + Issue Epic chứa Task List các UC/SUPL con
- **UC** → Issue với label `use-case` (template User Story)
- **SUPL** → Issue với label `non-functional` + `FURPS-*`
- **Change Request (CR)** → Issue với label `change-request` (template Change Request)

### Trạng thái yêu cầu (RE Lifecycle — GitHub Projects Kanban 6 cột)
| Cột Projects | Ý nghĩa | Tương đương Jira 5.4 |
|-------------|---------|----------------------|
| **Backlog** | Yêu cầu đã đề xuất, chưa ưu tiên cho sprint hiện tại | Proposed |
| **In Analysis** | BA đang phân tích, làm rõ nghiệp vụ | In Analysis |
| **Specified** | Đã có Acceptance Criteria đầy đủ, sẵn sàng cho dev | Specified (Ready for Dev) |
| **In Development** | Developer đang code (có branch/PR liên kết) | In Development |
| **In Review** | QA đang test / PR đang review | In Review |
| **Done** | Đã hoàn thành, đã merge và verify | Done |

### Custom Fields trên GitHub Projects (mô phỏng Jira 5.4)
- `NEED ID` (Single Select): `NEED-01`, `NEED-02`, `NEED-03`
- `FEAT ID` (Single Select): `FEAT-01`, `FEAT-02`, `FEAT-03`
- `Kano Category` (Single Select): `Basic`, `Performance`, `Delighter`, `Indifferent`, `Reverse`
- `MoSCoW Priority` (Single Select): `Must-have`, `Should-have`, `Could-have`, `Won't-have`
- `Priority` (Single Select): `P0-Critical`, `P1-High`, `P2-Medium`, `P3-Low`
- `Stakeholder` (Text): Sinh viên, Giảng viên, Phòng Đào tạo, Ban Giám hiệu, Phụ huynh
- `FURPS+ Type` (Single Select): `F`, `U`, `R`, `P`, `S`, `N/A`

### Traceability
- Mỗi **Epic FEAT** chứa **Task List** liên kết trực tiếp đến các UC và SUPL con.
- Mỗi **UC / SUPL** ghi rõ `FEAT ID`, `NEED ID` và mention `#issue` cha để tạo cross-reference 2 chiều.
- Mỗi **Pull Request (PR)** phải mention ít nhất 1 issue (ví dụ: `Closes #7`).
- Workflow [`.github/workflows/check-traceability.yml`](.github/workflows/check-traceability.yml) tự động chạy định kỳ thứ Hai hàng tuần để phát hiện UC không liên kết FEAT.

## Tự động hóa (GitHub Actions & Built-in Automation)
1. **Built-in Project Workflows**:
   - Auto-add issues có label `use-case` vào project (cột `Backlog`)
   - Item closed → tự động chuyển sang `Done`
   - Item reopened → tự động chuyển về `In Analysis`
   - Pull request merged → tự động chuyển sang `In Review`
2. **GitHub Actions**:
   - `check-traceability.yml`: Kiểm tra traceability định kỳ (cron `0 9 * * 1` + manual dispatch)
   - `auto-label-needs-analysis.yml`: Tự động gán label `needs-analysis` cho issue mới (trừ `bug`)
   - `auto-close-issue.yml`: Tự động đóng issue liên kết khi PR được merge

## Liên kết nhanh
- [Kanban Board (TMS — Requirement Tracker)](https://github.com/dtc245200317-max/tms-requirements/projects)
- [Issue Templates](https://github.com/dtc245200317-max/tms-requirements/issues/new/choose)
- [Labels](https://github.com/dtc245200317-max/tms-requirements/labels)
- [Milestones](https://github.com/dtc245200317-max/tms-requirements/milestones)
- [Traceability Matrix (Docs)](docs/Traceability-Matrix.md)
- [Traceability Matrix (Wiki)](https://github.com/dtc245200317-max/tms-requirements/wiki/Traceability)
- [Tài liệu tương đương 5.4 (Jira RM Guide, JQL, Workflow, Dashboard)](docs/5.4-Jira-Equivalent-and-Guide.md)
- [Câu hỏi Tự kiểm tra 5.3 & 5.4](docs/Self-Check-5.3-5.4.md)
