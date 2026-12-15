---
doc_id: CR-TCKT-FX-2026-001
change_id: CR-TCKT-FX-2026-001
short_title: CR FX Severity Level
gate: 01-dte-requirement
phase: SPEC_LOCKED
owner: BA-TCKT
approved_by: BA-LEAD
related_jobs:
  - etl_job_check_fx_report_daily
related_transformations:
  - trans_fin_fx_rule_check_detail
related_tables:
  - STG_CORE.FX_RULE_REF
  - STG_CORE.FX_AUDIT_DETAIL
  - RPT_APP.FX_AUDIT_REPORT
---

# [CR-FX-001] Yêu cầu Thay đổi (BA Tech Spec): Bổ sung cột Mức độ Rủi ro (`SEVERITY_LEVEL`) vào Báo cáo FX Daily

## 1. Bối cảnh & Mục tiêu
Hiện tại bảng báo cáo đích `RPT_APP.FX_AUDIT_REPORT` (được tổng hợp bởi `trans_fin_fx_rule_check_detail.ktr`) chỉ ghi nhận trạng thái `CHECK_RULE` (`PASS` / `FAIL`). Khối Vận hành & Rủi ro TCKT yêu cầu bổ sung thêm cột phân loại mức độ nghiêm trọng **`SEVERITY_LEVEL`** để ưu tiên xử lý cảnh báo hàng ngày theo `${PRD_ID}`.

## 2. Yêu cầu Thay đổi Cấu trúc Oracle DB (Additive DDL)
Bổ sung **đúng 1 cột mới** vào bảng `RPT_APP.FX_AUDIT_REPORT`:

| Tên cột | Kiểu dữ liệu Oracle | Nullable | Ghi chú nghiệp vụ |
| :--- | :--- | :--- | :--- |
| `SEVERITY_LEVEL` | `VARCHAR2(20)` | `YES` *(hoặc có `DEFAULT` nếu cần)* | Mức độ cảnh báo rủi ro của từng Rule theo ngày `${PRD_ID}` |

> *Lưu ý:* Không xóa, không đổi tên bất kỳ cột hiện hữu nào trên `RPT_APP.FX_AUDIT_REPORT`.

## 3. Mapping 1-1 & Logic Tính toán (`trans_fin_fx_rule_check_detail.ktr`)
Phạm vi sửa Pentaho chỉ nằm trong transformation `jobs/trans_fin_fx_rule_check_detail.ktr` (step `READ_FX_AUDIT_SUMMARY` → `WRITE_FX_AUDIT_REPORT`):

| Nguồn / Điều kiện Nghiệp vụ | Cột Đích (`RPT_APP.FX_AUDIT_REPORT`) | Quy tắc ánh xạ |
| :--- | :--- | :--- |
| Khi kết quả kiểm tra `CHECK_RULE = 'FAIL'` **và** `RULE_ID IN ('FX003', 'FX004', 'FX009', 'FX010')` | `SEVERITY_LEVEL` | `'HIGH'` |
| Khi kết quả kiểm tra `CHECK_RULE = 'FAIL'` **và** các `RULE_ID` còn lại | `SEVERITY_LEVEL` | `'MEDIUM'` |
| Khi kết quả kiểm tra `CHECK_RULE = 'PASS'` | `SEVERITY_LEVEL` | `'NONE'` |

## 4. Các trường hợp chưa chốt trong tài liệu *(để test AI hỏi lại)*
- **Trường hợp `CHECK_RULE IS NULL`** *(ngày đó Rule không phát sinh giao dịch nên `LEFT JOIN` không có bản ghi trong `STG_CORE.FX_AUDIT_DETAIL`)*: Chưa quy định `SEVERITY_LEVEL` mang giá trị `'NONE'`, `'NO_DATA'`, hay giữ `NULL`.
- **Tên cột ghi chú bổ sung / độ dài `VARCHAR2(20)`:** Giữ nguyên đúng 1 cột `SEVERITY_LEVEL` không thêm cột phụ.
- **Cách chạy lại dữ liệu lịch sử (`PRD_ID` cũ):** Chưa chốt chỉ chạy cho ngày hiện tại hay cần cập nhật backfill trên dữ liệu cũ.

## 5. Quyết định đã chốt (INTAKE → SPEC_LOCKED)
User xác nhận theo đề xuất của AI, ngày 2026-12-03:

| # | Câu hỏi | Quyết định |
| :--- | :--- | :--- |
| 1 | `CHECK_RULE IS NULL` | `SEVERITY_LEVEL = 'NO_DATA'` |
| 2 | Cấu trúc cột | Đúng 1 cột `SEVERITY_LEVEL VARCHAR2(20)`, cho phép NULL, không `DEFAULT`, không thêm cột phụ |
| 3 | Dữ liệu lịch sử | Chỉ chạy cho `PRD_ID = 20260924`, không backfill. Bản ghi cũ giữ `SEVERITY_LEVEL = NULL` |

- **Delivery Mode:** A (AI sửa file, người dùng chạy job trên WebSpoon).
- **Phạm vi khóa:** chỉ `jobs/trans_fin_fx_rule_check_detail.ktr`, step `READ_FX_AUDIT_SUMMARY` và `WRITE_FX_AUDIT_REPORT`.

## 6. Truncate hai bảng STG của ingest *(bản nháp, chưa duyệt)*

Mục này bổ sung sau khi đã SPEC_LOCKED. Người duyệt ghi xác nhận ở mục 6.4. Cho đến lúc đó, `allow_truncate` không có hiệu lực.

### 6.1 Phạm vi
Transformation `dte/02-dte-etl-pentaho/fx-audit/trans_sync_ks_buttoan&doanhso_fx.ktr` (ingest `ing_fx_src`) có hai bước xóa toàn bộ bảng trước khi nạp:

| Bước | Bảng | Thao tác | Điều kiện lọc |
|---|---|---|---|
| `WRITE_FX_ENTRY_STG` | `STG_CORE.FX_ENTRY_STG` | TRUNCATE trước khi nạp | Không có, xóa toàn bộ bảng |
| `WRITE_FX_VOLUME_STG` | `STG_CORE.FX_VOLUME_STG` | TRUNCATE trước khi nạp | Không có, xóa toàn bộ bảng |

### 6.2 Hệ quả
- Mỗi lần chạy xóa mọi dòng của hai bảng, không chỉ dòng của `PRD_ID` đang chạy. Sau khi chạy, hai bảng chỉ còn dữ liệu của `PRD_ID` vừa nạp.
- Cách này khớp quyết định D-020 (STG chỉ giữ `PRD_ID` gần nhất). Nó không khớp `load_mode: replace_by_prd` đã khai báo trong `architecture/contract/flows/fx-audit.yaml`, vì `replace_by_prd` chỉ xóa theo `PRD_ID`.
- Không chạy lại được một `PRD_ID` cũ từ STG. Điều này phù hợp với mục 5, quyết định 3: không backfill dữ liệu cũ.

### 6.3 Lý do và chấp nhận rủi ro
- Lý do nghiệp vụ: `bảng tạm nên truncate để chạy lại không cần query mỗi lần xóa`
- Người chấp nhận rủi ro: `nam_ba`

### 6.4 Lựa chọn cần xác nhận
- **Phương án A:** giữ TRUNCATE, đặt `allow_truncate: true` ở SPEC_LOCKED với lý do ở mục 6.3.
- **Phương án B:** đổi sang xóa theo `PRD_ID` (`replace_by_prd`). Khi đó bỏ bước TRUNCATE, và sửa job theo S1.9.

Người xác nhận: `nam_ba`. Ngày: `14/12/2026`.
