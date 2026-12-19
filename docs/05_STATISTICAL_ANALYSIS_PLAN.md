# 05. Kế hoạch phân tích thống kê (SAP)

> Ví dụ đã điền: [05_STATISTICAL_ANALYSIS_PLAN.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/05_STATISTICAL_ANALYSIS_PLAN.md)

| Mục đích | Định trước phân tích để tránh p-hacking |
|---|---|
| Chuẩn đầu ra | CLO3, CLO4, CLO5 |
| Hạn | M2 (tuần 8), **trước** phân tích chính thức; thay đổi ghi ở M3 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Biến và phương pháp

**Biến kết cục** (tên cột, kiểu, đơn vị)

- Cặp biến kết cục phân tích sống còn (time-to-event):
  - `time`: thời gian theo dõi đến khi xảy ra biến cố hoặc bị kiểm duyệt (kiểu số nguyên, đơn vị: ngày, dải giá trị 4–285 ngày).
  - `DEATH_EVENT`: trạng thái biến cố tử vong (kiểu nhị phân `0`/`1`: `0` = sống sót / kiểm duyệt, `1` = tử vong).


**Biến giải thích và gây nhiễu** (lý do chọn)

-Tập biến đầu vào đầy đủ (11 biến lâm sàng & cận lâm sàng) trên tổng số 299 bệnh nhân (96 biến cố tử vong), được chia phân tầng theo tỷ lệ 70/30 thành `Train_209` (142 sống sót / 67 tử vong) và `Test_90` (61 sống sót / 29 tử vong):
  - 6 biến liên tục: `age` (năm), `creatinine_phosphokinase` (mcg/L), `ejection_fraction` (%), `platelets` (platelets/mL), `serum_creatinine` (mg/dL), `serum_sodium` (mEq/L).
  - 5 biến nhị phân (`0`/`1`): `anaemia`, `diabetes`, `high_blood_pressure`, `sex`, `smoking`.
- Tập 4 biến cốt lõi cho mô hình chính (`RSF 4 biến`): `serum_creatinine`, `ejection_fraction`, `age`, và `high_blood_pressure`.
- Lý do chọn: Sử dụng `Permutation Importance` qua `5-Fold CV` trên tập `Train_209` để lọc các biến có đóng góp dương thực sự, loại bỏ biến nhiễu/âm tính nhằm tránh quá khớp trên cỡ mẫu nhỏ và tối ưu hóa sự cân bằng giữa hiệu năng với tính giải thích (`ICI`).

**Phương pháp chính** (kiểm định hoặc mô hình, cỡ hiệu ứng, khoảng tin cậy)

1. Mô tả & kiểm định đơn biến (trên `Train_209`):
   - Biến liên tục: trình bày Trung vị (IQR), so sánh hai nhóm sống/chết bằng kiểm định `Mann–Whitney U` (`α = 0,05`).
   - Biến phân loại: trình bày `n (%)`, so sánh bằng kiểm định `Chi-square` (`α = 0,05`).
2. Mô hình hóa sống còn đa biến:
   - Đối chứng mô hình bán tham số Cox Proportional Hazards Regression (`CPHR`, 11 biến) và mô hình học máy phi tham số Random Survival Forest (`RSF`, 11 biến và bản rút gọn 4 biến) bằng `5-Fold Cross-Validation` trên `Train_209`, sau đó đánh giá độc lập trên `Test_90`.
3. Thước đo hiệu năng, cỡ hiệu ứng & khoảng tin cậy:
   - Phân biệt toàn cục: `C-index` và `C-index IPCW` (kèm độ lệch chuẩn qua 5 fold).
   - Đánh giá phụ thuộc thời gian (tại các mốc 30, 60, 90, 138, 180, 240 ngày; lấy mốc `138 ngày` làm mốc chuẩn trung tâm): `AUC_D-ROC`, `Brier Score`, `Scaled Brier`, `Integrated Brier Score (IBS)`, và đường cong hiệu chỉnh (`Calibration Slope`, `Calibration Intercept`).
   - Cân bằng tính giải thích: Chỉ số giải thích `I` và `ICI`.
   - Độ bất định: Báo cáo khoảng tin cậy Bootstrap 95% (`B = 1.000` mẫu lặp) trên `Test_90`.
   - AI giải thích (XAI): `SurvSHAP(t)` (toàn cục và cục bộ cho ca nguy cơ cao/thấp) và `Partial Dependence Plot (PDP)` tại mốc `138 ngày`.

**Giả định và cách kiểm tra** (độc lập, phân phối, phương sai, tỷ lệ nguy cơ)

- Tính độc lập: Mỗi quan sát tương ứng một bệnh nhân độc lập; tách tập `Train_209` / `Test_90` phân tầng ngay từ đầu và tính mọi ngưỡng tiền xử lý (`Winsorization P1–P99`) chỉ trên `Train_209` để chống rò rỉ dữ liệu.
- Phân phối dữ liệu: Kiểm tra phân phối chuẩn bằng kiểm định `Shapiro–Wilk`; do các biến sinh học lệch phải, sử dụng kiểm định phi tham số `Mann–Whitney U` và báo cáo Trung vị (IQR).
- Giả định tỷ lệ nguy cơ (Proportional Hazards — PH): Kiểm tra trên mô hình đối chứng `CPHR` bằng phần dư `Schoenfeld` (`Schoenfeld residuals`). Mô hình chính `RSF` là phương pháp phi tham số nên không yêu cầu giả định PH hay quan hệ tuyến tính.

## Cỡ mẫu và dự phòng

**Cỡ mẫu và lực kiểm định** (alpha, lực, cỡ hiệu ứng và nguồn; hoặc độ rộng khoảng tin cậy mục tiêu)

- Cỡ mẫu và lực kiểm định (alpha, lực, cỡ hiệu ứng và nguồn; hoặc độ rộng khoảng tin cậy mục tiêu)
 +Sử dụng toàn bộ dữ liệu thứ cấp hiện có (`N = 299` bệnh nhân, tổng `D = 96` biến cố tử vong, tỷ lệ biến cố `32,1%`), chia thành `Train_209` (67 biến cố) và `Test_90` (29 biến cố).
 +Thiết lập mức ý nghĩa `α = 0,05` (hai phía) và lực kiểm định mục tiêu `1 − β ≥ 0,80` (`80%`).
 +Theo quy tắc `EPV ≥ 10` (số biến cố trên mỗi biến dự báo) trong phân tích sống còn, với `67` biến cố trên tập `Train_209`, mô hình rút gọn `RSF 4 biến` đạt `EPV = 16,75` (đạt chuẩn), khắc phục tình trạng `EPV = 6,09` khi đưa cả 11 biến.
 +Đánh giá độ chụm ước lượng trên `Test_90` qua độ rộng khoảng tin cậy **Bootstrap 95% (`B = 1.000`)** cho `C-index`, `C-index IPCW`, `AUC_D-ROC (138 ngày)` và `Brier Score (138 ngày)`.

**Phân tích thay thế và độ nhạy** (phương án khi vi phạm giả định)
- Xử lý ngoại lai cực trị: Áp dụng `Winsorization` tại phân vị `P1–P99` (ngưỡng tính trên `Train_209`, ghìm cho cả `Train_209` và `Test_90`) trên 6 biến liên tục để giảm nhiễu mà không loại bỏ ca bệnh.
- Vi phạm phân phối chuẩn: Dùng `Mann–Whitney U` thay cho `Independent t-test`.
- Vi phạm giả định tuyến tính / PH: Dùng mô hình phi tham số `RSF` làm mô hình chính thay cho `CPHR`.
- Phân tích độ nhạy & công bằng (`Fairness`): Kiểm chứng ổn định qua `5-Fold CV`, theo dõi xu hướng qua 6 mốc thời gian (`30–240` ngày), và đánh giá thiên kiến phân nhóm theo giới tính (`Nữ`/`Nam`) và độ tuổi (`< 65` / `≥ 65` tuổi) tại mốc `138 ngày`.


**Đa so sánh** (cách kiểm soát)

- Các kiểm định đơn biến trên 11 biến chỉ dùng cho mục đích mô tả đặc điểm nền, không dùng giá trị `p-value` đơn biến làm tiêu chí chọn biến nhằm tránh *p-hacking* và lạm phát sai lầm loại I.
- Quyết định chọn biến dựa trên `Permutation Importance` kết hợp `5-Fold CV` trên `Train_209`, sau đó kiểm chứng một lần trên tập `Test_90` độc lập.

## Thay đổi so với kế hoạch

**Thay đổi và lý do** (ngày, nội dung, lý do; không sửa đè kế hoạch cũ)
- 13/12/2026, chạy chuẩn hóa `Winsorization (P90)` và thóng nhất đầu vào Excel (`.xlsx`): chạy thử mô hình RSF
- 19/12/2026 ,Chuẩn hóa `Winsorization (P1–P99)` và thống nhất đầu vào Excel (`.xlsx`): Tính ngưỡng `P1–P99` hoàn toàn trên `Train_209` rồi áp dụng cho `Test_90` nhằm đảm bảo không rò rỉ dữ liệu và đồng bộ toàn bộ 4 bước thực nghiệm. Lý do: tạo điểm khác biệt so với các bài báo
- 19/12/2026 ,Chốt mô hình chính `RSF 4 biến` và mốc chuẩn `138 ngày`: Kết quả `5-Fold CV` cho thấy `RSF (4 biến)` đạt `C-index = 0,7195 ± 0,0672`, `C-index IPCW = 0,7468 ± 0,0616` và `ICI = 0,4797`, vượt trội so với `RSF (11 biến)` (`0,6705`) và `CPHR (11 biến)` (`0,6246`), đồng thời tránh quá khớp ở `RSF (11 biến)` (`Train = 0,8696` vs `Test = 0,7746`). Trên `Test_90`, mô hình đạt `C-index = 0,7706` (95% CI: `0,6816–0,8548`), `AUC_D-ROC = 0,8530` (95% CI: `0,7524–0,9381`), `Brier Score = 0,1430` (95% CI: `0,1028–0,1887`) tại mốc `138 ngày` và `IBS = 0,1356`.
- 19/12/2026 ,Bổ sung đánh giá lực kiểm định hậu kiểm (`Post-hoc Power`) và công bằng phân nhóm (`Fairness`) tại M3: Với `D = 96` biến cố, 3 biến đạt lực kiểm định `≥ 80%` (`serum_creatinine > 1,45`: `99,9%`; `ejection_fraction < 40`: `93,09%`; `age ≥ 65`: `92,92%`), riêng `high_blood_pressure == 1` đạt `53,15%` (`HR = 1,5464`, thiếu lực kiểm định). Đánh giá `Fairness` tại `138 ngày` ghi nhận chênh lệch `ΔC-index = 0,1043` giữa Nữ (`0,8408`) và Nam (`0,7365`), và `ΔBrier = 0,0650` giữa nhóm `< 65` tuổi (`0,1199`) và `≥ 65` tuổi (`0,1849`), được ghi nhận vào phần Hạn chế của báo cáo.

## Tiêu chí đạt

- Phương pháp khớp thiết kế và kiểu dữ liệu.
- Thay đổi sau M2 được ghi riêng.

## Lỗi thường gặp

- Chọn kiểm định sau khi xem p-value.
- Tính lực kiểm định hậu nghiệm từ chính kết quả.
