---
doc_id: DES-CR-TCKT-FX-2026-001
change_id: CR-TCKT-FX-2026-001
short_title: Thiết kế CR FX Audit (BẢN NHÁP)
gate: 03-dte-design
phase: DRAFT
owner: SA-TCKT
approved_by: TBD
status: draft cho BA review
---

# Thiết kế: CR-TCKT-FX-2026-001 (BẢN NHÁP)

Written for: BA và GVHD đọc để duyệt. Chưa được duyệt.

## 1. Cấu trúc file
| File | Vai trò | Vị trí |
|---|---|---|
| `fx-audit/ingest/ing_fx_src.kjb` | Job ingest | dte/02 |
| `fx-audit/ingest/trans_sync_ks_buttoan&doanhso_fx.ktr` | Nạp STG | dte/02 |
| `fx-audit/report/rpt_fx_audit.kjb` | Job report | dte/02 |
| `fx-audit/report/trans_fx_rule_check_detail.ktr` | Ghi FX_AUDIT_DETAIL | dte/02 |
| `fx-audit/report/trans_fin_fx_rule_check_detail.ktr` | Ghi FX_AUDIT_REPORT, thêm SEVERITY_LEVEL | dte/02 |
| `fx-audit/report/trans_build_mail_body_fx_rule_check_report.ktr` | Nội dung mail | dte/02 |

## 2. Cột SEVERITY_LEVEL
Logic theo CR mục 3, bổ sung trường hợp `CHECK_RULE IS NULL`:
- `NULL` → `NO_DATA`
- `FAIL` và RULE_ID thuộc FX003, FX004, FX009, FX010 → `HIGH`
- `FAIL` còn lại → `MEDIUM`
- `PASS` → `NONE`

## 3. Bảng ghi log
`ETL.SYN_LOG(TABLE_NAME, STATUS, SYN_DATE, ETL_DATE, TRANSACTION_DATE, SOURCE_SYSTEM, SO_LUONG)`, tạo bởi `ddl/AMT-CR-FX-001-etl-log/01_create_etl_log.sql`.

## 4. Quyền
User ETL cần SELECT trên `STG_CORE.FX_ENTRY_STG`, `STG_CORE.FX_VOLUME_STG`, `RPT_APP.FX_AUDIT_REPORT`, cấp bởi `ddl/AMT-CR-FX-001-etl-log/02_grant_etl_read.sql`. Đã kiểm tra ngày 2026-12-16.

## 5. Kiểm chứng đã làm
- `mb_lint_artifact`: 0 lỗi trên cả hai job và các transformation.
- Chạy WebSpoon ngày 2026-12-16 với PRD_ID 20260924: `FX_ENTRY_STG` 8 dòng, `FX_VOLUME_STG` 7 dòng, `FX_AUDIT_REPORT` 18 dòng; `ETL.SYN_LOG` khớp.
- Checker `architecture/checks/run.mjs`: 0 chặn.

## 6. Điểm chưa thiết kế xong
- Cảnh báo `MB-GUI-001` và `MB-GUI-004` trên `trans_fx_rule_check_detail.ktr` (specify_fields và default PRD_ID). Chưa sửa.
- Mã `status` trong `ETL.SYN_LOG` chưa có định nghĩa BA.
