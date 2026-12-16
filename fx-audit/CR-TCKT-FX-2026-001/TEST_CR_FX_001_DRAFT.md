---
doc_id: TEST-CR-TCKT-FX-2026-001
change_id: CR-TCKT-FX-2026-001
short_title: Kiểm thử CR FX Audit (BẢN NHÁP)
gate: 05-dte-test-manual
phase: DRAFT
owner: QA-LEAD
approved_by: TBD
status: draft cho BA review
---

# Kiểm thử: CR-TCKT-FX-2026-001 (BẢN NHÁP)

Written for: QA và BA đọc để duyệt. Chưa được duyệt.

## 1. Kiểm thử đã thực hiện (2026-12-16)
| # | Hạng mục | Cách kiểm | Kết quả |
|---|---|---|---|
| T1 | Lint job và transformation | `mb_lint_artifact` | 0 lỗi |
| T2 | Semantic diff so với snapshot | `mb_semantic_diff` | Chỉ thay đổi trong scope |
| T3 | Quyền ETL đọc 3 bảng | `dba_tab_privs` | 3 dòng SELECT |
| T4 | Chạy ingest `ing_fx_src`, PRD_ID 20260924 | WebSpoon | Thành công |
| T5 | Số dòng STG sau ingest | SELECT chỉ đọc | FX_ENTRY_STG 8, FX_VOLUME_STG 7 |
| T6 | Log ingest | SELECT `ETL.SYN_LOG` | 2 dòng, so_luong khớp T5 |
| T7 | Chạy report `rpt_fx_audit`, PRD_ID 20260924 | WebSpoon | Thành công, check ingest log đi tiếp |
| T8 | Số dòng báo cáo | SELECT chỉ đọc | FX_AUDIT_REPORT 18 dòng |
| T9 | Log report | SELECT `ETL.SYN_LOG` | 1 dòng, so_luong = 18, khớp T8 |
| T10 | Checker kiến trúc | `run.mjs --all` | 0 chặn |
| T11 | Unit test checker | `node --test` | 81/81 |

## 2. Chưa kiểm thử
- Cột `SEVERITY_LEVEL`: chưa đối chiếu giá trị HIGH, MEDIUM, NONE, NO_DATA với dữ liệu mẫu. Cần QA chuẩn bị dữ liệu.
- Nhánh lỗi: check ingest log chặn khi thiếu dòng, và mail lỗi gửi đi. Chưa kiểm thử bằng dữ liệu thiếu.
- Chạy lại cùng một PRD_ID: chưa kiểm thử.
- Mail thật: không kiểm thử, vì môi trường giả lập (D-036).

## 3. Tiêu chí chấp nhận (đề xuất, chờ QA duyệt)
- T5 và T8 khớp với số dòng đầu ra mong đợi do BA cung cấp.
- Nhánh lỗi ở mục 2 phải gửi mail lỗi và không ghi báo cáo.
