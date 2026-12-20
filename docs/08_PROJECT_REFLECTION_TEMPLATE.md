# 08. Tổng kết và bài học

> Ví dụ đã điền: [08_PROJECT_REFLECTION_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/08_PROJECT_REFLECTION_TEMPLATE.md)

| Mục đích | Nhìn lại quá trình |
|---|---|
| Chuẩn đầu ra | CLO6, CLO7 |
| Hạn | M4 (tuần 15) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Phản tư

**Khó khăn và cách vượt qua** (ví dụ cụ thể)

- Chọn ngưỡng xử lý ngoại lai làm lệch công bằng phân nhóm: Khi chạy bộ cũ với ngưỡng cắt đuôi trên quá chặt (`P90 / 1,5 × IQR`), mô hình RSF 4 biến đạt `C-index Test = 0,7574` nhưng hiệu năng trên nhóm bệnh nhân `≥ 65` tuổi bị tụt xuống `0,6733` và nhóm nam giới chỉ đạt `0,7089` do mất thông tin ở các ca bệnh nặng có chỉ số sinh học cao.  
  → Cách vượt qua: `Chuyển sang Winsorization mức P1–P99` (tính ngưỡng hoàn toàn trên `Train_209` để chống rò rỉ dữ liệu). Nhờ giữ lại dải phân tầng rủi ro thực tế, `C-index Test` tăng lên `0,7706`, `AUC_D-ROC (138d)` tăng lên `0,8530`, đồng thời kéo `C-index` nhóm `≥ 65` tuổi lên `0,7017` và giảm chênh lệch công bằng giữa các nhóm.
- Tỷ lệ theo dõi thấp và thưa dữ liệu ở cuối kỳ: Tập dữ liệu gốc có `PTFR = 45,6%` (dưới ngưỡng khuyến nghị `60%`), tập `Train_209` chỉ theo dõi tối đa đến ngày 270 còn `Test_90` đến ngày 285. Nếu đánh giá sát ngày cuối cùng, số ca còn theo dõi quá ít khiến trọng số kiểm duyệt `IPCW` phình to và sai số hiệu chỉnh dao động mạnh.  
  → Cách vượt qua: Dùng thước đo `C-index IPCW` để khử sai lệch kiểm duyệt, giới hạn lưới đánh giá trong vùng dữ liệu dày (`30–240` ngày, chọn mốc trung tâm `138` ngày) và bổ sung `Bootstrap 95% CI (B = 1.000)` để lượng hóa độ bất định.
- Nhiễu từ biến thừa trên cỡ mẫu nhỏ (`n = 299`): Khi giữ đủ 11 biến, `RSF` đạt `C-index (5-Fold CV)` chỉ `0,6705` do các biến như `platelets` (`-0,0203`) và `serum_sodium` (`-0,0087`) có `Permutation Importance` âm.  
  → Cách vượt qua:  Kết hợp `Permutation Importance` trên `5-Fold CV` và chỉ số `ICI` để tinh gọn xuống 4 biến cốt lõi (`serum_creatinine`, `ejection_fraction`, `age`, `high_blood_pressure`), giúp `C-index CV` tăng lên `0,7195` và `ICI` đạt `0,4797`.


**Quyết định sẽ làm khác** (và lý do)

- Thiết lập ngưỡng `P1–P99` và kiểm định công bằng ngay từ đầu: Thay vì thử nghiệm ngưỡng `P90` theo tài liệu tham khảo trước rồi mới chạy phân tích độ nhạy sang `P1–P99`, nên đặt kiểm tra phân phối ngoại lai hai đầu và kiểm định `Fairness` theo phân nhóm thành bước bắt buộc ngay trong khâu EDA của `Train_209` để tiết kiệm thời gian chạy lại toàn bộ chuỗi đánh giá.
- Xem xét thận trọng hơn biến `high_blood_pressure` trong mô hình tinh gọn* Dù `high_blood_pressure` xếp thứ 4 theo `Permutation Importance` (`0,0083`) và giúp `ICI` đạt đỉnh, kiểm định hậu kiểm cho thấy biến này chỉ đạt `Post-hoc Power = 53,15%` (dưới ngưỡng `80%`) với `p = 0,518` ở kiểm định đơn biến. Nếu thực hiện lại với cỡ mẫu lớn hơn, cần kiểm chứng thêm tính ổn định của biến này so với mô hình 3 biến trụ cột (`serum_creatinine`, `ejection_fraction`, `age`).
- Tích hợp đánh giá độ hiệu chỉnh (`Calibration`) song song với `5-Fold CV`: Dự án đã tránh được bẫy lệch xác suất do không dùng `SMOTE` (giữ `Scaled Brier` dương ở 6/6 mốc thời gian), nhưng việc đo `Brier` và `Calibration` mới thực hiện tập trung ở bước đánh giá cuối trên `Test_90`

**Hướng phát triển** (dữ liệu, phân tích, ứng dụng)

- Dữ liệu: Thu thập và kiểm định chéo trên tập dữ liệu đoàn hệ đa trung tâm ngoài mẫu (*external validation*), đặc biệt là dữ liệu bệnh nhân suy tim tại Việt Nam để khắc phục sai lệch quần thể của tập Faisalabad (Pakistan), đồng thời kéo dài thời gian theo dõi để nâng `PTFR ≥ 60%` và tăng cỡ mẫu cho phân nhóm nữ giới và người cao tuổi.
- Phân tích: Thử nghiệm hiệu chỉnh lại xác suất (*recalibration*) riêng cho nhóm bệnh nhân `≥ 65` tuổi và nam giới nhằm thu hẹp thêm `ΔC-index` và `ΔBrier`; đồng thời mở rộng đối chứng với các thuật toán sống còn phi tuyến khác (như `Survival GBM`, `DeepSurv`) trên cùng bộ thước đo `IPCW`, `IBS` và `SurvSHAP(t)`.
- Ứng dụng: Đóng gói mô hình RSF 4 biến thành giao diện hỗ trợ quyết định lâm sàng gọn nhẹ (CDSS), chỉ yêu cầu 4 chỉ số dễ thu thập tại giường bệnh để xuất đường cong sống còn cá thể hóa và biểu đồ `SurvSHAP(t)` giải thích nguyên nhân, kèm cảnh báo yêu cầu bác sĩ giám sát trực tiếp đối với nhóm `≥ 65` tuổi.


## Tiêu chí đạt

- Nêu ít nhất một sai lầm thật và cách sửa.

## Lỗi thường gặp

- Viết chung chung.
