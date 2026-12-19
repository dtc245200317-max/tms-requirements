# Trả lời câu hỏi Tự kiểm tra — Mục 5.3 & 5.4

## Phần 5.3: GitHub Issues & Projects

### 1. Phân tích Kanban board sau khi hoàn thành thực hành
- **(a) Số lượng issue trong mỗi cột:**
  - `Backlog`: 2 issues (`#11` UC-CB-01, `#14` CR-01)
  - `In Analysis`: 3 issues (`#3` NEED-03, `#6` FEAT-03, `#13` SUPL-U-01)
  - `Specified`: 4 issues (`#2` NEED-02, `#5` FEAT-02, `#10` UC-CTDT-01, `#12` SUPL-P-01)
  - `In Development`: 3 issues (`#1` NEED-01, `#4` FEAT-01, `#7` UC-DK-01)
  - `In Review`: 1 issue (`#8` UC-DK-02)
  - `Done`: 1 issue (`#9` UC-DK-03 — closed)
- **(b) Issue đang bị blocked:** `#14` `[CR-01] Bổ sung danh sách chờ tự động khi lớp học phần hết chỗ` (gắn label `blocked`, chờ quyết định CCB).
- **(c) Cách biết issue sẵn sàng cho developer:** Lọc theo cột `Specified` hoặc label `ready-for-dev` (đã có đầy đủ Acceptance Criteria, FEAT ID, MoSCoW, Kano).

### 2. So sánh Issue Template và GitHub Actions
- **Issue Template** giải quyết vấn đề *chuẩn hóa đầu vào* ngay tại thời điểm con người tạo yêu cầu (tránh thiếu FEAT ID, thiếu Acceptance Criteria, sai format).
- **GitHub Actions** giải quyết vấn đề *kiểm tra, thực thi và tự động hóa sau khi tạo/cập nhật* (gán label tự động, đóng issue khi merge PR, quét GAP định kỳ).
- **Có thể dùng một trong hai không?** Không hiệu quả nếu thiếu một bên: chỉ có Template thì người dùng vẫn có thể bỏ trống nội dung; chỉ có Actions thì thiếu hướng dẫn chuẩn hóa ngay từ đầu.

### 3. Phát hiện UC mới quên liên kết FEAT và quên gán label
1. **Built-in Automation:** Issue không có label `use-case` sẽ không tự vào board theo rule lọc `label:use-case` (hoặc nếu auto-add toàn bộ issue thì vẫn nằm ở `Backlog` chờ triage).
2. **GitHub Actions:** `auto-label-needs-analysis.yml` tự động gắn `needs-analysis` để đưa vào danh sách BA rà soát; `check-traceability.yml` chạy định kỳ cảnh báo các UC thiếu `FEAT ID:`.
3. **Quy trình thủ công:** BA/RE Lead triage các issue mới gắn `needs-analysis` mỗi buổi standup/sprint grooming và bổ sung `FEAT ID` + label trước khi chuyển sang `Specified`.

### 4. GitHub Actions YAML tự động gán `needs-analysis` (trừ `bug`)
Đã triển khai thực tế tại file [`.github/workflows/auto-label-needs-analysis.yml`](../.github/workflows/auto-label-needs-analysis.yml).

### 5. Đánh giá GitHub Issues & Projects cho quy mô 12 người, 80 UC
- Vẫn có thể đáp ứng tốt ở giai đoạn đầu (MVP) nhờ chi phí miễn phí và tích hợp Git/PR/Actions liền mạch.
- **Hạn chế khi mở rộng lên 80 UC:** thiếu validator chặn chuyển cột sai quy trình, báo cáo Burndown/CFD hạn chế, quản lý liên kết phức tạp chủ yếu dựa vào task list & script.
- **Cách khắc phục:** dùng GitHub Projects v2 với custom fields (`NEED ID`, `FEAT ID`, `Kano`, `MoSCoW`, `FURPS+ Type`), thiết lập Actions kiểm tra traceability tự động, bổ sung Notion/Docs cho đặc tả SRS/BRD dài; nếu yêu cầu compliance/audit cao hơn thì cân nhắc nâng cấp lên Jira Cloud.

---

## Phần 5.4: Jira RM

### 1. Custom Fields (Jira) vs Labels (GitHub)
- **Labels** phù hợp khi dự án nhỏ (< 30–50 yêu cầu), số lượng thuộc tính ít, chủ yếu để lọc nhanh.
- **Custom Fields** bắt buộc khi dự án vừa–lớn cần kiểu dữ liệu chặt chẽ (Select List, Date, Number, Multi-line Text), ràng buộc Validator không được để trống, báo cáo đa chiều (Two Dimensional Filter, Pie Chart) và truy vấn JQL chính xác.

### 2. JQL tìm Story (UC) thuộc Epic `NEED-01`, `MoSCoW = Must-have`, trạng thái `"In Analysis"` quá 5 ngày chưa cập nhật
```jql
type = Story AND "Epic Link" = NEED-01 AND "MoSCoW Priority" = "Must-have" AND status = "In Analysis" AND updated <= -5d
```

### 3. Thiết kế 3 validators cho transition `"In Development → In Review"`
1. **PR Link / Development Validator:** Bắt buộc issue có ít nhất 1 Pull Request đã mở/liên kết.
2. **Test Notes / Code Review Checklist Validator:** Trường mô tả kiểm thử / Unit Test Result không được để trống.
3. **CI Pipeline / Acceptance Criteria Coverage Validator:** Xác nhận build CI thành công và không còn blocker bug đang mở liên kết qua `is blocked by`.

### 4. Thiết kế JQL Filter & Subscription gửi hàng tuần cho Trưởng phòng Đào tạo (PO)
- **JQL Filter:**
  ```jql
  type = Story AND "Epic Link" = NEED-01 AND labels != feature ORDER BY status ASC, "MoSCoW Priority" ASC
  ```
- **Cấu hình Subscription:** Lưu Filter thành `TMS - Weekly NEED-01 Report` → `Details` → `New subscription` → Recipients: tài khoản email Trưởng phòng Đào tạo (hoặc group `po-stakeholders`) → Schedule: `Days per week: Monday`, `Time: 08:00 AM` → bật gửi email định kỳ hàng tuần.

### 5. Lựa chọn công cụ cho dự án TMS (200–300 từ)
Với đặc điểm dự án TMS gồm 12 thành viên, thời gian 12 tháng, mô hình Hybrid và ước tính 50–80 Use Cases, việc lựa chọn công cụ cần cân bằng giữa chi phí, năng lực quản lý yêu cầu và trải nghiệm đội ngũ phát triển. Nếu dự án ở giai đoạn khởi động hoặc ngân sách hạn chế, **GitHub Issues & Projects** là lựa chọn tối ưu nhờ chi phí hoàn toàn miễn phí, đường cong học tập thấp (cả BA lẫn Dev đều quen thuộc), và tích hợp Git/PR/Actions liền mạch để tự động hóa việc đóng issue hay quét traceability định kỳ. Tuy nhiên, khi quy mô tăng vượt mốc 50 UC với nhiều stakeholder cần theo dõi sát tiến độ, những hạn chế của GitHub về validator quy trình và báo cáo trực quan sẽ lộ rõ. Khi đó, **Jira Cloud** (kết hợp Confluence cho tài liệu SRS/BRD) trở thành giải pháp vượt trội nhờ workflow engine chặt chẽ (Conditions, Validators, Post Functions), custom fields chuyên biệt (NEED ID, FEAT ID, Kano, MoSCoW), truy vấn JQL để phát hiện GAP bán tự động và Dashboard chia sẻ trực tiếp cho Ban Giám hiệu và Phòng Đào tạo. Do đó, khuyến nghị thực tiễn là áp dụng lộ trình linh hoạt: **dùng GitHub Issues & Projects + GitHub Actions trong Phase 1 (MVP)** để triển khai nhanh và tối ưu chi phí, đồng thời chuẩn hóa cấu trúc dữ liệu (custom fields, templates, traceability) sẵn sàng mở rộng hoặc tích hợp sang Jira khi dự án bước vào Phase 2–3 với quy mô yêu cầu và nhu cầu báo cáo tăng cao.
