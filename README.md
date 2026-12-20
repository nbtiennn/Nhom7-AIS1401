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

| Thuộc tính | Ý nghĩa |
|---|---|
| hotel | Loại khách sạn |
| is_canceled | 1 nếu lượt đặt bị hủy, 0 nếu không |
| lead_time | Số ngày từ lúc đặt đến ngày dự kiến đến |
| arrival_date_year, arrival_date_month, arrival_date_day_of_month | Ngày dự kiến đến |
| stays_in_weekend_nights, stays_in_week_nights | Số đêm dự kiến cuối tuần và trong tuần |
| adults, children, babies | Số người lớn, trẻ em, trẻ sơ sinh |
| distribution_channel, market_segment | Kênh phân phối và phân khúc thị trường |
| is_repeated_guest | 1 nếu được ghi nhận là khách quay lại |
| country, agent, company | Quốc gia và mã định danh đại lý, công ty |
| adr | Giá phòng bình quân theo đêm theo dữ liệu nguồn |

## 3. Cấu trúc repository

Cấu trúc đề xuất khi đưa sản phẩm vào GitHub

```text
Nhom7-AIS1401/
├── README.md
├── requirements.txt
├── data/
│   └── hotel_bookings.csv
├── notebooks/
│   └── Hotel_Booking_Analysis.ipynb
├── outputs/
│   └── hotel_bookings_clean.csv
├── powerbi/
│   └── Hotel_Booking_Dashboard.pbix
└── reports/
    ├── Bao_cao_phan_tich.pdf
    └── Slide_thuyet_trinh.pptx
```

Notebook có thể đọc CSV ở cùng thư mục, ở `data/` khi chạy từ thư mục gốc, hoặc ở `../data/` khi chạy từ `notebooks/`. Các tệp Power BI, báo cáo và slide là sản phẩm nhóm cần hoàn thiện và đưa vào repository khi có. Nếu không lưu CSV gốc trên GitHub, cung cấp liên kết tải và hướng dẫn đặt tệp như mục 4.

## 4. Cài đặt và chạy Python

1. Tải repository từ [GitHub](https://github.com/nbtiennn/Nhom7-AIS1401).

```bash
git clone https://github.com/nbtiennn/Nhom7-AIS1401.git
cd Nhom7-AIS1401
python -m venv .venv
```

2. Kích hoạt môi trường.

```bash
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

3. Cài thư viện.

```bash
python -m pip install pandas numpy matplotlib seaborn jupyter
```

4. Tải `hotel_bookings.csv` từ nguồn ở mục 2 và đặt trong `data/`. Mở Jupyter.

```bash
jupyter notebook
```

5. Mở `notebooks/Hotel_Booking_Analysis.ipynb`, chọn Run All. Nếu notebook và CSV đang nằm cùng thư mục, có thể chạy trực tiếp tại đó.

Notebook xuất `hotel_bookings_clean.csv` vào `outputs/` khi chạy theo cấu trúc trên. Khi chạy với CSV nằm cạnh notebook, tệp xuất cũng nằm cạnh notebook. Dùng tệp đã xuất làm nguồn cho Power BI.

## 5. Quy trình xử lý dữ liệu

1. Đọc CSV bằng `pd.read_csv()`, kiểm tra `shape`, `head()`, `tail()`, `info()`, `describe()` và `isna().sum()`.
2. Kiểm tra `duplicated()`. Có 31.994 dòng giống hệt dòng đã xuất hiện. Dữ liệu không có mã đặt phòng duy nhất nên giữ các dòng này để tránh loại nhầm lượt đặt độc lập.
3. Có 4 giá trị thiếu ở `children`. Notebook tạm thay bằng 0 và lưu cờ `children_missing`. Giữ giá trị thiếu ở `country`, `agent` và `company` vì chưa biết giá trị thực.
4. Kiểm tra ngày không hợp lệ, số khách/đêm âm, số khách hoặc số đêm bằng 0, ADR âm và trạng thái hủy. Các dòng có dấu hiệu bất thường được thống kê để xem xét, không tự động xóa chỉ vì giá trị cực đoan.
5. Tạo biến mới bằng Pandas và xuất CSV UTF-8 có BOM để Power BI đọc tiếng Việt.

| Biến dẫn xuất | Cách tính |
|---|---|
| total_nights | stays_in_weekend_nights + stays_in_week_nights |
| total_guests | adults + children + babies |
| arrival_date | Ghép năm, tháng, ngày dự kiến đến |
| month_num | Ánh xạ tên tháng thành số 1–12 |
| season | Đông (12–2), Xuân (3–5), Hạ (6–8), Thu (9–11) |
| lead_time_group | Chia khoảng ngày đặt trước bằng pd.cut() |
| guest_type | Mới hoặc Quay lại theo is_repeated_guest |
| has_children | children + babies > 0 |

Sau xử lý vẫn có 119.390 dòng. Quy ước mùa theo Bắc bán cầu. Số lượt theo tháng/mùa được gộp qua các năm và chưa chuẩn hóa theo thời gian quan sát.

## 6. Câu hỏi nghiên cứu

| STT | Câu hỏi | Phương pháp |
|---:|---|---|
| 1 | City Hotel và Resort Hotel có bao nhiêu lượt đặt? | value_counts, size |
| 2 | Tỷ lệ hủy chung là bao nhiêu? | mean, value_counts |
| 3 | Tỷ lệ hủy khác nhau giữa hai loại khách sạn thế nào? | groupby, agg |
| 4 | Tháng nào có số lượt cao và thấp nhất? | groupby, sort_values |
| 5 | Nhu cầu phân bố theo mùa ra sao? | map, groupby |
| 6 | Tỷ lệ hủy thay đổi theo thời gian đặt trước thế nào? | cut, groupby |
| 7 | Số đêm dự kiến khác nhau giữa hai loại khách sạn không? | describe, value_counts, groupby |
| 8 | Tỷ lệ hủy thay đổi theo kênh phân phối thế nào? | groupby, pivot_table |
| 9 | Lượt đặt có trẻ em/trẻ sơ sinh khác nhóm còn lại thế nào? | loc, query, groupby, crosstab |
| 10 | Khách quay lại và khách mới có tỷ lệ hủy khác nhau không? | groupby, agg |

Notebook có mã, bảng kết quả và nhận xét cho từng câu, cùng các biểu đồ minh họa. Các biểu đồ gồm số lượt theo khách sạn, số lượt theo tháng, tỷ lệ hủy theo khách sạn, phân bố thời gian đặt trước, tỷ lệ hủy theo nhóm đặt trước, phân bố số đêm và heatmap theo kênh.

## 7. Kết quả nổi bật

- City Hotel có 79.330 lượt, Resort Hotel có 40.060 lượt. Tỷ lệ hủy chung khoảng 37,04%.
- Tỷ lệ hủy City Hotel khoảng 41,73%, Resort Hotel khoảng 27,76%. Có thể ưu tiên theo dõi tình trạng hủy theo tuần ở City Hotel.
- Kênh TA/TO có tỷ lệ hủy khoảng 41,03%, Direct khoảng 17,46%. Có thể thử phối hợp xác nhận đặt phòng với đại lý và theo dõi hiệu quả.
- Tháng 8 có 13.877 lượt, tháng 1 có 5.929 lượt. Có thể tham khảo xu hướng này khi lập kế hoạch nhân sự, đồng thời xem xét số năm quan sát khác nhau.
- Nhóm đặt trước 0–7 ngày có tỷ lệ hủy khoảng 9,63%, nhóm trên 365 ngày khoảng 67,66%. Có thể thử nhắc xác nhận theo thời gian đặt trước và đo kết quả.

Các đề xuất cần được kiểm chứng trong thực tế. Dữ liệu chỉ phản ánh hai khách sạn trong giai đoạn thu thập, chưa cho biết công suất phòng hay các yếu tố gây nhiễu. Số đêm là số đêm dự kiến của lượt đặt.

## 8. Power BI

Power BI là phần **tùy chọn** theo đề bài. Dashboard cần sử dụng dữ liệu đã xử lý bằng Python, có KPI, biểu đồ, bộ lọc tương tác và số liệu khớp notebook. Đề bài cho phép cộng tối đa 1 điểm, tổng điểm cuối cùng tối đa 10.

### 8.1. Chuẩn bị nguồn

1. Chạy toàn bộ notebook để tạo `outputs/hotel_bookings_clean.csv`.
2. Mở Power BI Desktop, chọn **Get data → Text/CSV**, chọn CSV đã xử lý.
3. Chọn **Transform Data**. Đổi tên bảng thành `Bookings`.
4. Kiểm tra kiểu dữ liệu. Đặt `arrival_date` thành Date, `is_canceled`, `lead_time`, `total_nights`, `total_guests`, `month_num` thành Whole Number, `has_children` thành True/False. Các cột hotel, season, guest_type, distribution_channel và lead_time_group là Text. `agent` và `company` là mã định danh, có thể đặt Text.
5. Chọn **Close & Apply**. Kiểm tra bảng có 119.390 dòng và tổng lượt hủy là 44.224 với dữ liệu gốc đã dùng.

### 8.2. Tạo đường dẫn có thể cập nhật

Trong Power Query, chọn **Manage Parameters → New Parameter**, tạo tham số Text tên `pCsvPath` chứa đường dẫn tuyệt đối đến CSV. Trong Advanced Editor, có thể dùng truy vấn nguồn sau rồi bổ sung bước định kiểu như mục 8.1.

```powerquery
let
    Source = Csv.Document(
        File.Contents(pCsvPath),
        [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv]
    ),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars=true])
in
    Headers
```

Khi chuyển máy, mở **Transform Data → Manage Parameters**, cập nhật `pCsvPath` đến tệp CSV trên máy mới, chọn **Close & Apply → Refresh**. Nếu dùng đường dẫn trực tiếp, sửa bước Source trong Power Query.

### 8.3. Tạo chỉ số DAX

Chọn **Modeling → New measure**. Mỗi công thức dưới đây tạo một measure riêng trong bảng Bookings.

```dax
Số lượt đặt = COUNTROWS(Bookings)
```

```dax
Số lượt hủy = SUM(Bookings[is_canceled])
```

```dax
Tỷ lệ hủy = DIVIDE([Số lượt hủy], [Số lượt đặt], 0)
```

```dax
Số đêm TB = AVERAGE(Bookings[total_nights])
```

```dax
Ngày đặt trước TB = AVERAGE(Bookings[lead_time])
```

Định dạng **Tỷ lệ hủy** là Percentage với 2 chữ số thập phân. Định dạng số lượt là số nguyên có dấu phân cách hàng nghìn. Không lấy trung bình các tỷ lệ nhóm để tính tỷ lệ chung. Measure chia tổng số lượt hủy cho tổng số lượt trong ngữ cảnh bộ lọc.

Nếu cần biểu đồ theo thời gian liên tục, tạo bảng ngày bằng **New table**.

```dax
Calendar = CALENDAR(
    DATE(YEAR(MIN(Bookings[arrival_date])), 1, 1),
    DATE(YEAR(MAX(Bookings[arrival_date])), 12, 31)
)
```

Tạo cột tính toán trong Calendar bằng **New column**.

```dax
Năm = YEAR(Calendar[Date])
```

```dax
Tháng số = MONTH(Calendar[Date])
```

```dax
Tháng = FORMAT(Calendar[Date], "MMM")
```

Chọn cột Tháng, dùng **Sort by column → Tháng số**. Trong Model view, nối `Calendar[Date]` (1) với `Bookings[arrival_date]` (nhiều), hướng lọc một chiều từ Calendar. Đánh dấu Calendar là Date table theo cột Date. Khi vẽ chuỗi thời gian, dùng năm và tháng từ Calendar để phân biệt các năm.

Để sắp xếp nhóm thời gian đặt trước, tạo cột sau trong Bookings rồi chọn `lead_time_group` và **Sort by column → Thứ tự nhóm đặt trước**.

```dax
Thứ tự nhóm đặt trước =
SWITCH(Bookings[lead_time_group],
    "0–7", 1, "8–30", 2, "31–90", 3,
    "91–180", 4, "181–365", 5, ">365", 6
)
```

### 8.4. Thiết kế dashboard

**Trang 1 – Tổng quan**

| Visual | Trường/measure |
|---|---|
| Card | Số lượt đặt, Số lượt hủy, Tỷ lệ hủy, Số đêm TB |
| Column chart | Trục hotel, giá trị Số lượt đặt |
| Line chart | Năm/tháng từ Calendar, giá trị Số lượt đặt |
| Bar chart | Trục distribution_channel, giá trị Tỷ lệ hủy |
| Slicer | hotel, năm, tháng, season |

**Trang 2 – Hành vi đặt phòng**

| Visual | Trường/measure |
|---|---|
| Column chart | lead_time_group, Tỷ lệ hủy |
| Matrix | Hàng distribution_channel, cột hotel, giá trị Tỷ lệ hủy |
| Bar chart | guest_type, Tỷ lệ hủy |
| Bar chart | has_children, Số lượt đặt hoặc Số đêm TB |
| Slicer | hotel, season, guest_type |

Bật conditional formatting cho Matrix để tạo heatmap. Dùng nhãn và đơn vị rõ ràng. Với nhóm ít lượt như Undefined, hiển thị thêm số lượt để tránh diễn giải quá mức. Kiểm tra **Edit interactions** để bộ lọc tác động đúng biểu đồ. Có thể thêm nút đặt lại bộ lọc bằng bookmark.

### 8.5. Kiểm tra và bàn giao

- Xóa bộ lọc và đối chiếu 119.390 lượt, 44.224 lượt hủy, tỷ lệ 37,04% với notebook.
- Lọc riêng City Hotel và Resort Hotel, đối chiếu tỷ lệ hủy lần lượt khoảng 41,73% và 27,76%.
- Kiểm tra thứ tự tháng, nhóm ngày đặt trước, kiểu dữ liệu ngày và kết quả sau khi Refresh.
- Lưu `powerbi/Hotel_Booking_Dashboard.pbix`. Nộp kèm CSV đã xử lý hoặc hướng dẫn tạo CSV và cập nhật đường dẫn ở mục 8.2.
- Tệp .pbix cần được tạo và kiểm tra trong Power BI Desktop. Hướng dẫn này chưa xác nhận đã có dashboard .pbix.

## 9. Báo cáo và thuyết trình

- Báo cáo 5–8 trang gồm mục tiêu, nguồn dữ liệu, phương pháp xử lý, câu hỏi, kết quả, biểu đồ, phát hiện, đề xuất và hạn chế.
- Slide trình bày vấn đề, quy trình, các phát hiện chính, dashboard nếu có, kết luận và hướng phát triển.
- Khi trình bày, chạy thử notebook và kiểm tra dashboard với bộ lọc để số liệu thống nhất.

## 10. Phân công nhóm

Phân công dự kiến theo README ban đầu. Nhóm cập nhật nhiệm vụ và đóng góp thực tế trước khi nộp.

| Thành viên | Công việc dự kiến |
|---|---|
| Nguyễn Thuỳ Dương | Thu thập, kiểm tra và làm sạch dữ liệu |
| Nguyễn Bá Tiến | Phân tích Pandas, bảng tổng hợp và diễn giải |
| Quách Phương Thuý | Trực quan hóa, báo cáo và slide |
| Cả nhóm | Kiểm thử, hoàn thiện Power BI nếu thực hiện, thuyết trình |

Mỗi thành viên sử dụng tài khoản GitHub riêng và commit phần việc thực tế trong quá trình làm.

## 11. Checklist trước khi nộp

- [ ] Notebook chạy từ đầu đến cuối, lưu kết quả và có ít nhất 10 câu hỏi.
- [ ] Có hướng dẫn lấy dữ liệu gốc và giải thích cách xử lý dữ liệu.
- [ ] Có ít nhất 5 biểu đồ có tiêu đề, nhãn và nhận xét dựa trên số liệu.
- [ ] Có ít nhất 3 phát hiện, đề xuất và hạn chế.
- [ ] Có báo cáo 5–8 trang và slide.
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
