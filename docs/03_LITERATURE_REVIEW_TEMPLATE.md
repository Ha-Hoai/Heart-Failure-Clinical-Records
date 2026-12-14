# 03. Tổng quan y văn

> Ví dụ đã điền: [03_LITERATURE_REVIEW_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/03_LITERATURE_REVIEW_TEMPLATE.md)

| Mục đích | Tổng hợp bằng chứng với trích dẫn đã kiểm chứng |
|---|---|
| Chuẩn đầu ra | CLO1, CLO7 |
| Hạn | M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Tìm kiếm

**Chiến lược tìm kiếm** (từ khoá, toán tử Boolean, cơ sở dữ liệu, ngày tìm):

- Cơ sở dữ liệu: PubMed, BMC, Frontiers, PeerJ Computer Science, Google Scholar, JACC.
- Từ khoá, toán tử Boolean: heart failure


**Công cụ AI đã dùng** (công cụ, mục đích; ghi vào prompts/)

- Các công cụ AI đã dùng: NotebookLM, Gemini, ChatGPT

**Cách kiểm chứng trích dẫn** (đối chiếu thủ công tác giả, năm, DOI, số liệu gốc)

-Cách kiểm chứng trích dẫn: link các bài báo

## Bằng chứng

**Ma trận bằng chứng** (bảng: Tác giả/Năm, Thiết kế, Cỡ mẫu, Phương pháp, Kết quả chính, Hạn chế, DOI)


| Moreno-Sánchez (2023)| Nghiên cứu hồi cứu (tập UCI HF), có xét kiểm duyệt | n = 299 | Pipeline SCI-XAI (CPHR, RSF, Survival GBM, Extra Survival Trees) | GBM* 4 biến đạt C-index Test = `0,711`, IPCW = `0,754`, AUC_D-ROC = `0,733`, ICI = `0,476`; RSF 8 biến đạt C-index Test = `0,675`, IPCW = `0,723`, ICI = `0,235`  | Chưa báo cáo Bootstrap 95% CI cho từng chỉ số trên tập Test và chưa kiểm định công bằng phân nhóm. | DOI:10.3389/fcvm.2023.1219586 |

| Özgür & Bekiroğlu (2025) | Phân tích sống còn hồi cứu + mô phỏng tăng PTFR | n = 299 | CPHR vs. RSF (R `randomForestSRC`), đánh giá PTFR  | Tập gốc (`PTFR = 45,6%`): RSF đạt C-index = `0,884`, AppErr = `0,103`; CPHR đạt C-index = `0,754`, AppErr = `0,188`  | Đánh giá trên toàn tập gốc/mô phỏng, chưa tinh gọn bộ biến tối thiểu và chưa phân tích XAI cục bộ. |  DOI:10.1186/s12872-025-05165-x  |

| Chicco & Jurman (2020) | Phân loại nhị phân (không xét kiểm duyệt sống còn) | n = 299 | Random Forest, Logistic Regression, SVM, XGBoost | Khẳng định 2 biến `serum_creatinine` và `ejection_fraction` đủ dự đoán tốt (Logistic Regression kèm biến thời gian đạt MCC = `+0,616`, ROC-AUC = `0,822`) | Xem `DEATH_EVENT` là bài toán phân loại nhị phân, bỏ qua thông tin kiểm duyệt phải . |  DOI:10.1186/s12911-020-1023-5   |

| Newaz et al. (2021) | Phân loại nhị phân có xử lý mất cân bằng lớp | n = 299 | Balanced Random Forest + Chi-square / RFE  | BRF + Chi2 đạt Accuracy = `76,25%`, Sensitivity = `80,21%`, MCC = `52,53%`, ROC = `77,33%` | Loại bỏ biến thời gian `time` khỏi mô hình phân tích . | DOI:10.1016/j.imu.2021.100772  |

| Qadri et al. (2024) | Phân loại nhị phân + SMOTE + Transfer Learning | n = 299 | RF + Transfer Learning + SMOTE (10-fold CV)  | Đạt Accuracy = `0,975`  | Áp dụng SMOTE cho bài toán phân loại nhị phân trên cỡ mẫu nhỏ, không mô hình hóa thời gian sống còn. |  DOI:10.7717/peerj-cs.1894  |

| Shamrat et al. (2025) | Phân loại nhị phân + tối ưu đa mục tiêu + XAI | n = 299 | MO-SEHM (NSGA-II + Stacked Ensemble) + LIME + PDP  | Đạt Accuracy = `94,87%` với 9/12 biến, minh họa PDP và LIME  | Chưa xử lý bài toán phân tích sống còn có kiểm duyệt. |  DOI:10.7717/peerj-cs.2682  |

| Hoang et al. (2026) | Cohort tiến cứu tại Việt Nam (tử vong nội viện AHF) | n = 572 | Logistic Regression, RF, XGBoost, LightGBM, CatBoost + SHAP vs. GWTG-HF  | RF đạt ROC-AUC = `0,846` (95% CI: `0,757–0,922`), Calibration slope = `1,087`, Brier = `0,101`, Scaled Brier = `-0,222`  | Cần hiệu chỉnh xác suất hậu kiểm (*recalibration*) và kiểm định đa trung tâm . |  DOI:10.3389/fcvm.2026.1927124  |


**Khoảng trống** 

- Nhiều nghiên cứu trên bộ dữ liệu 299 bệnh nhân suy tim (như Chicco & Jurman, Newaz et al., Qadri et al., Shamrat et al.) tiếp cận bài toán như phân loại nhị phân, loại bỏ biến thời gian time hoặc đưa time vào làm biến dự báo, gây sai lệch kiểm định do biến time có hệ số tương quan cao với biển DEATH-EVENT. Biến time  có dấu hiệu kiểm duyệt phải, đưa vào mô hình dễ gây sai lệch kết quả.
- Sử dụng ít biến hơn trong bài nhưng sử dụng cá biến có mối tương quan mạnh so với các bài báo sử dụng nhiều biến (  như trong nghiên cứu sống còn của Moreno-Sánchez (2023), mô hình RSF cần tới 8 biến )

## Tiêu chí đạt

- 100% trích dẫn đã mở nguồn gốc để kiểm tra.
- Các số liệu đều khớp với tính toán, không sử dụng AI để mô phỏng số
- Có DOI khi tài liệu có DOI.

## Lỗi thường gặp

- Chép trích dẫn do AI sinh ra.
- Trích số liệu từ tóm tắt mà không đọc bài.
- Ma số bằng AI mà không kiểm chứng
- Không chọn bộ dữ liệu cố định dẫn tới kết quả mỗi lần chạy khác nhau
