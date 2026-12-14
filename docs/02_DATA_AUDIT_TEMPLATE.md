# 02. Kiểm toán dữ liệu

## Danh mục và nguồn gốc

**Danh mục dữ liệu** 

Tệp: heart_failure_clinical_records_dataset
Định dạng: .csv
Dung lượng: 12.1 KB
Số bản ghi: 299
Số biến: 13, gồm 11 biến dự báo và 2 biến kết cục (time, DEATH_EVENT)

**Nguồn gốc** 

Bộ dữ liệu Heart Failure Clinical Records gồm 299 bệnh nhân suy tim. Theo mô tả của Ahmad và cộng sự, dữ liệu được thu thập tại Viện Tim mạch Faisalabad và Bệnh viện Allied ở Faisalabad, Pakistan, trong giai đoạn tháng 4–12 năm 2015. Bộ dữ liệu được công bố trong bài báo của Ahmad và cộng sự và được lưu trữ trên UCI Machine Learning Repository. Nếu bản bạn sử dụng được tải từ Kaggle, hãy ghi thêm liên kết hoặc tên trang Kaggle cụ thể và ngày tải. Không nên ghi “thu thập năm 2015 tại Kaggle” vì Kaggle là nơi lưu trữ hoặc phân phối bản sao, không phải nơi thu thập bệnh án.

**Giấy phép và quyền phân phối lại** 

Giấy phép sử dụng: CC BY 4.0 (Creative Commons Attribution 4.0 International). Tài liệu được phép tự do chia sẻ, sao chép, phân tích và xây dựng mô hình thương mại hoặc học thuật với điều kiện trích dẫn nguồn gốc tác giả (Ahmad et al., 2017; Chicco & Jurman, 2020). Không yêu cầu ký Thỏa thuận sử dụng dữ liệu (DUA).

**Tình trạng ẩn danh** 

Tệp đã được ẩn danh hóa hoàn toàn (De-identified) tuân thủ chuẩn bảo mật thông tin y tế; toàn bộ thông tin định danh cá nhân (họ tên, số hồ sơ bệnh án, ngày sinh chính xác, địa chỉ) đã bị loại bỏ trước khi công bố.

## FAIR

**Findable** 

Có thể tìm bộ dữ liệu qua UCI Machine Learning Repository bằng tên “Heart failure clinical records”.Bộ dữ liệu có mã định danh số vĩnh viễn chính thức trên UCI Machine Learning Repository là DOI: 10.24432/C5Z89R, đi kèm bài báo tham chiếu gốc có DOI: 10.1186/s12911-020-1023-5.
Bài báo gốc của Ahmad và cộng sự cung cấp mô tả về dữ liệu và nghiên cứu. Ghi URL của nguồn dữ liệu thực tế, DOI hoặc thông tin trích dẫn bài báo vào phần tài liệu tham khảo; nếu tải từ Kaggle, ghi thêm URL bộ dữ liệu Kaggle cụ thể.

**Accessible** 

Truy cập mở hoàn toàn qua giao thức chuẩn HTTPS mà không cần đăng ký tài khoản, xác thực hay phê duyệt đạo đức bổ sung; có thể tải trực tiếp qua trình duyệt hoặc gọi API thông qua thư viện 'ucimlrepo' trong Python.

**Interoperable** 

Dữ liệu ở định dạng CSV, có thể đọc bằng Python, R, Excel và các phần mềm thống kê phổ biến. Các biến được mã hóa bằng kiểu số hoặc nhị phân. Cần kèm từ điển dữ liệu nêu tên biến, ý nghĩa, đơn vị, kiểu dữ liệu và cách mã hóa. time có đơn vị ngày; DEATH_EVENT là biến nhị phân, trong đó 1 biểu thị có ghi nhận tử vong và 0 biểu thị bị kiểm duyệt tại thời điểm kết thúc theo dõi.

**Reusable** 

Tài liệu đi kèm đầy đủ siêu dữ liệu (metadata) mô tả rõ ràng ý nghĩa lâm sàng, đơn vị đo lường của từng biến và giấy phép mở CC BY 4.0 rõ ràng.
Có thể tái sử dụng cho mục đích phân tích học thuật khi tuân theo giấy phép và điều kiện của nguồn dữ liệu, trích dẫn bài báo gốc, mô tả đầy đủ cách tiền xử lý và tránh suy rộng kết quả ngoài quần thể nghiên cứu. Khi chia sẻ dữ liệu đã xử lý, cần ghi rõ các thay đổi, mã phân tích, phiên bản tệp và giấy phép áp dụng cho phần bạn tạo ra.

## Chất lượng

**Dữ liệu thiếu** 

Trong bản dữ liệu 299 hàng × 13 cột thường được phân tích, các biến được cung cấp dưới dạng giá trị đầy đủ, không có ô trống hiển thị. Có thể ghi “không phát hiện giá trị thiếu theo kiểm tra ô trống/NA trong tệp”. Cơ chế khuyết MCAR, MAR, MNAR Không áp dụng cho dữ liệu khuyết quan sát được vì tập dữ liệu công bố là tập hoàn chỉnh đã được làm sạch trước khi xuất bản. 

**Ngoại lai và lỗi thiết bị** 

Bộ dataset có chứa 5 biến có chứa giá trị ngoại lai: creatinine_phosphokinase, serum_creatinine, platelets, serum_sodium, ejection_fraction được phát hiện bằng cách sử dụng quy tắc Khoảng tứ phân vị (1.5 x IQR) (phù hợp với dữ liệu y sinh phân phối lệch). Tính IQR = Q_3 - Q_1; mọi điểm nằm ngoài khoảng [Q_1 - 1.5xIQR ; Q_3 + 1.5xIQR] được gắn cờ là ngoại lai.


**Nhật ký làm sạch** 

Ghi nhật ký theo dạng sau và điền số lượng thực tế sau khi chạy kiểm tra:
Quy tắc	Số bản ghi bị ảnh hưởng
Đọc tệp và kiểm tra kích thước 299 × 13	0 bị loại
Kiểm tra bản ghi trùng lặp	[điền kết quả]
Kiểm tra ô trống/NA: 	0 ô thiếu nếu xác nhận trên tệp
Kiểm tra kiểu dữ liệu và miền giá trị	[điền số lỗi nếu có]
Xử lý giá trị ngoại lai/Winsorization	[ghi số giá trị và biến được xử lý; nếu không xử lý, ghi “không áp dụng”]
Tách tập huấn luyện và kiểm tra	[ghi số bệnh nhân mỗi tập và phương pháp chia]


Không nên ghi sẵn số bản ghi bị ảnh hưởng bởi trùng lặp, kiểm tra miền hay Winsorization khi chưa chạy trên đúng tệp bạn dùng. Nhật ký nên lưu quy tắc, thời điểm thực hiện, số hàng trước và sau, cùng mã lệnh hoặc notebook để có thể truy vết.

## Tiêu chí đạt

- Mỗi quyết định làm sạch có lý do, quy tắc và số bản ghi bị ảnh hưởng.
- Từ điển dữ liệu khớp tên cột trong CSV và ghi đúng ý nghĩa, kiểu mã hóa cùng đơn vị.
- Nguồn tải, ngày tải, phiên bản tệp và giấy phép được ghi rõ.
- Các phép biến đổi dùng để huấn luyện mô hình được thực hiện sao cho không làm rò rỉ thông tin từ tập kiểm tra.

## Lỗi thường gặp

- Xóa giá trị ngoại lai mà không ghi tiêu chí hoặc lý do.
- Coi tệp tải được là mặc nhiên được phép phân phối lại.
- Kết luận dữ liệu “ẩn danh hoàn toàn” chỉ vì không thấy cột tên bệnh nhân.
- Khẳng định cơ chế MCAR, MAR hoặc MNAR chỉ dựa trên việc tệp không có ô trống.
- Tính ngưỡng Winsorization hoặc chuẩn hóa trên toàn bộ dữ liệu trước khi chia tập.
