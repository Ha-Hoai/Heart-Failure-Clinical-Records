# 07. Đánh giá đạo đức

> Ví dụ đã điền: [07_ETHICAL_REVIEW_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/07_ETHICAL_REVIEW_TEMPLATE.md)

| Mục đích | Sàng lọc sớm quyền dùng dữ liệu, rồi đánh giá đầy đủ |
|---|---|
| Chuẩn đầu ra | CLO7 |
| Hạn | Phần A: M2; phần B: M4 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Phần A. Sàng lọc

**Có dữ liệu về người không** (loại dữ liệu)

- Có: Dự án sử dụng dữ liệu bệnh án điện tử hồi cứu đã ẩn danh của **299 bệnh nhân suy tim** (194 nam, 105 nữ; tuổi 40–95; rối loạn chức năng tâm thu thất trái, phân độ suy tim NYHA III–IV).
- Dữ liệu được thu thập từ tháng 4–12/2015 tại Viện Tim mạch Faisalabad và Bệnh viện Đại học Allied (Faisalabad, Pakistan), gồm 11 biến lâm sàng/cận lâm sàng, thời gian theo dõi (`time`: 4–285 ngày) và trạng thái tử vong (`DEATH_EVENT`: 96 ca tử vong, 203 ca sống/kiểm duyệt).

**Quyền sử dụng và chấp thuận** (giấy phép, hội đồng đạo đức, chấp thuận tham gia)

- Giấy phép: Bộ dữ liệu *Heart Failure Clinical Records* (Ahmad et al., 2017; UCI Machine Learning Repository, DOI: `10.24432/C5Z89R` / PLOS Figshare) được phát hành công khai theo giấy phép **CC BY 4.0**, cho phép sử dụng và phân tích lại khi trích dẫn nguồn gốc.
- Hội đồng đạo đức & Chấp thuận: Nghiên cứu gốc đã được Hội đồng Đánh giá Đạo đức (IRB) của Đại học Government College University (Faisalabad, Pakistan) phê duyệt và tuân thủ Tuyên ngôn Helsinki. Dự án hiện tại chỉ phân tích thứ cấp trên dữ liệu công khai, không thu thập mẫu mới hay can thiệp trên người bệnh.
  
**Nguy cơ định danh** (biến có thể tái định danh và cách xử lý)

- Định danh trực tiếp: Đã được loại bỏ hoàn toàn ở bộ dữ liệu gốc (không có họ tên, mã hồ sơ, địa chỉ, ngày nhập viện).
- Biến bán định danh (*Quasi-identifiers*): Còn lại tuổi (`age`: 40–95) và giới tính (`sex`: 0/1) đi kèm một số giá trị xét nghiệm cực trị (ví dụ `creatinine_phosphokinase` tới `7.861 mcg/L`, `serum_creatinine` `9,40 mg/dL`, `platelets` `850.000`).
- Cách xử lý: Sau khi chia phân tầng 70/30 (`Train_209` / `Test_90`), toàn bộ 6 biến liên tục được áp dụng Winsorization mức P1–P99 (ngưỡng tính trên `Train_209`, áp dụng cho cả `Train_209` và `Test_90`) để ghìm các giá trị cực đoan, đồng thời chỉ báo cáo kết quả ở mức thống kê tổng hợp.


## Phần B. Đánh giá đầy đủ

**Riêng tư và bảo mật** (biện pháp đã thực hiện theo quy định áp dụng)

- Tuân thủ nguyên tắc ẩn danh dữ liệu y tế (loại bỏ PII/PHI theo hướng dẫn HIPAA/GDPR của học phần).
- Áp dụng nguyên tắc tối thiểu hóa dữ liệu: mô hình chính RSF 4 biến chỉ dùng `serum_creatinine`, `ejection_fraction`, `age` và `high_blood_pressure`; biến `sex` được loại khỏi đầu vào dự báo và chỉ dùng cho bước kiểm định công bằng hậu kiểm.
- Toàn bộ quá trình huấn luyện và đánh giá chạy cục bộ trên dữ liệu mở, không ghép nối với bất kỳ cơ sở dữ liệu nhận dạng bên ngoài nào.

**Công bằng và sai lệch** (kết quả theo phân nhóm, giới hạn cỡ mẫu phân nhóm)
- Mất cân bằng nền:*Tập dữ liệu gốc có tỷ lệ nam (`194 ca`, `64,88%`) cao hơn nữ (`105 ca`, `35,12%`).
- Kết quả kiểm định công bằng (*Fairness*) trên `Test_90` tại mốc 138 ngày:

| Tiêu chí | Phân nhóm | Số ca (`n`) | Tử vong | `C-index` | `Brier (138d)` | `ΔC-index` | `ΔBrier` |
| Giới tính | Nữ (`sex = 0`) | 28 | 10 | 0,8408 | 0,0985 | 0,1043 | 0,0647 |
| Giới tính | Nam (`sex = 1`) | 62 | 19 | 0,7365 | 0,1632 | 0,1043 | 0,0647 |
| Độ tuổi | `< 65` tuổi | 58 | 14 | 0,7615 | 0,1199 | 0,0598 | 0,0650 |
| Độ tuổi | `≥ 65` tuổi | 32 | 15 | 0,7017 | 0,1849 | 0,0598 | 0,0650 |


**An toàn khi triển khai** (vai trò hỗ trợ, giám sát của người chuyên môn)

- Kích thước mẫu trên tập kiểm tra theo từng phân nhóm còn nhỏ (`n = 28` ở nữ, `n = 32` ở nhóm `≥ 65` tuổi) nên ước lượng dễ biến động. Dữ liệu thu thập tại một trung tâm ở Pakistan nên có rủi ro sai lệch phân bố (*domain shift*) khi chuyển sang quần thể bệnh nhân khác.

- Mô hình RSF 4 biến cùng kết quả giải thích `SurvSHAP(t)` và `PDP` chỉ đóng vai trò công cụ hỗ trợ quyết định lâm sàng (CDSS) giúp tham khảo phân tầng nguy cơ, không thay thế chẩn đoán hoặc chỉ định điều trị của bác sĩ.
- Mọi dự báo phải được bác sĩ đối chiếu trực tiếp với hồ sơ bệnh án (*Human-in-the-loop*), đặc biệt thận trọng hơn ở nhóm bệnh nhân nam giới và người ≥ 65 tuổi do sai số dự báo tại hai nhóm này cao hơn mức chung.

## Tiêu chí đạt

- Phần A hoàn thành trước khi phân tích dữ liệu về người.

## Lỗi thường gặp

- Cho rằng bỏ tên là đã ẩn danh.
- Kết luận công bằng từ phân nhóm quá nhỏ.
