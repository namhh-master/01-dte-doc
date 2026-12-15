---
doc_id: BRD-TCKT-FX-2026-01
change_id: BRD-TCKT-FX-2026-01
short_title: FX Daily
gate: 01-dte-requirement
phase: SPEC_LOCKED
owner: BA-TCKT
approved_by: BA-LEAD
related_jobs:
  - etl_job_check_fx_report_daily
related_transformations:
  - trans_sync_ks_buttoan&doanhso_fx
  - trans_fx_rule_check_detail
  - trans_fin_fx_rule_check_detail
  - trans_build_mail_body_fx_rule_check_report
related_tables:
  - SRC_RAW.ACCT_ENTRY_LOG
  - SRC_RAW.FX_DEAL_MAIN
  - SRC_RAW.FX_SPOT_DEAL
  - SRC_RAW.FX_FWD_DEAL
  - SRC_RAW.FX_SWAP_DEAL
  - SRC_RAW.CURRENCY_PAIR_REF
  - SRC_RAW.EXCHANGE_RATE_BAND
  - AGG_DATA.DAILY_EXCHANGE_RATE
  - AGG_DATA.FX_VOLUME_SUMMARY
  - AGG_DATA.FX_BAL_SUMMARY
  - STG_CORE.FX_ENTRY_STG
  - STG_CORE.FX_VOLUME_STG
  - STG_CORE.FX_AUDIT_DETAIL
  - STG_CORE.FX_RULE_REF
  - RPT_APP.FX_AUDIT_REPORT
  - RPT_APP.DIM_CALENDAR
  - RPT_APP.JOB_RUN_LOG
  - STG_CORE.SRC_SYNC_LOG
---

# [01-DTE-REQUIREMENT] Tài liệu Yêu cầu Nghiệp vụ (BRD): Kiểm soát Bút toán & Doanh số Giao dịch Ngoại hối (FX Daily Rule Check)

## 1. Mục tiêu Nghiệp vụ
Hệ thống Engine Tài chính Kế toán (Engine TCKT) thực hiện kiểm soát tự động hàng ngày đối với toàn bộ bút toán hạch toán và doanh số giao dịch Ngoại hối (FX Spot, FX Forward, FX Swap) theo ngày dữ liệu `${PRD_ID}` (`YYYYMMDD`).

Luồng xử lý phải:
1. Chỉ chạy vào **ngày làm việc** (`RPT_APP.DIM_CALENDAR.IS_WORKING_DAY = 1`) sau khi nguồn `SRC_RAW` và `AGG_DATA` đã đồng bộ xong (`STG_CORE.SRC_SYNC_LOG`).
2. Tổng hợp dữ liệu bút toán hạch toán vào `STG_CORE.FX_ENTRY_STG` và dữ liệu doanh số giao dịch vào `STG_CORE.FX_VOLUME_STG`.
3. Đánh giá **11 nhóm quy tắc kiểm soát nghiệp vụ** (`SPOT`, `FX003`, `FX004`, `FX007`, `FX008`, `FX009`, `FX010`, `FX011`, `FX012`, `FX013`, `FX016`), lưu chi tiết từng giao dịch PASS/FAIL vào `STG_CORE.FX_AUDIT_DETAIL`.
4. Tổng hợp kết quả theo từng mã Rule trong danh mục chuẩn `STG_CORE.FX_RULE_REF` vào bảng báo cáo đích `RPT_APP.FX_AUDIT_REPORT`, ghi log vận hành vào `RPT_APP.JOB_RUN_LOG` và gửi email báo cáo HTML (`fx_report_email_preview.html`) tới bộ phận vận hành (`ops-report@demo.local`).

---

## 2. Danh mục 11 Quy tắc Kiểm soát Nghiệp vụ (FX Audit Rules)

| Mã Rule | Nhóm Kiểm soát | Bảng Nguồn Kiểm tra | Điều kiện Phát hiện Vi phạm (`RULE_CHECK = 'FAIL'`) |
| :--- | :--- | :--- | :--- |
| **`SP002`..`SP013` (SPOT)** | Kiểm soát bút toán SPOT | `STG_CORE.FX_ENTRY_STG` | Kiểm tra chênh lệch giữa tổng hạch toán ngoại tệ `SUM(FCY_AMT)` và giá trị hợp đồng `BUY_AMT` / `SELL_AMT` theo từng `DEAL_ID` và mã định khoản `SP002`..`SP013`. |
| **`FX003`** | Kiểm soát hạn mức giao dịch lớn | `STG_CORE.FX_VOLUME_STG` | Quy đổi VND `FCY_AMT * MID_RATE > 100,000,000,000` (100 tỷ VND). |
| **`FX004`** | Kiểm soát biên độ tỷ giá Spot USD/VND | `STG_CORE.FX_VOLUME_STG` | Giao dịch `USD/VND` hoặc `VND/USD` có `SPOT_EXCHANGE_RATE` vượt ngoài biên độ `[MIN_RATE, MAX_RATE]`. |
| **`FX007`** | Kiểm soát chênh lệch tỷ giá mua/bán nội bộ | `STG_CORE.FX_VOLUME_STG` | Giao dịch có tỷ giá thực hiện lệch quá ngưỡng cho phép so với tỷ giá niêm yết `BUY_RATE` / `SELL_RATE`. |
| **`FX008`** | Kiểm soát kỳ hạn giao dịch Forward/Swap | `STG_CORE.FX_VOLUME_STG` | Kiểm tra kỳ hạn và tỷ giá kỳ hạn `FWD_EXCHANGE_RATE` đối với giao dịch `FWD` / `SWAP`. |
| **`FX009`** | Kiểm soát biên độ tỷ giá cặp USD/VND ngược | `STG_CORE.FX_VOLUME_STG` | Cặp tiền `USD/VND`, `VND/USD` có `SPOT_EXCHANGE_RATE > MIN_RATE` hoặc `< MAX_RATE` theo quy ước biên độ trần/sàn. |
| **`FX010`** | Kiểm soát tỷ giá cặp tiền có VND | `STG_CORE.FX_VOLUME_STG` | Cặp tiền chứa `VND` có `SPOT_EXCHANGE_RATE > SELL_RATE` hoặc `SPOT_EXCHANGE_RATE < BUY_RATE`. |
| **`FX011`** | Kiểm soát chéo giao dịch đối ứng cùng cặp tiền | `STG_CORE.FX_VOLUME_STG` | Phát hiện các giao dịch cùng cặp tiền/tỷ giá bất thường khi đối chiếu chéo trong ngày. |
| **`FX012`** | Kiểm soát ngày giá trị và ngày đáo hạn | `STG_CORE.FX_VOLUME_STG` | `MATURITY_DATE IS NOT NULL` và `VALUE_DATE > MATURITY_DATE` (ngày giá trị lớn hơn ngày đáo hạn). |
| **`FX013`** | Kiểm soát thiếu ngày đáo hạn phái sinh | `STG_CORE.FX_VOLUME_STG` | Giao dịch `DEAL_TYPE IN ('FWD', 'SWAP')` nhưng `MATURITY_DATE IS NULL`. |
| **`FX016`** | Kiểm soát độ trễ ngày giá trị giao dịch SPOT | `STG_CORE.FX_VOLUME_STG` | Giao dịch `DEAL_TYPE = 'SPOT'` nhưng `VALUE_DATE - TRADE_DATE > 2` (quá T+2). |
