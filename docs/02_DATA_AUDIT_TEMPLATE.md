# 02. Kiểm toán dữ liệu

## Danh mục và nguồn gốc

**Danh mục dữ liệu** 

Tệp:
Định dạng: .csv
Dung lượng: 12.1 KB
Số bản ghi: 299
Số biến: 13, gồm 11 biến dự báo và 2 biến kết cục (time, DEATH_EVENT)

**Nguồn gốc** 

Bộ dữ liệu Heart Failure Clinical Records gồm 299 bệnh nhân suy tim. Theo mô tả của Ahmad và cộng sự, dữ liệu được thu thập tại Viện Tim mạch Faisalabad và Bệnh viện Allied ở Faisalabad, Pakistan, trong giai đoạn tháng 4–12 năm 2015. Bộ dữ liệu được công bố trong bài báo của Ahmad và cộng sự và được lưu trữ trên UCI Machine Learning Repository. Nếu bản bạn sử dụng được tải từ Kaggle, hãy ghi thêm liên kết hoặc tên trang Kaggle cụ thể và ngày tải. Không nên ghi “thu thập năm 2015 tại Kaggle” vì Kaggle là nơi lưu trữ hoặc phân phối bản sao, không phải nơi thu thập bệnh án.

**Giấy phép và quyền phân phối lại** 

Bài báo gốc được công bố theo giấy phép Creative Commons Attribution 4.0 International (CC BY 4.0). Tuy nhiên, cần kiểm tra riêng điều khoản của trang lưu trữ và bản tệp cụ thể mà bạn tải, vì quyền sử dụng bài báo không tự động xác định giấy phép của mọi bản sao dữ liệu. Ghi nguồn và trích dẫn bài báo gốc khi sử dụng. Chỉ phân phối lại tệp dữ liệu nếu trang cung cấp tệp ghi rõ cho phép việc đó.

**Tình trạng ẩn danh** 

Tệp công khai gồm các biến lâm sàng và nhân khẩu học dạng bảng, không có tên, địa chỉ hoặc mã định danh trực tiếp trong danh sách 13 biến. Có thể mô tả là “không chứa thông tin định danh trực tiếp trong bản dữ liệu được phân tích”. Không khẳng định đã ẩn danh hoàn toàn hoặc nêu ai xác nhận điều đó nếu không có tài liệu về quy trình khử định danh từ đơn vị thu thập.

## FAIR

**Findable** 

Có thể tìm bộ dữ liệu qua UCI Machine Learning Repository bằng tên “Heart failure clinical records”. Bài báo gốc của Ahmad và cộng sự cung cấp mô tả về dữ liệu và nghiên cứu. Ghi URL của nguồn dữ liệu thực tế, DOI hoặc thông tin trích dẫn bài báo vào phần tài liệu tham khảo; nếu tải từ Kaggle, ghi thêm URL bộ dữ liệu Kaggle cụ thể.

**Accessible** 

Bộ dữ liệu có thể được tải từ trang lưu trữ công khai, theo điều kiện truy cập và giấy phép được ghi tại trang đó. Người dùng cần kết nối Internet và tuân thủ yêu cầu trích dẫn, ghi công hoặc điều khoản phân phối lại của nguồn lưu trữ.

**Interoperable** 

Dữ liệu ở định dạng CSV, có thể đọc bằng Python, R, Excel và các phần mềm thống kê phổ biến. Các biến được mã hóa bằng kiểu số hoặc nhị phân. Cần kèm từ điển dữ liệu nêu tên biến, ý nghĩa, đơn vị, kiểu dữ liệu và cách mã hóa. time có đơn vị ngày; DEATH_EVENT là biến nhị phân, trong đó 1 biểu thị có ghi nhận tử vong và 0 biểu thị bị kiểm duyệt tại thời điểm kết thúc theo dõi.

**Reusable** 

Có thể tái sử dụng cho mục đích phân tích học thuật khi tuân theo giấy phép và điều kiện của nguồn dữ liệu, trích dẫn bài báo gốc, mô tả đầy đủ cách tiền xử lý và tránh suy rộng kết quả ngoài quần thể nghiên cứu. Khi chia sẻ dữ liệu đã xử lý, cần ghi rõ các thay đổi, mã phân tích, phiên bản tệp và giấy phép áp dụng cho phần bạn tạo ra.

## Chất lượng

**Dữ liệu thiếu** 

Trong bản dữ liệu 299 hàng × 13 cột thường được phân tích, các biến được cung cấp dưới dạng giá trị đầy đủ, không có ô trống hiển thị. Có thể ghi “không phát hiện giá trị thiếu theo kiểm tra ô trống/NA trong tệp”. Việc không có ô trống không đủ để kết luận cơ chế MCAR, MAR hay MNAR; không nên gán một trong các cơ chế đó khi chưa có bằng chứng. Cũng cần kiểm tra các mã đặc biệt hoặc giá trị ngoài miền có thể được dùng thay cho dữ liệu thiếu.

**Ngoại lai và lỗi thiết bị** 

Đây là bộ dữ liệu bệnh án đã được tổng hợp, không phải tín hiệu đo thô từ thiết bị. Vì vậy không thể xác định lỗi thiết bị chỉ từ CSV. Kiểm tra tính hợp lệ theo miền và đơn vị của từng biến, xem phân bố và biểu đồ để phát hiện giá trị bất thường. Các giá trị cực đoan không tự động là lỗi; cần đối chiếu tài liệu nguồn hoặc kiến thức lâm sàng trước khi loại hay biến đổi. Nếu dùng Winsorization, mô tả rõ biến được xử lý, ngưỡng cắt và chỉ ước lượng ngưỡng từ tập huấn luyện để tránh rò rỉ dữ liệu.

**Nhật ký làm sạch** 

Ghi nhật ký theo dạng sau và điền số lượng thực tế sau khi chạy kiểm tra:
Quy tắc	Số bản ghi bị ảnh hưởng
Đọc tệp và kiểm tra kích thước 299 × 13	0 bị loại
Kiểm tra bản ghi trùng lặp	[điền kết quả]
Kiểm tra ô trống/NA	0 ô thiếu nếu xác nhận trên tệp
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
