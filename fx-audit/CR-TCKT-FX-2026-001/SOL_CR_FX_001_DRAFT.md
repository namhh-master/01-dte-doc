---
doc_id: SOL-CR-TCKT-FX-2026-001
change_id: CR-TCKT-FX-2026-001
short_title: Giải pháp CR FX Audit (BẢN NHÁP)
gate: 02-dte-solution
phase: DRAFT
owner: SA-TCKT
approved_by: TBD
status: draft cho BA review
---

# Giải pháp: CR-TCKT-FX-2026-001 (BẢN NHÁP)

Written for: BA và GVHD đọc để duyệt. Chưa được duyệt.

## 1. Phạm vi
Thay đổi luồng FX audit hiện có trên Pentaho và Oracle 19c, gồm:
- Thêm cột `SEVERITY_LEVEL` vào `RPT_APP.FX_AUDIT_REPORT` (theo `CR_FX_001_THEM_COT_MUC_DO_RUI_RO.md`).
- Tách job tổng thành hai job con: `ingest/ing_fx_src.kjb` và `report/rpt_fx_audit.kjb`.
- Ghi log chạy vào bảng `ETL.SYN_LOG` thay vì `RPT_APP.JOB_RUN_LOG`.
- Chuyển mật khẩu SMTP trong job sang biến `${...}`.

## 2. Kiến trúc đề xuất
- `etl_job_check_fx_report_daily.kjb` (job tổng cũ) đã bị gỡ khỏi `dte/02`.
- Job `ing_fx_src`: kiểm tra nguồn `SRC_SYNC_LOG`, chạy `trans_sync_ks_buttoan&doanhso_fx`, ghi 2 dòng `ETL.SYN_LOG` (một cho mỗi bảng STG).
- Job `rpt_fx_audit`: kiểm tra `DIM_CALENDAR`, `JOB_RUN_LOG` (đọc trạng thái chạy), `FX_RULE_REF`, kiểm tra `ETL.SYN_LOG` đã có ingest xong, xóa dữ liệu ngày cũ, chạy 2 transformation báo cáo, ghi log.

## 3. Quyết định kỹ thuật đã chốt
Xem `architecture/10-quyet-dinh-va-cau-hoi.md`, mục D-032 đến D-037.

## 4. Điểm chưa chốt (cần BA)
- Ý nghĩa mã `status = 3` (xong) và `-999` (chặn chạy lại) trong `ETL.SYN_LOG`. Hiện giữ theo job cũ.
- `so_luong` của bước ingest đếm toàn bảng STG, không lọc theo `PRD_ID`, vì bảng bị TRUNCATE mỗi lần chạy. Cần BA xác nhận.
- Chính sách TRUNCATE bảng STG của ingest (xem CR mục 6): chờ người duyệt xác nhận phương án A hoặc B.

## 5. Rủi ro
- Mật khẩu demo còn trong `README.md` và `docker-compose.yml`. Chưa đổi.
- WebSpoon đọc `jobs/`, không đọc `dte/`. Bản copy trong `jobs/repository/etl_pipeline/batch/fx-audit/` cần đồng bộ khi sửa job.
