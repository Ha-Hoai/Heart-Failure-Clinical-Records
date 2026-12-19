# 06. Đánh giá kết quả và mô hình

> Ví dụ đã điền: [06_MODEL_EVALUATION_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/06_MODEL_EVALUATION_TEMPLATE.md)

| Mục đích | Đánh giá hiệu năng, bất định và rủi ro lâm sàng. Phạm vi: đồng thuận phép đo, xét nghiệm chẩn đoán, hồi quy tuyến tính, logistic, sống còn; **không gồm học máy** |
|---|---|
| Chuẩn đầu ra | CLO4, CLO5 |
| Hạn | Nháp M3 (tuần 12); hoàn thiện M4 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Hiệu năng

**Chỉ số phù hợp** (ví dụ độ chệch và giới hạn đồng thuận; Se, Sp, PPV, NPV, AUC; RMSE, R²; tỷ số nguy cơ)

Do bài toán thuộc phân tích sống còn (*time-to-event*) có dữ liệu kiểm duyệt, mô hình chính RSF 4 biến (`serum_creatinine`, `ejection_fraction`, `age`, `high_blood_pressure`) được đánh giá bằng các chỉ số phân biệt toàn cục, chỉ số phụ thuộc thời gian và chỉ số cân bằng giải thích:

- Kiểm chứng chéo 5-Fold CV trên `Train_209`:
  - RSF (4 biến): `C-index Mean = 0,7195 ± 0,0672`, `C-index IPCW Mean = 0,7468 ± 0,0616`, tính giải thích `I = 0,6667`, chỉ số cân bằng `ICI = 0,4797`.
  - RSF (11 biến): `C-index Mean = 0,6705 ± 0,0665`, `C-index IPCW Mean = 0,7111 ± 0,0881` (`I = 0`, `ICI = 0`).
  - CPHR (11 biến): `C-index Mean = 0,6246 ± 0,0531`, `C-index IPCW Mean = 0,6510 ± 0,0624` (`I = 0`, `ICI = 0`).
- Đánh giá độc lập trên `Test_90` (RSF 4 biến):
  - `C-index (Test) = 0,7706` | `C-index IPCW (Test) = 0,7688`.
- Hiệu năng phụ thuộc thời gian trên `Test_90` (mốc 30–240 ngày, mốc chuẩn 138 ngày):
  - `AUC_D-ROC`: 0,7310 (30 ngày) → 0,8064 (60 ngày) → 0,8289 (90 ngày) → 0,8530 (138 ngày) → 0,8154 (180 ngày) → 0,9211 (240 ngày).
  - `Brier Score`: 0,1152 (30 ngày) → 0,1347 (60 ngày) → 0,1515 (90 ngày) → 0,1430 (138 ngày) → 0,1510 (180 ngày) → 0,0885 (240 ngày); sai số tích lũy tổng hợp `IBS = 0,1356`.
  - `Scaled Brier`: +0,0728 (30 ngày) → +0,1640 (60 ngày) → +0,2129 (90 ngày) → +0,3059 (138 ngày) → +0,3384 (180 ngày) → +0,6251 (240 ngày).
- Đối chứng tỷ số nguy cơ (`Hazard Ratio` — CPHR 11 biến):
  - `CPHR (11 biến)` đạt `C-index (Train) = 0,7080`, `C-index (Test) = 0,7914`, `C-index IPCW (Test) = 0,7809`, nhưng giảm mạnh xuống `0,6246` khi chạy `5-Fold CV`. Hướng tác động của 4 biến cốt lõi nhất quán về mặt lâm sàng: `high_blood_pressure` (`HR = 1,5554`), `serum_creatinine` (`HR = 1,3840`), `age` (`HR = 1,0403`), và `ejection_fraction` (`HR = 0,9636`).

**Bất định** (khoảng tin cậy 95% cho mỗi chỉ số, cách tính)

- Cách tính: Sử dụng phương pháp **Bootstrap không tham số với `B = 1.000` mẫu lặp hợp lệ** trên tập kiểm tra độc lập `Test_90` (n = 90) để ước lượng khoảng tin cậy 95% (`95% CI`).
- Kết quả khoảng tin cậy 95% (`RSF 4 biến`):
  - `C-index (Test)`: 0,7706 (95% CI: 0,6816 – 0,8548)
  - `C-index IPCW (Test)`: 0,7688 (95% CI: 0,6746 – 0,8593)
  - `AUC_D-ROC` (mốc 138 ngày): 0,8530 (95% CI: 0,7524 – 0,9381)
  - `Brier Score` (mốc 138 ngày): 0,1430 (95% CI: 0,1028 – 0,1887)
- **Kết luận:** Giới hạn dưới của `C-index` và `AUC_D-ROC` đều vượt xa ngưỡng ngẫu nhiên `0,50`, xác nhận năng lực phân biệt có ý nghĩa thống kê.

**Chẩn đoán giả định** (đồ thị, kiểm tra và kết luận)

- Phân phối & quan hệ phi tuyến: `RSF` là thuật toán phi tham số dựa trên tập hợp cây quyết định sống còn, không yêu cầu giả định phân phối chuẩn hay quan hệ tuyến tính giữa biến dự báo và log-hazard.
- Giả định tỷ lệ nguy cơ (Proportional Hazards — PH): `RSF` không phụ thuộc giả định PH như mô hình đối chứng `CPHR` (vốn cần kiểm tra bằng phần dư Schoenfeld).
- Kiểm tra quá khớp (*Overfitting*) và tính giải thích: `RSF (11 biến)` có dấu hiệu quá khớp nhẹ (`C-index Train = 0,8696` giảm xuống `Test = 0,7746` và `5-Fold CV = 0,6705`). Việc lọc còn 4 biến bằng `Permutation Importance` đã loại bỏ các biến đóng góp âm (`platelets`, `serum_sodium`, `anaemia`, `diabetes`, `sex`), nâng `C-index` trung bình trên `5-Fold CV` lên `0,7195`. Kết quả diễn giải `SurvSHAP(t)` và biểu đồ `PDP` tại ngày 138 cho thấy xu hướng tác động phù hợp sinh lý bệnh (nguy cơ tăng mạnh khi `serum_creatinine` > 1,8–2,0 mg/dL, `ejection_fraction` giảm thấp, `age` ≥ 65 tuổi và có tăng huyết áp).

---

## Rủi ro

### Hiệu chuẩn (với mô hình dự báo xác suất; nếu không có, ghi Không áp dụng và lý do)

- **Chỉ số hiệu chuẩn tại mốc chuẩn `138 ngày` trên `Test_90`:**
  - `Brier Score = 0,1430` (95% CI: `0,1028 – 0,1887`), `Scaled Brier = +0,3059`, và `IBS = 0,1356` (thấp hơn rõ rệt ngưỡng tham chiếu `0,25`).
  - **Đồ thị hiệu chỉnh (`bieu_do_calibration_138d.png`):** `Calibration Slope = 1,14`, `Calibration Intercept = 0,54`.
- **Kết luận:** Đường cong hiệu chỉnh bám sát đường lý tưởng `y = x` và `Scaled Brier > 0` tại mọi mốc thời gian, chứng tỏ xác suất sống còn/tử vong dự báo đáng tin cậy hơn mô hình nền, chỉ hơi đánh giá thấp nhẹ xác suất tử vong ở nhóm nguy cơ rất cao.

### Hệ quả của sai lầm (âm tính giả, dương tính giả hoặc sai số đo trong bối cảnh lâm sàng)

- **Âm tính giả (*False Negative* — bỏ sót ca nguy cơ cao):** Dự báo thấp hơn nguy cơ thực tế (đặc biệt ở phân nhóm `≥ 65` tuổi có `Brier = 0,1849`) có thể làm chậm trễ việc theo dõi sát, điều chỉnh phác đồ hoặc can thiệp tích cực, làm tăng nguy cơ tử vong ngoài dự kiến.
- **Dương tính giả (*False Positive* — cảnh báo quá mức):** Gây lo âu tâm lý cho người bệnh và gia đình, đồng thời có thể dẫn đến chỉ định xét nghiệm, nhập viện hoặc can thiệp không cần thiết, làm tăng chi phí điều trị.
- **Sai số đo và tác động tiền xử lý:** Giá trị `serum_creatinine` và `ejection_fraction` phụ thuộc vào sai số xét nghiệm/siêu âm tim tại thời điểm nhập viện; việc ghìm ngoại lai (`Winsorization P1–P99`) giúp ổn định mô hình nhưng cần bác sĩ đối chiếu hồ sơ gốc với các ca có chỉ số sinh học cực đoan.

### Giới hạn (phạm vi không được suy rộng)

1. **Cỡ mẫu và lực kiểm định chưa đồng đều:** Toàn bộ tập dữ liệu có `N = 299` bệnh nhân (`D = 96` biến cố tử vong). Kiểm định lực hậu kiểm (*Post-hoc Power*) đạt chuẩn `≥ 80%` ở 3 biến chính (`serum_creatinine > 1,45`: `99,9%`; `ejection_fraction < 40`: `93,09%`; `age ≥ 65`: `92,92%`), nhưng **`high_blood_pressure == 1` chỉ đạt `53,15%` (`HR = 1,5464`, thiếu lực kiểm định `< 80%`)**.
2. **Chênh lệch hiệu năng theo phân nhóm (*Fairness* tại mốc 138 ngày):**
   - *Giới tính:* Nữ (`n = 28`, 10 tử vong) đạt `C-index = 0,8408` (`Brier = 0,0985`), cao hơn Nam (`n = 62`, 19 tử vong) đạt `C-index = 0,7365` (`Brier = 0,1632`); chênh lệch `ΔC-index = 0,1043`, `ΔBrier = 0,0647`.
   - *Độ tuổi:* Nhóm `< 65` tuổi (`n = 58`, 14 tử vong) đạt `C-index = 0,7615` (`Brier = 0,1199`), cao hơn nhóm `≥ 65` tuổi (`n = 32`, 15 tử vong) đạt `C-index = 0,7017` (`Brier = 0,1849`); chênh lệch `ΔC-index = 0,0598`, `ΔBrier = 0,0650`.
3. **Phạm vi thời gian và quần thể:** Không suy rộng dự báo vượt quá cửa sổ theo dõi của tập dữ liệu (4–285 ngày; đánh giá thực nghiệm đến 240 ngày). Dữ liệu thu thập tại một trung tâm đơn lẻ và chưa được kiểm chứng ngoài (*external validation*) trên quần thể bệnh nhân đa trung tâm hoặc tại Việt Nam, nên chỉ dùng hỗ trợ tham khảo chứ không thay thế quyết định lâm sàng.

## Rủi ro

**Hiệu chuẩn** (với mô hình dự báo xác suất; nếu không có, ghi Không áp dụng và lý do)

- Chỉ số hiệu chuẩn tại mốc chuẩn `138 ngày` trên `Test_90`:
  - `Brier Score = 0,1430` (95% CI: `0,1028 – 0,1887`), `Scaled Brier = +0,3059`, và `IBS = 0,1356` (thấp hơn rõ rệt ngưỡng tham chiếu `0,25`).
  - Đồ thị hiệu chỉnh (`bieu_do_calibration_138d.png`): `Calibration Slope = 1,14`, `Calibration Intercept = 0,54`.
- Kết luận: Đường cong hiệu chỉnh bám sát đường lý tưởng `y = x` và `Scaled Brier > 0` tại mọi mốc thời gian, chứng tỏ xác suất sống còn/tử vong dự báo đáng tin cậy hơn mô hình nền, chỉ hơi đánh giá thấp nhẹ xác suất tử vong ở nhóm nguy cơ rất cao.

**Hệ quả của sai lầm** (âm tính giả, dương tính giả hoặc sai số đo trong bối cảnh lâm sàng)

- Âm tính giả (*False Negative* — bỏ sót ca nguy cơ cao): Dự báo thấp hơn nguy cơ thực tế (đặc biệt ở phân nhóm `≥ 65` tuổi có `Brier = 0,1849`) có thể làm chậm trễ việc theo dõi sát, điều chỉnh phác đồ hoặc can thiệp tích cực, làm tăng nguy cơ tử vong ngoài dự kiến.
- Dương tính giả (*False Positive* — cảnh báo quá mức): Gây lo âu tâm lý cho người bệnh và gia đình, đồng thời có thể dẫn đến chỉ định xét nghiệm, nhập viện hoặc can thiệp không cần thiết, làm tăng chi phí điều trị.
- Sai số đo và tác động tiền xử lý: Giá trị `serum_creatinine` và `ejection_fraction` phụ thuộc vào sai số xét nghiệm/siêu âm tim tại thời điểm nhập viện; việc ghìm ngoại lai (`Winsorization P1–P99`) giúp ổn định mô hình nhưng cần bác sĩ đối chiếu hồ sơ gốc với các ca có chỉ số sinh học cực đoan.

### Giới hạn (phạm vi không được suy rộng)

**Giới hạn** (phạm vi không được suy rộng)

1. Cỡ mẫu và lực kiểm định chưa đồng đều: Toàn bộ tập dữ liệu có `N = 299` bệnh nhân (`D = 96` biến cố tử vong). Kiểm định lực hậu kiểm (*Post-hoc Power*) đạt chuẩn `≥ 80%` ở 3 biến chính (`serum_creatinine > 1,45`: `99,9%`; `ejection_fraction < 40`: `93,09%`; `age ≥ 65`: `92,92%`), nhưng `high_blood_pressure == 1` chỉ đạt `53,15%` (`HR = 1,5464`, thiếu lực kiểm định `< 80%`).
2. Chênh lệch hiệu năng theo phân nhóm (Fairness tại mốc 138 ngày):
   - Giới tính: Nữ (`n = 28`, 10 tử vong) đạt `C-index = 0,8408` (`Brier = 0,0985`), cao hơn Nam (`n = 62`, 19 tử vong) đạt `C-index = 0,7365` (`Brier = 0,1632`); chênh lệch `ΔC-index = 0,1043`, `ΔBrier = 0,0647`.
   - Độ tuổi: Nhóm `< 65` tuổi (`n = 58`, 14 tử vong) đạt `C-index = 0,7615` (`Brier = 0,1199`), cao hơn nhóm `≥ 65` tuổi (`n = 32`, 15 tử vong) đạt `C-index = 0,7017` (`Brier = 0,1849`); chênh lệch `ΔC-index = 0,0598`, `ΔBrier = 0,0650`.
3. Phạm vi thời gian và quần thể: Không suy rộng dự báo vượt quá cửa sổ theo dõi của tập dữ liệu (4–285 ngày; đánh giá thực nghiệm đến 240 ngày). Dữ liệu thu thập tại một trung tâm đơn lẻ và chưa được kiểm chứng ngoài (*external validation*) trên quần thể bệnh nhân đa trung tâm hoặc tại Việt Nam, nên chỉ dùng hỗ trợ tham khảo chứ không thay thế quyết định lâm sàng.

## Tiêu chí đạt

- Mọi chỉ số chính có khoảng tin cậy hoặc nêu lý do không có.

## Lỗi thường gặp

- Chỉ báo p-value.
- Đánh giá mô hình trên chính dữ liệu khớp mà không nói rõ.
