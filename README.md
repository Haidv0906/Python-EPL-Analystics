# EPL_Analystics
I. Mô tả bài toán.
Dữ liệu về giải đấu Ngoại hạng Anh (NHA) được cập nhật liên tục và phong phú sau mỗi vòng đấu. Điều này tạo ra nhu cầu cấp thiết cho các nhà phân tích thể thao cũng như những người hâm mộ bóng đá về một mô hình có khả năng phân tích nguồn dữ liệu này một cách trực quan và hiệu quả, nhằm khai thác tối đa thông tin và đưa ra những đánh giá chính xác.
1. Mục tiêu.
  Cập nhật dữ liệu giải NHA
	Xây dựng mô hình dự đoán kết quả các trận đấu sắp tới
	Trực quan hóa dữ liệu và kết quả dự đoán bằng dashboard Power BI
3. Chức năng chính. 
1.	Lịch thi đấu, kết quả trận đấu và bảng xếp hạng được cập nhật hàng tuần
2.	Trực quan hóa dữ liệu về đội, cầu thủ, cung cấp tính năng so sánh giữa các đội, cầu thủ
3.	Cung cấp mô hình dự đoán kết quả trận trận đấu tiếp theo của các đội
II. Phân tích và chọn giải pháp
1.Thu thập, xử lý và điều phối dữ liệu
Sử dụng ngôn ngữ lập trình Python: cung cấp các công cụ mạnh mẽ cho việc thu thập và xử lý dữ liệu
Thu thập dữ liệu từ các API miễn phí như footballAPI, Fantasy Premier League API, ...
Lưu trữ dữ liệu bằng file csv và sqlite
Xây dựng workflow bằng Apache Airflow
2.Mô hình dự đoán
Lựa chọn mô hình Poisson Regression vì các yếu tố:
Phù hợp với bản chất của biến mục tiêu: Số bàn thắng trong bóng đá là các số nguyên không âm rời rạc (0, 1, 2, 3, …).
	Việc sử dụng Hồi quy tuyến tính (Linear Regression) thông thường có thể tạo ra giá trị số bàn thắng âm. Trong khi đó, Hồi quy Logistic (Logistic Regression) chỉ giải quyết bài toán phân loại nhị phân mà bỏ qua bản chất số đếm bàn thắng.
	Phân phối Poisson: đại diện chính xác cho xác suất xảy ra của số đếm bàn thắng trong khoảng thời gian cố định.
3.Phân tích và trực quan dữ liệu
Sử dụng powerBI là công cụ mạnh mẽ cho việc phân tích và trực quan hóa dữ liệu

III. Thiết kế chương trình:
1. Luồng dữ liệu:
1.1 Thu thập & làm sạch dữ liệu: 
Nguồn:  API, web scraping 
Làm sạch: xử lý missing values, loại trùng, chuẩn hóa định dạng.
1.2. Đưa dữ liệu vào database
Lưu dữ liệu đã làm sạch vào database sqlite
1.3. Đưa dữ liệu từ database vào mô hình dự đoán 
Đọc dữ liệu (query/SQL) → đưa vào mô hình ML 
1.4. Đưa dữ liệu dự đoán vào database
 Ghi kết quả dự đoán vào bảng riêng trong database.
1.5. Đưa dữ liệu vào Power BI:
 Power BI kết nối trực tiếp database (DirectQuery) hoặc import dữ liệu.
Thiết kế dashboard
