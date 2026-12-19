# Traceability Matrix — TMS (ICTU)

Ma trận truy vết hai chiều **NEED → FEAT → UC → SUPL → CR** cho dự án Hệ thống Quản lý Đào tạo (TMS).

| Issue | Mã YC | Loại | NEED | FEAT | UC liên quan | SUPL / CR | MoSCoW | Kano | Milestone | Trạng thái (Kanban) |
|-------|-------|------|------|------|--------------|-----------|--------|------|-----------|---------------------|
| [#1](https://github.com/dtc245200317-max/tms-requirements/issues/1) | `NEED-01` | NEED (Epic) | NEED-01 | FEAT-01 | UC-DK-01, UC-DK-02, UC-DK-03 | SUPL-P-01, CR-01 | Must-have | Performance | Phase 1 — MVP | In Development |
| [#2](https://github.com/dtc245200317-max/tms-requirements/issues/2) | `NEED-02` | NEED (Epic) | NEED-02 | FEAT-02 | UC-CTDT-01 | SUPL-U-01 | Must-have | Basic | Phase 2 — Enhanced | Specified |
| [#3](https://github.com/dtc245200317-max/tms-requirements/issues/3) | `NEED-03` | NEED (Epic) | NEED-03 | FEAT-03 | UC-CB-01 | — | Should-have | Delighter | Phase 3 — Advanced | In Analysis |
| [#4](https://github.com/dtc245200317-max/tms-requirements/issues/4) | `FEAT-01` | FEAT (Epic) | NEED-01 (#1) | FEAT-01 | #7, #8, #9 | #12, #14 | Must-have | Performance | Phase 1 — MVP | In Development |
| [#5](https://github.com/dtc245200317-max/tms-requirements/issues/5) | `FEAT-02` | FEAT (Epic) | NEED-02 (#2) | FEAT-02 | #10 | #13 | Must-have | Basic | Phase 2 — Enhanced | Specified |
| [#6](https://github.com/dtc245200317-max/tms-requirements/issues/6) | `FEAT-03` | FEAT (Epic) | NEED-03 (#3) | FEAT-03 | #11 | — | Should-have | Delighter | Phase 3 — Advanced | In Analysis |
| [#7](https://github.com/dtc245200317-max/tms-requirements/issues/7) | `UC-DK-01` | UC | NEED-01 (#1) | FEAT-01 (#4) | — | SUPL-P-01 (#12), CR-01 (#14) | Must-have | Performance | Phase 1 — MVP | In Development |
| [#8](https://github.com/dtc245200317-max/tms-requirements/issues/8) | `UC-DK-02` | UC | NEED-01 (#1) | FEAT-01 (#4) | — | — | Must-have | Basic | Phase 1 — MVP | In Review |
| [#9](https://github.com/dtc245200317-max/tms-requirements/issues/9) | `UC-DK-03` | UC | NEED-01 (#1) | FEAT-01 (#4) | — | — | Should-have | Basic | Phase 1 — MVP | Done (Closed) |
| [#10](https://github.com/dtc245200317-max/tms-requirements/issues/10) | `UC-CTDT-01` | UC | NEED-02 (#2) | FEAT-02 (#5) | — | SUPL-U-01 (#13) | Must-have | Basic | Phase 2 — Enhanced | Specified |
| [#11](https://github.com/dtc245200317-max/tms-requirements/issues/11) | `UC-CB-01` | UC | NEED-03 (#3) | FEAT-03 (#6) | — | — | Should-have | Delighter | Phase 3 — Advanced | Backlog |
| [#12](https://github.com/dtc245200317-max/tms-requirements/issues/12) | `SUPL-P-01` | SUPL (`FURPS-P`) | NEED-01 (#1) | FEAT-01 (#4) | UC-DK-01 (#7) | — | Must-have | Performance | Phase 1 — MVP | Specified |
| [#13](https://github.com/dtc245200317-max/tms-requirements/issues/13) | `SUPL-U-01` | SUPL (`FURPS-U`) | NEED-02 (#2) | FEAT-02 (#5) | UC-CTDT-01 (#10) | — | Should-have | Basic | Phase 2 — Enhanced | In Analysis |
| [#14](https://github.com/dtc245200317-max/tms-requirements/issues/14) | `CR-01` | Change Request | NEED-01 (#1) | FEAT-01 (#4) | UC-DK-01 (#7) | — | Must-have | Performance | Phase 1 — MVP | Backlog (`blocked`) |

## Kiểm tra GAP (Traceability Coverage)
- **Số NEED:** 3/3 đều đã có FEAT liên kết (100%).
- **Số FEAT:** 3/3 đều đã có UC con liên kết (100%).
- **Số UC:** 5/5 đều đã có `FEAT ID` và mention FEAT cha (100%).
- **Số SUPL:** 2/2 đều đã gắn label `FURPS-*`, có `FEAT ID` và liên kết UC (100%).
- **Change Request:** 1/1 đang ở trạng thái chờ CCB review (`blocked`).
- **Tự động kiểm tra:** GitHub Actions workflow `.github/workflows/check-traceability.yml` chạy lúc 09:00 UTC thứ Hai hàng tuần hoặc chạy thủ công qua tab **Actions**.
