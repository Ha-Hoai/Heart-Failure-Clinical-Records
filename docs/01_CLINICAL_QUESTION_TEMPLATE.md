# 01. Câu hỏi lâm sàng



## Bối cảnh

**Bối cảnh** 

Suy tim là tình trạng cơ tim bị cứng lại hoặc bị yếu đi, khiến lượng máu mà tim co bóp đi nuôi cơ thể giảm đi đáng
kể, gây nguy hiểm tới tính mạng, suy yếu sức khỏe và nguy cơ không thể sinh hoạt bình thường của người bệnh. Đây là căn bệnh
thường đòi hỏi có một khoảng thời gian theo dõi tương đối dài, và có một số dấu hiệu lâm sàng có thể giúp tiên lượng sớm tình
trạng sống, chết của bệnh nhân suy tim

**Các bên liên quan** 

Bệnh nhân, bác sĩ, người nhà bệnh nhân

## Câu hỏi

**Quần thể** 

Bệnh nhân suy tim trong bộ dữ liệu Heart Failure Clinical Records, gồm 299 bệnh nhân. Lựa chọn các bản ghi có thông tin về thời gian theo dõi, tình trạng tử vong và các biến phục vụ phân tích. Các bản ghi thiếu thông tin kết cục hoặc có thời gian theo dõi không hợp lệ cần được kiểm tra và xử lý theo quy trình nghiên cứu.

**Can thiệp hoặc phơi nhiễm**

Nghiên cứu không thực hiện can thiệp điều trị. Các yếu tố dự báo gồm 11 đặc điểm lâm sàng và nhân khẩu học có trong dữ liệu, như tuổi, tình trạng thiếu máu, phân suất tống máu, creatinine huyết thanh và natri huyết thanh. Đồng thời, đánh giá bộ 4 biến được lựa chọn trong mô hình rút gọn của bạn.

**So sánh** 

So sánh Random Survival Forest với mô hình Cox Proportional Hazards trên cùng dữ liệu đánh giá. Đồng thời, so sánh mô hình sử dụng 11 biến với mô hình sử dụng 4 biến để đánh giá ảnh hưởng của việc lựa chọn đặc trưng.

**Kết cục** 

Tử vong trong thời gian theo dõi, được biểu diễn bằng hai biến DEATH_EVENT và time. Trong đó, DEATH_EVENT = 1 là ghi nhận tử vong, DEATH_EVENT = 0 là kiểm duyệt phải. Biến time được tính bằng ngày, thể hiện thời gian đến tử vong hoặc thời điểm kết thúc theo dõi. Hiệu suất dự báo được đánh giá bằng Harrell’s C-index và IPCW C-index.

**Câu hỏi nghiên cứu** 

Ở bệnh nhân suy tim trong bộ dữ liệu Heart Failure Clinical Records, mô hình Random Survival Forest có khả năng phân biệt nguy cơ tử vong tốt hơn mô hình Cox Proportional Hazards hay không khi xét đến thời gian theo dõi và dữ liệu kiểm duyệt?

## Giả thuyết và tác động

**Giả thuyết H0 và Ha** 

H₀: Khả năng phân biệt nguy cơ tử vong của hai mô hình không khác nhau trên tập kiểm tra.
Hₐ: Khả năng phân biệt nguy cơ tử vong của hai mô hình có khác nhau trên tập kiểm tra.

**Tác động kỳ vọng** 

Nghiên cứu giúp đánh giá liệu RSF có cải thiện khả năng xếp hạng nguy cơ tử vong so với Cox trong bộ dữ liệu này hay không, đồng thời xem xét mô hình 4 biến có giữ được hiệu suất dự báo so với mô hình 11 biến hay không. Kết quả có thể hỗ trợ việc lựa chọn phương pháp phân tích và số lượng biến phù hợp cho các nghiên cứu tiếp theo. Do dữ liệu gồm 299 bệnh nhân và là dữ liệu quan sát, kết quả chưa đủ để khẳng định mô hình có thể thay thế đánh giá lâm sàng hoặc áp dụng trực tiếp cho bệnh nhân ở quần thể khác.

## Tiêu chí đạt

- Câu hỏi nghiên cứu nêu rõ quần thể, biến dự báo, phương pháp so sánh và kết cục.
- Kết cục được xác định bằng time (ngày theo dõi) và DEATH_EVENT (tình trạng biến cố).
- So sánh Cox và RSF trên cùng cách chia dữ liệu, cùng tập kiểm tra và cùng quy trình tiền xử lý.
- Báo cáo C-index trên tập kiểm tra. Nếu tính được, kèm khoảng tin cậy 95% và chênh lệch giữa hai mô hình.
- Đánh giá riêng mô hình dùng 11 biến và mô hình dùng 4 biến, nếu đây là mục tiêu phân tích của bạn.

## Lỗi thường gặp

- Gọi DEATH_EVENT = 0 là “không bao giờ tử vong”. Giá trị này có nghĩa là chưa ghi nhận tử vong đến thời điểm theo dõi cuối, nên dữ liệu bị kiểm duyệt.
- Kết luận mô hình này tốt hơn chỉ dựa vào C-index của tập huấn luyện. Cần tập trung vào kết quả trên tập kiểm tra.
- Khẳng định mô hình giúp cải thiện điều trị hoặc thay thế bác sĩ. Nghiên cứu của bạn đánh giá hiệu suất dự báo trên dữ liệu, chưa kiểm tra tác động lên quyết định điều trị hoặc kết quả chăm sóc.
- Dùng ngôn ngữ nhân quả như “các yếu tố gây tử vong” cho thiết kế quan sát. Nên viết “các yếu tố liên quan đến nguy cơ tử vong” hoặc “các biến được sử dụng để dự báo”.
