# PHÂN TÍCH DỮ LIỆU ĐẶT PHÒNG KHÁCH SẠN

**AIS1401 – Lập trình Khoa học Dữ liệu | Nhóm 07 | Hotel Booking Demand**

Dự án phân tích khám phá dữ liệu (EDA) bằng Python và xây dựng hướng dẫn kết nối Power BI để theo dõi nhu cầu đặt phòng, tỷ lệ hủy và đặc điểm khách hàng. Mỗi dòng dữ liệu là một lượt đặt phòng, kể cả lượt bị hủy.

## 1. Mục tiêu

- Kiểm tra chất lượng dữ liệu và tạo biến phục vụ phân tích.
- Trả lời 10 câu hỏi nghiên cứu bằng Pandas.
- Trực quan hóa kết quả bằng Matplotlib/Seaborn và giải thích bằng số liệu.
- Chuẩn bị dữ liệu cho dashboard Power BI với chỉ số tổng hợp, biểu đồ và bộ lọc tương tác.

Phân tích mang tính mô tả. Các mối liên hệ quan sát được chưa đủ để kết luận quan hệ nhân quả.

## 2. Nguồn dữ liệu

- [Hotel Booking Demand – Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- [Bản CSV sử dụng trong notebook](https://github.com/aaqibqadeer/Hotel-booking-demand/blob/master/hotel_bookings.csv)
- Nghiên cứu gốc của Nuno Antonio, Ana de Almeida và Luís Nunes, [Hotel booking demand datasets](https://doi.org/10.1016/j.dib.2018.11.126).

CSV được dùng có 119.390 dòng và 32 cột ban đầu. Dữ liệu gồm City Hotel và Resort Hotel, với ngày dự kiến đến trong giai đoạn 2015–2017.

| Thuộc tính                                                       | Ý nghĩa                                         |
| ---------------------------------------------------------------- | ----------------------------------------------- |
| hotel                                                            | Loại khách sạn                                  |
| is_canceled                                                      | 1 nếu lượt đặt bị hủy, 0 nếu không              |
| lead_time                                                        | Số ngày từ lúc đặt đến ngày dự kiến đến         |
| arrival_date_year, arrival_date_month, arrival_date_day_of_month | Ngày dự kiến đến                                |
| stays_in_weekend_nights, stays_in_week_nights                    | Số đêm dự kiến cuối tuần và trong tuần          |
| adults, children, babies                                         | Số người lớn, trẻ em, trẻ sơ sinh               |
| distribution_channel, market_segment                             | Kênh phân phối và phân khúc thị trường          |
| is_repeated_guest                                                | 1 nếu được ghi nhận là khách quay lại           |
| country, agent, company                                          | Quốc gia và mã định danh đại lý, công ty        |
| adr                                                              | Giá phòng bình quân theo đêm theo dữ liệu nguồn |

## 3. Cấu trúc repository

```text
Nhom7-AIS1401/
├── README.md
├── requirements.txt
├── data/
│   ├── hotel_bookings.csv
│   └── hotel_bookings_cleaned.csv
├── notebooks/
│   ├── A53829_Thu_thap_va_tien_xu_ly.ipynb
│   ├── A53556_Phan_tich.ipynb
│   └── A55019_Truc_quan_hoa.ipynb
├── outputs/
│   ├── summary_tables/  # 11 bảng CSV cho 10 câu hỏi
│   └── biểu đồ/         # Q01.png đến Q10.png
├── reports/
│   ├── BTL_Nhom7_DATASET2.pdf
│   └── Phân tích dữ liệu đặt phòng khách sạn – Nhóm 7.pdf
└── powerbi/
    └── Hotel_Booking_Dashboard.pbix
```

Notebook phân tích xuất bảng vào `outputs/summary_tables/`. Notebook trực quan hóa xuất hình vào `outputs/biểu đồ/`.

## 4. Phân công nhóm

| Thành viên | Công việc thực hiện | Sản phẩm bàn giao |
|---|---|---|
| A53556 – Nguyễn Bá Tiến | Viết notebook phân tích bằng Pandas, kiểm tra số liệu, xuất 11 bảng CSV và viết README.<br>**10 câu hỏi phân tích**<br>| `notebooks/A53556_Phan_tich.ipynb`<br>`outputs/summary_tables/`<br>`README.md` |
| A53829 – Nguyễn Thuỳ Dương | Thu thập và kiểm tra dữ liệu. Xử lý dữ liệu thiếu, kiểm tra trùng lặp, kiểu dữ liệu và ngoại lệ. Tạo biến dẫn xuất, xuất CSV sạch. Xây dựng dashboard Power BI. | `notebooks/A53829_Thu_thap_va_tien_xu_ly.ipynb`<br>`data/hotel_bookings_cleaned.csv`<br>`powerbi/Hotel_Booking_Dashboard.pbix` |
| A55019 – Quách Phương Thuý | Trực quan hóa 10 câu hỏi, xuất ảnh PNG và đối chiếu với bảng tổng hợp. Viết báo cáo, tổng hợp phát hiện, đề xuất và hạn chế. Chuẩn bị slide và thuyết trình. | `notebooks/A55019_Truc_quan_hoa.ipynb`<br>`outputs/biểu đồ/`<br>`reports/` |

## 5. Cài đặt và chạy Python

```bash
git clone https://github.com/nbtiennn/Nhom7-AIS1401.git
cd Nhom7-AIS1401
python -m venv .venv
```

Kích hoạt môi trường trên macOS/Linux bằng `source .venv/bin/activate` hoặc trên Windows PowerShell bằng `.venv\Scripts\Activate.ps1`.

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Chạy theo thứ tự

1. `notebooks/A53829_Thu_thap_va_tien_xu_ly.ipynb` làm sạch và xuất `data/hotel_bookings_cleaned.csv` từ `data/hotel_bookings.csv`.
2. `notebooks/A53556_Phan_tich.ipynb` đọc CSV sạch, trả lời 10 câu và xuất bảng vào `outputs/summary_tables/`.
3. `notebooks/A55019_Truc_quan_hoa.ipynb` đọc CSV sạch và xuất 10 hình vào `outputs/biểu đồ/`.

Mở từng notebook trong thư mục `notebooks/` và chọn Run All. Nếu đã có CSV sạch, có thể chạy trực tiếp phần phân tích và trực quan hóa. Notebook phân tích cần CSV sạch và sẽ báo lỗi nếu không tìm thấy. Khi thay dữ liệu, chạy lại theo thứ tự trên.

## 6. Quy trình xử lý dữ liệu

1. Đọc CSV bằng `pd.read_csv()`, kiểm tra cấu trúc, kiểu dữ liệu, thống kê và giá trị thiếu.
2. Kiểm tra `duplicated()`. Có 31.994 dòng giống hệt dòng đã xuất hiện. Dữ liệu không có mã đặt phòng duy nhất nên nhóm giữ các dòng này để tránh loại nhầm lượt đặt độc lập.
3. Có 4 giá trị thiếu ở `children`. Notebook thay bằng 0 và lưu cờ `children_missing`. Country thiếu được gán Unknown, mã agent và company thiếu được gán 0.
4. Kiểm tra ngày, số khách, số đêm, ADR và trạng thái hủy. Các cờ đánh dấu giá trị bất thường và ngoại lệ theo IQR để xem xét.
5. Tạo biến dẫn xuất và xuất CSV UTF-8 có BOM.

| Biến | Cách tính |
|---|---|
| total_nights | stays_in_weekend_nights + stays_in_week_nights |
| total_guests | adults + children + babies |
| arrival_date | Ghép năm, tháng, ngày dự kiến đến |
| arrival_month_num, arrival_quarter | Tháng và quý từ arrival_date |
| lead_time_group | Chia khoảng ngày đặt trước bằng pd.cut() |
| is_family | 1 nếu children hoặc babies lớn hơn 0 |
| invalid_adr, zero_guests, zero_nights | Cờ kiểm tra ADR âm, không có khách hoặc không có đêm |
| outlier_adr và các cờ outlier khác | Đánh dấu ngoài ngưỡng IQR |

Notebook phân tích tạo thêm mùa, loại khách và nhóm lịch sử hủy. Quy ước mùa theo Bắc bán cầu. Câu 1 chia tổng lượt theo mùa cho số tháng lịch có dữ liệu trong mùa.

## 7. Câu hỏi nghiên cứu

| STT | Câu hỏi | Phương pháp | Biểu đồ |
|---:|---|---|---|
| 1 | Lượt đặt trung bình mỗi tháng và mùa khác nhau thế nào giữa hai khách sạn? | Đếm theo tháng, chia tổng theo mùa cho số tháng quan sát | Đường |
| 2 | Tỷ lệ hủy thay đổi thế nào theo thời gian đặt trước ở từng khách sạn? | groupby, mean | Cột nhóm |
| 3 | Tỷ lệ hủy khác nhau thế nào theo loại đặt cọc ở từng khách sạn? | groupby, kiểm tra Non Refund | Heatmap |
| 4 | Phân khúc nào đóng góp nhiều lượt hủy nhất, có tương xứng với quy mô không? | So tỷ trọng đặt và hủy theo market_segment | Cột so tỷ trọng |
| 5 | Khách thực đến chủ yếu từ quốc gia nào, cơ cấu hai khách sạn khác nhau ra sao? | Lọc Check-Out không hủy, top 10 chung và tỷ trọng theo khách sạn | Cột ngang top 10 |
| 6 | ADR biến động thế nào theo mùa và khách sạn? | Lọc ADR không âm, groupby, median | Đường |
| 7 | ADR và số đêm của lượt không hủy khác nhau thế nào giữa các phân khúc? | Lọc không hủy, thống kê theo market_segment | Boxplot |
| 8 | Khách mới và quay lại hủy khác nhau thế nào khi xét lịch sử hủy? | Lọc điều kiện, groupby, mean | Heatmap |
| 9 | Bao nhiêu đêm dự kiến gắn với lượt hủy ở mỗi khách sạn? | groupby, sum theo hotel và is_canceled | Cột chồng |
| 10 | Tỷ lệ hủy thay đổi thế nào theo số yêu cầu đặc biệt? | groupby, count, mean | Cột |

Notebook phân tích có mã, bảng và nhận xét. Notebook trực quan hóa tạo 10 hình riêng. Tỷ lệ hủy bằng số lượt hủy chia tổng lượt trong nhóm. Câu 5 loại quốc gia thiếu khỏi mẫu số. Câu 7 ẩn điểm ngoại lệ trên hình để dễ đọc, dữ liệu vẫn được giữ trong thống kê. Các tỷ trọng trong CSV ở dạng 0–1.

## 8. Kết quả nổi bật

- City Hotel có 79.330 lượt, Resort Hotel có 40.060 lượt. Tỷ lệ hủy chung là 37,04%.
- Mùa Xuân có lượt đặt trung bình tháng cao nhất, City Hotel 3.695, Resort Hotel khoảng 1.751.
- Tỷ lệ hủy từ nhóm 0–7 ngày đến trên 365 ngày tăng từ 12,20% lên 71,12% ở City Hotel và từ 6,52% lên 46,62% ở Resort Hotel.
- Online TA có 20.739 lượt hủy, chiếm khoảng 46,90% tổng lượt hủy và 47,30% tổng lượt đặt. Groups có tỷ trọng hủy khoảng 27,35%, cao hơn tỷ trọng đặt 16,59%.
- Non Refund có tỷ lệ hủy khoảng 99,81% tại City Hotel và 95,99% tại Resort Hotel. Cần kiểm tra chính sách và cách ghi nhận trước khi diễn giải.
- ADR trung vị mùa Hạ khoảng 111,60 tại City Hotel và 153,00 tại Resort Hotel, cao nhất trong các mùa ở cả hai khách sạn.
- City Hotel có 101.103 đêm dự kiến gắn với lượt hủy, Resort Hotel có 53.114 đêm. Chưa thể xác định số đêm thực sự mất vì phòng có thể được bán lại.
- Nhóm không có yêu cầu đặc biệt có tỷ lệ hủy 47,72%, nhóm có một yêu cầu là 22,02%.

Có thể theo dõi nhu cầu theo mùa để lập kế hoạch nhân sự, theo dõi tỷ lệ hủy theo phân khúc và thời gian đặt trước, đồng thời kiểm tra các nhóm có tỷ lệ hủy cao. Các đề xuất cần được kiểm chứng. Dữ liệu chỉ phản ánh hai khách sạn trong giai đoạn thu thập, chưa cho biết công suất phòng hay tất cả yếu tố gây nhiễu. ADR âm được loại riêng khỏi phép tính giá. Cần xem số lượt của nhóm khi diễn giải các tỷ lệ cao.

Nếu loại 31.994 dòng trùng hoàn toàn trong CSV gốc, còn 87.396 dòng và tỷ lệ hủy giảm từ 37,04% xuống 27,49%. Đây là kiểm tra độ nhạy. Nhóm giữ các dòng trùng trong phân tích chính vì thiếu mã đặt phòng duy nhất.

## 9. Power BI

### 9.1. Giới thiệu

Dashboard được xây dựng bằng Power BI Desktop, sử dụng dữ liệu
`data/hotel_bookings_cleaned.csv` sau quá trình tiền xử lý.

Mục tiêu là trực quan hóa kết quả phân tích, theo dõi tình hình
đặt phòng, tỷ lệ hủy và hành vi khách hàng.

File dashboard: [Hotel_Booking_Dashboard.pbix](powerbi/Hotel_Booking_Dashboard.pbix)

### 9.2. Thiết kế dashboard

Dashboard gồm 3 trang:

| Trang | Nội dung |
|---|---|
| Tổng quan kinh doanh | Các chỉ số KPI, số lượt đặt phòng theo tháng và mùa, ADR trung vị theo mùa và loại khách sạn. |
| Phân tích hủy phòng | Tỷ lệ hủy theo thời gian đặt trước, hình thức đặt cọc, phân khúc thị trường và số đêm dự kiến gắn với lượt hủy. |
| Hành vi khách hàng | Top 10 quốc gia, Boxplot phân bố ADR và số đêm lưu trú, lịch sử hủy phòng và số yêu cầu đặc biệt. |

Dashboard hỗ trợ 3 bộ lọc tương tác:

- Loại khách sạn (Hotel).
- Số ngày đặt trước (Lead Time).
- Mùa (Season).

### 9.3. Hướng dẫn mở và cập nhật dữ liệu

1. Tải repository về máy.
2. Mở `powerbi/Hotel_Booking_Dashboard.pbix` bằng Power BI Desktop trên Windows.
3. Chọn Transform data → Data source settings → Change Source.
4. Cập nhật đường dẫn đến `data/hotel_bookings_cleaned.csv` nếu cần.
5. Chọn Close & Apply, sau đó nhấn Refresh.

### 9.4. Cấu hình Python Visual

Hai biểu đồ Boxplot tại trang Hành vi khách hàng được xây dựng
bằng Python Visual, yêu cầu cài đặt Python và các thư viện:

```bash
pip install pandas numpy matplotlib seaborn
```

Các bước cấu hình:

1. Chọn File → Options and settings → Options.
2. Chọn Python scripting.
3. Chọn đường dẫn đến môi trường Python đã cài đặt thư viện.
4. Nhấn OK và Refresh dashboard.
5. Kiểm tra khả năng hiển thị của hai biểu đồ Boxplot.

### 9.5. Kiểm tra và đối chiếu kết quả

| Chỉ số | Giá trị đối chiếu từ Notebook |
|---|---:|
| Tổng lượt đặt phòng | 119.390 |
| Tổng lượt hủy phòng | 44.224 |
| Tổng lượt không hủy | 75.166 |
| Tỷ lệ hủy phòng | 37,04% |

Sau khi Refresh, cần kiểm tra:

- Sự nhất quán giữa dashboard và kết quả phân tích trong Notebook.
- Khả năng hoạt động của các bộ lọc tương tác.
- Khả năng hiển thị đầy đủ của các biểu đồ, đặc biệt là Python Visual.

Dashboard phục vụ phân tích mô tả và hỗ trợ ra quyết định.
Các kết quả không khẳng định mối quan hệ nhân quả.

## 10. Báo cáo và thuyết trình

- [Báo cáo nhóm](reports/BTL_Nhom7_DATASET2.pdf) trình bày kết quả dự án. Yêu cầu báo cáo 5–8 trang cần được đối chiếu với quy định tính trang của giảng viên.
- [Slide trình bày](reports/Ph%C3%A2n%20t%C3%ADch%20d%E1%BB%AF%20li%E1%BB%87u%20%C4%91%E1%BA%B7t%20ph%C3%B2ng%20kh%C3%A1ch%20s%E1%BA%A1n%20%E2%80%93%20Nh%C3%B3m%207.pdf) tóm tắt dự án. Khi trình bày, chọn các phát hiện chính và hạn chế.
- Khi trình bày, đối chiếu số liệu báo cáo với notebook và biểu đồ.

## 11. Checklist trước khi nộp

- [ ] Notebook chạy từ đầu đến cuối, lưu kết quả và có ít nhất 10 câu hỏi.
- [ ] Có hướng dẫn lấy dữ liệu gốc và giải thích cách xử lý dữ liệu.
- [ ] Có ít nhất 5 biểu đồ có tiêu đề, nhãn và nhận xét dựa trên số liệu.
- [ ] Có ít nhất 3 phát hiện, đề xuất và hạn chế.
- [ ] Đối chiếu số trang báo cáo với quy định của giảng viên. Slide và báo cáo nằm trong `reports/`.
- [ ] README có nguồn dữ liệu, cách chạy, phân công và liên kết sản phẩm thực tế.
- [ ] Lịch sử commit thể hiện đóng góp của từng thành viên.
- [ ] Nếu làm Power BI, có .pbix, CSV đã xử lý, hướng dẫn kết nối và số liệu đã đối chiếu.
- [ ] Nộp liên kết repository GitHub. Nếu repository ở chế độ private, cấp quyền truy cập cho giảng viên.

## 12. Tài liệu tham khảo

- [Pandas](https://pandas.pydata.org/docs/)
- [NumPy](https://numpy.org/doc/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [Microsoft Learn – Power BI](https://learn.microsoft.com/power-bi/)
- [Microsoft Learn – DAX](https://learn.microsoft.com/dax/)
- [Microsoft Learn – Sắp xếp cột](https://learn.microsoft.com/power-bi/create-reports/desktop-sort-by-column)
- [Microsoft Learn – Thiết kế bảng ngày](https://learn.microsoft.com/power-bi/guidance/model-date-tables)

