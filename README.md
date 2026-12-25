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

## 4. Cài đặt và chạy Python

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

## 5. Quy trình xử lý dữ liệu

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

## 6. Câu hỏi nghiên cứu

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

## 7. Kết quả nổi bật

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

## 8. Power BI

Nhóm đã xây dựng dashboard Power BI gồm ba trang: Tổng quan kinh doanh, Phân tích hủy phòng và Hành vi khách hàng, sử dụng dữ liệu đã được tiền xử lý bằng Python.

Power BI là phần **tùy chọn** theo đề bài. Dashboard cần sử dụng dữ liệu đã xử lý bằng Python, có KPI, biểu đồ, bộ lọc tương tác và số liệu khớp notebook. Đề bài cho phép cộng tối đa 1 điểm, tổng điểm cuối cùng tối đa 10.

### 8.1. Chuẩn bị nguồn

1. Dùng `data/hotel_bookings_cleaned.csv`. Có thể chạy TV1 để xuất lại CSV và chọn đúng vị trí tệp.
2. Mở Power BI Desktop, chọn **Get data → Text/CSV**, chọn CSV đã xử lý.
3. Chọn **Transform Data**. Đổi tên bảng thành `Bookings`.
4. Đặt `arrival_date` thành Date, `is_canceled`, `lead_time`, `total_nights` và `total_guests` thành Whole Number nếu có. Đặt `adr` thành Decimal Number. Các cột hotel, country, market_segment và deposit_type là Text. `agent` và `company` có thể đặt Text để giữ mã định danh. Tạo cột còn thiếu theo mục 8.3.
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

Định dạng **Tỷ lệ hủy** là Percentage với 2 chữ số thập phân. Định dạng số lượt là số nguyên có dấu phân cách hàng nghìn. Measure chia tổng số lượt hủy cho tổng số lượt trong ngữ cảnh bộ lọc.

Nếu cần biểu đồ theo thời gian liên tục, tạo bảng ngày bằng **New table**.

```dax
Calendar = CALENDAR(
    DATE(YEAR(MIN(Bookings[arrival_date])), MONTH(MIN(Bookings[arrival_date])), 1),
    EOMONTH(MAX(Bookings[arrival_date]), 0)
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

Tạo thêm các cột trong Calendar bằng **New column**.

```dax
NămTháng = YEAR(Calendar[Date]) * 100 + MONTH(Calendar[Date])
```

```dax
Mùa = SWITCH(TRUE(),
    MONTH(Calendar[Date]) IN {3,4,5}, "Xuân",
    MONTH(Calendar[Date]) IN {6,7,8}, "Hạ",
    MONTH(Calendar[Date]) IN {9,10,11}, "Thu",
    "Đông"
)
```

Tạo measure trung bình tháng cho câu 1. Dùng mùa từ Calendar để số tháng quan sát gồm cả tháng không có lượt trong khách sạn đang lọc.

```dax
Lượt TB mỗi tháng = DIVIDE([Số lượt đặt], DISTINCTCOUNT(Calendar[NămTháng]))
```

Nếu CSV thiếu các cột dẫn xuất sau, tạo bằng **New column** trong Bookings.

```dax
total_nights = Bookings[stays_in_weekend_nights] + Bookings[stays_in_week_nights]
```

```dax
lead_time_group = SWITCH(TRUE(),
    Bookings[lead_time] <= 7, "0–7",
    Bookings[lead_time] <= 30, "8–30",
    Bookings[lead_time] <= 90, "31–90",
    Bookings[lead_time] <= 180, "91–180",
    Bookings[lead_time] <= 365, "181–365",
    ">365"
)
```

```dax
guest_type = IF(Bookings[is_repeated_guest] = 1, "Quay lại", "Mới")
```

```dax
previous_cancel_group = IF(Bookings[previous_cancellations] > 0,
    "Từng hủy", "Chưa ghi nhận hủy")
```

Để sắp xếp nhóm thời gian đặt trước, tạo cột sau trong Bookings rồi chọn `lead_time_group` và **Sort by column → Thứ tự nhóm đặt trước**.

```dax
Thứ tự nhóm đặt trước =
SWITCH(TRUE(),
    Bookings[lead_time] <= 7, 1,
    Bookings[lead_time] <= 30, 2,
    Bookings[lead_time] <= 90, 3,
    Bookings[lead_time] <= 180, 4,
    Bookings[lead_time] <= 365, 5,
    6
)
```

### 8.4. Thiết kế dashboard

Tạo thêm các measure sau bằng **New measure** để đối chiếu các câu hỏi.

```dax
Đêm dự kiến = SUM(Bookings[total_nights])
```

```dax
Đêm gắn với lượt hủy = CALCULATE([Đêm dự kiến], Bookings[is_canceled] = 1)
```

```dax
Tỷ trọng đêm hủy = DIVIDE([Đêm gắn với lượt hủy], [Đêm dự kiến], 0)
```

```dax
ADR trung vị = CALCULATE(MEDIAN(Bookings[adr]), Bookings[adr] >= 0)
```

```dax
Tỷ trọng lượt đặt = DIVIDE([Số lượt đặt],
    CALCULATE([Số lượt đặt], ALLSELECTED(Bookings[market_segment])), 0)
```

```dax
Tỷ trọng lượt hủy = DIVIDE([Số lượt hủy],
    CALCULATE([Số lượt hủy], ALLSELECTED(Bookings[market_segment])), 0)
```

Định dạng các tỷ trọng thành Percentage. Với câu 5, lọc `reservation_status = Check-Out`, `is_canceled = 0` và loại country trống hoặc Unknown. Chọn top 10 quốc gia theo tổng lượt của cả hai khách sạn. Với câu 7, lọc `is_canceled = 0` và ADR không âm riêng cho hình ADR.

**Trang 1 – Tổng quan kinh doanh**

| Visual     | Nội dung                              |
| ---------- | ------------------------------------------------ |
| Card       | Số lượt đặt, Số lượt hủy, Tỷ lệ hủy, Số lượt không hủy|
| Line chart | Xu hướng đặt phòng theo tháng  |
| Clustered Column Chart | Lượt đặt trung bình mỗi tháng theo mùa |
| Line chart | ADR trung vị theo mùa và loại khách sạn      |

**Trang 2 – Hủy phòng**

| Visual            | Nội dung                                      |
| ----------------- | ------------------------------------------------------ |
| Clustered column  | Tỷ lệ hủy theo thời gian đặt trước             |
| Matrix có màu nền | Tỷ lệ hủy và số lượt đặt theo loại đặt cọc      |
| Clustered Bar Chart | Tỷ trọng lượt đặt và lượt hủy theo phân khúc thị trường |
| Stacked Column Chart | Số đêm dự kiến theo khách sạn và trạng thái đặt phòng  |

**Trang 3 – Hành vi khách**

| Visual            | Nội dung                                                        |
| ----------------- | -------------------------------------------------------------------------- |
| Clustered Bar Chart | Top 10 quốc gia có nhiều lượt hoàn tất lưu trú               |
| Python Visual – Boxplot | Phân bố ADR theo phân khúc thị trường |
| Python Visual – Boxplot | Phân bố số đêm dự kiến theo phân khúc thị trường|
| Matrix | Tỷ lệ hủy và số lượt đặt theo nhóm khách và lịch sử hủy|
| Clustered Column Chart | Tỷ lệ hủy theo số yêu cầu đặc biệt |

Boxplot có thể dùng visual phù hợp trong Power BI hoặc xem hai hình đã tạo trong notebook. Để đối chiếu câu 7, giữ nguyên quy tắc lọc và kiểm tra số lượt theo phân khúc.

Thêm **Slicer** cho hotel, arrival_date và mùa. Dùng **Edit interactions** để kiểm tra bộ lọc. Sắp xếp mùa theo thứ tự muốn trình bày và nhóm thời gian đặt trước theo mục 8.3. Khi so sánh nhóm ít lượt, hiển thị thêm Số lượt đặt. Số đêm của lượt hủy là số đêm dự kiến, chưa cho biết phòng có được bán lại hay không.

**File dashboard:**
[Hotel_Booking_Dashboard.pbix](powerbi/Hotel_Booking_Dashboard.pbix)

### 8.5. Kiểm tra và bàn giao

- Xóa bộ lọc và đối chiếu 119.390 lượt, 44.224 lượt hủy, tỷ lệ 37,04% với notebook.
- Lọc riêng City Hotel và Resort Hotel, đối chiếu tỷ lệ hủy lần lượt khoảng 41,73% và 27,76%.
- Kiểm tra thứ tự tháng, nhóm ngày đặt trước, kiểu dữ liệu ngày và kết quả sau khi Refresh.
- Lưu `powerbi/Hotel_Booking_Dashboard.pbix`. Nộp kèm CSV đã xử lý hoặc hướng dẫn tạo CSV và cập nhật đường dẫn ở mục 8.2.

### 8.6. Cấu hình Python trong Power BI

Hai biểu đồ Boxplot tại trang Hành vi khách hàng sử dụng
Python Visual để thể hiện:

- Phân bố ADR theo phân khúc khách hàng.
- Phân bố số đêm lưu trú theo phân khúc khách hàng.

#### Bước 1. Cài đặt thư viện Python

```bash
pip install pandas numpy matplotlib seaborn
```

#### Bước 2. Cấu hình Python trong Power BI Desktop

- Truy cập File → Options and settings → Options.
- Chọn Python scripting.
- Chọn đường dẫn đến môi trường Python đã cài đặt các thư viện.
- Nhấn OK để lưu cấu hình.

#### Bước 3. Kiểm tra biểu đồ

- Mở file Hotel_Booking_Dashboard.pbix.
- Nhấn Refresh để cập nhật dữ liệu.
- Truy cập trang Hành vi khách hàng.
- Kiểm tra hai biểu đồ Boxplot hiển thị đầy đủ và không báo lỗi.

**Lưu ý:** Hai biểu đồ Python Visual phụ thuộc vào môi trường
Python trên máy sử dụng. Người dùng cần cấu hình đúng môi trường
để đảm bảo khả năng tái lập dashboard.

## 9. Báo cáo và thuyết trình

- [Báo cáo nhóm](reports/BTL_Nhom7_DATASET2.pdf) trình bày kết quả dự án. Yêu cầu báo cáo 5–8 trang cần được đối chiếu với quy định tính trang của giảng viên.
- [Slide trình bày](reports/Ph%C3%A2n%20t%C3%ADch%20d%E1%BB%AF%20li%E1%BB%87u%20%C4%91%E1%BA%B7t%20ph%C3%B2ng%20kh%C3%A1ch%20s%E1%BA%A1n%20%E2%80%93%20Nh%C3%B3m%207.pdf) tóm tắt dự án. Khi trình bày, chọn các phát hiện chính và hạn chế.
- Khi trình bày, đối chiếu số liệu báo cáo với notebook và biểu đồ.

## 10. Phân công nhóm

| Thành viên                 | Công việc thực hiện                                       |
| -------------------------- | --------------------------------------------------------- |
| A53829 - Nguyễn Thuỳ Dương | Thu thập, kiểm tra và làm sạch dữ liệu                    |
| A53556 - Nguyễn Bá Tiến    | Phân tích Pandas, bảng tổng hợp và diễn giải              |
| A55019 - Quách Phương Thuý | Trực quan hóa, báo cáo và slide                           |
| Cả nhóm                    | Kiểm thử, hoàn thiện Power BI nếu thực hiện, thuyết trình |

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

