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
│   └── hotel_bookings.csv
├── notebooks/
│   ├── thu_thap_va_tien_xu_ly.ipynb
│   ├── Phan_tich.ipynb
│   └── Hotel_Booking_Analysis.ipynb  # Bản phân tích liền mạch trước đây
├── outputs/
│   ├── hotel_bookings_cleaned.csv  # CSV đã xử lý đã có trong kho
│   ├── hotel_bookings_clean.csv   # Có thể dùng nếu đã tạo
│   ├── summary_tables/            # Sinh khi chạy Phan_tich
│   └── charts/                    # 10 biểu đồ PNG
└── powerbi/
    └── Hotel_Booking_Dashboard.pbix # Khi nhóm hoàn thiện Power BI
```

Bộ 10 câu hỏi hiện tại nằm trong `notebooks/Phan_tich.ipynb`. Notebook liền mạch `Hotel_Booking_Analysis.ipynb` là bản trước đây. Notebook phân tích hiện tạo bảng và biểu đồ trực tiếp.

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

Tải `hotel_bookings.csv` từ nguồn ở mục 2 nếu chưa có và đặt trong `data/`. Chạy các notebook theo thứ tự

1. **Tiền xử lý** chạy `notebooks/thu_thap_va_tien_xu_ly.ipynb` để kiểm tra và xuất CSV đã xử lý. Vị trí xuất phụ thuộc thư mục chạy notebook.
2. **Phân tích** chạy `notebooks/Phan_tich.ipynb` để trả lời 10 câu, kiểm tra tổng, xuất bảng vào `outputs/summary_tables/` và hình vào `outputs/charts/`.
3. Nếu đã có CSV đã xử lý, có thể chạy thẳng notebook phân tích. Notebook tìm các tên và vị trí CSV được liệt kê trong ô nạp dữ liệu. Khi chưa có CSV đã xử lý, notebook có thể đọc `data/hotel_bookings.csv`.

Có thể mở Jupyter từ thư mục gốc hoặc `notebooks/`. Khi thay dữ liệu, chạy lại các bước theo thứ tự. CSV và kết quả có thể dùng tiếp trong Power BI.

## 5. Quy trình xử lý dữ liệu

1. Đọc CSV bằng `pd.read_csv()`, kiểm tra `shape`, `head()`, `tail()`, `info()`, `describe()` và `isna().sum()`.
2. Kiểm tra `duplicated()`. Có 31.994 dòng giống hệt dòng đã xuất hiện. Dữ liệu không có mã đặt phòng duy nhất nên giữ các dòng này để tránh loại nhầm lượt đặt độc lập.
3. Có 4 giá trị thiếu ở `children`. Notebook tạm thay bằng 0 và lưu cờ `children_missing`. TV1 dùng nhãn Unknown cho country thiếu và 0 cho mã agent, company thiếu. Các mã này cần được diễn giải thận trọng.
4. Kiểm tra ngày không hợp lệ, số khách/đêm âm, số khách hoặc số đêm bằng 0, ADR âm và trạng thái hủy. Các dòng có dấu hiệu bất thường được thống kê để xem xét, không tự động xóa chỉ vì giá trị cực đoan.
5. Tạo biến mới bằng Pandas và xuất CSV UTF-8 có BOM để Power BI đọc tiếng Việt.

| Biến dẫn xuất         | Cách tính                                                          |
| --------------------- | ------------------------------------------------------------------ |
| total_nights          | stays_in_weekend_nights + stays_in_week_nights                     |
| total_guests          | adults + children + babies                                         |
| arrival_date          | Ghép năm, tháng, ngày dự kiến đến                                  |
| arrival_month_num     | Ánh xạ tên tháng thành số 1–12                                     |
| season                | Đông (12–2), Xuân (3–5), Hạ (6–8), Thu (9–11)                      |
| lead_time_group       | Chia khoảng ngày đặt trước bằng pd.cut()                           |
| guest_type            | Mới hoặc Quay lại theo is_repeated_guest                           |
| is_family             | 1 nếu children hoặc babies lớn hơn 0                               |
| previous_cancel_group | Từng hủy nếu previous_cancellations > 0, còn lại chưa ghi nhận hủy |

Sau xử lý vẫn có 119.390 dòng. Notebook phân tích tạo lại season, lead_time_group, guest_type và previous_cancel_group từ các cột nguồn. Quy ước mùa theo Bắc bán cầu. Câu 1 chia tổng lượt theo mùa cho số tháng lịch được quan sát trong mùa, gồm cả tháng có 0 lượt tại một khách sạn.

## 6. Câu hỏi nghiên cứu

| STT | Câu hỏi                                                                        | Phương pháp                                                      | Biểu đồ          |
| --: | ------------------------------------------------------------------------------ | ---------------------------------------------------------------- | ---------------- |
|   1 | Lượt đặt trung bình mỗi tháng và mùa khác nhau thế nào giữa hai khách sạn?     | Đếm theo tháng-năm, chia tổng theo mùa cho số tháng quan sát     | Đường            |
|   2 | Tỷ lệ hủy thay đổi thế nào theo thời gian đặt trước ở từng khách sạn?          | cut, groupby, pivot                                              | Cột nhóm         |
|   3 | Tỷ lệ hủy khác nhau thế nào theo loại đặt cọc ở từng khách sạn?                | groupby, pivot, kiểm tra số lượt và số hủy của Non Refund        | Heatmap          |
|   4 | Phân khúc nào đóng góp nhiều lượt hủy nhất, có tương xứng với quy mô không?    | So tỷ trọng lượt đặt và lượt hủy theo market_segment             | Cột so tỷ trọng  |
|   5 | Khách thực đến chủ yếu từ quốc gia nào, cơ cấu hai khách sạn khác nhau ra sao? | Lọc Check-Out không hủy, top 10 chung và tỷ trọng theo khách sạn | Cột ngang top 10 |
|   6 | ADR biến động thế nào theo mùa và khách sạn?                                   | Lọc ADR không âm, groupby, median                                | Đường            |
|   7 | ADR và số đêm của lượt không hủy khác nhau thế nào giữa các phân khúc?         | Lọc không hủy, thống kê ADR và total_nights theo market_segment  | Boxplot          |
|   8 | Khách mới và quay lại hủy khác nhau thế nào khi xét lịch sử hủy?               | where, groupby, pivot                                            | Heatmap          |
|   9 | Bao nhiêu đêm dự kiến gắn với lượt hủy ở mỗi khách sạn?                        | groupby, sum theo hotel và is_canceled                           | Cột chồng        |
|  10 | Tỷ lệ hủy thay đổi thế nào theo số yêu cầu đặc biệt?                           | groupby, size, mean                                              | Cột              |

Notebook có mã, bảng, biểu đồ và nhận xét cho từng câu. Tỷ lệ hủy bằng số lượt hủy chia tổng lượt trong nhóm. Câu 5 loại quốc gia thiếu khỏi mẫu số và đếm riêng số lượt thiếu. Câu 7 ẩn điểm ngoại lệ trên hình để dễ đọc, dữ liệu vẫn được giữ trong thống kê. Các tỷ trọng trong CSV ở dạng 0–1.

## 7. Kết quả nổi bật

- City Hotel có 79.330 lượt, Resort Hotel có 40.060 lượt. Tỷ lệ hủy chung là 37,04%.
- Online TA có 20.739 lượt hủy, chiếm khoảng 46,90% tổng lượt hủy và 47,30% tổng lượt đặt. Groups có tỷ trọng hủy khoảng 27,35%, cao hơn tỷ trọng đặt 16,59%.
- Non Refund có tỷ lệ hủy khoảng 99,81% tại City Hotel và 95,99% tại Resort Hotel. Cần kiểm tra chính sách và cách ghi nhận trước khi diễn giải.
- ADR trung vị mùa Hạ khoảng 111,60 tại City Hotel và 153,00 tại Resort Hotel, cao nhất trong các mùa ở cả hai khách sạn.
- City Hotel có 101.103 đêm dự kiến gắn với lượt hủy, Resort Hotel có 53.114 đêm. Chưa thể xác định số đêm thực sự mất vì phòng có thể được bán lại.
- Nhóm không có yêu cầu đặc biệt có tỷ lệ hủy 47,72%, nhóm có một yêu cầu là 22,02%.

Có thể theo dõi nhu cầu theo mùa để lập kế hoạch nhân sự, theo dõi tỷ lệ hủy theo phân khúc và thời gian đặt trước, đồng thời kiểm tra các nhóm có tỷ lệ hủy cao. Các đề xuất cần được kiểm chứng. Dữ liệu chỉ phản ánh hai khách sạn trong giai đoạn thu thập, chưa cho biết công suất phòng hay tất cả yếu tố gây nhiễu. ADR âm được loại riêng khỏi phép tính giá. Cần xem số lượt của nhóm khi diễn giải các tỷ lệ cao.

## 8. Power BI

Power BI là phần **tùy chọn** theo đề bài. Dashboard cần sử dụng dữ liệu đã xử lý bằng Python, có KPI, biểu đồ, bộ lọc tương tác và số liệu khớp notebook. Đề bài cho phép cộng tối đa 1 điểm, tổng điểm cuối cùng tối đa 10.

### 8.1. Chuẩn bị nguồn

1. Dùng `outputs/hotel_bookings_cleaned.csv` hoặc `outputs/hotel_bookings_clean.csv` nếu đã tạo. Có thể chạy TV1 để xuất lại CSV và chọn đúng vị trí tệp.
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

| Visual     | Trường và measure                                |
| ---------- | ------------------------------------------------ |
| Card       | Số lượt đặt, Số lượt hủy, Tỷ lệ hủy              |
| Line chart | Calendar[NămTháng], Số lượt đặt, chú giải hotel  |
| Line chart | Calendar[Mùa], Lượt TB mỗi tháng, chú giải hotel |
| Line chart | Calendar[Mùa], ADR trung vị, chú giải hotel      |

**Trang 2 – Hủy phòng**

| Visual            | Trường và measure                                      |
| ----------------- | ------------------------------------------------------ |
| Clustered column  | lead_time_group, Tỷ lệ hủy, chú giải hotel             |
| Matrix có màu nền | deposit_type theo hotel, Tỷ lệ hủy và Số lượt đặt      |
| Clustered column  | market_segment, Tỷ trọng lượt đặt và Tỷ trọng lượt hủy |
| Stacked column    | hotel, Đêm dự kiến, chú giải is_canceled               |

**Trang 3 – Hành vi khách**

| Visual            | Trường và measure                                                          |
| ----------------- | -------------------------------------------------------------------------- |
| Bar chart         | country, số lượt Check-Out không hủy, chú giải hotel, top 10               |
| Boxplot           | market_segment, ADR và total_nights trên hai hình riêng cho lượt không hủy |
| Matrix có màu nền | guest_type theo previous_cancel_group, Tỷ lệ hủy                           |
| Column chart      | total_of_special_requests, Tỷ lệ hủy                                       |

Boxplot có thể dùng visual phù hợp trong Power BI hoặc xem hai hình đã tạo trong notebook. Để đối chiếu câu 7, giữ nguyên quy tắc lọc và kiểm tra số lượt theo phân khúc.

Thêm **Slicer** cho hotel, arrival_date và mùa. Dùng **Edit interactions** để kiểm tra bộ lọc. Sắp xếp mùa theo thứ tự muốn trình bày và nhóm thời gian đặt trước theo mục 8.3. Khi so sánh nhóm ít lượt, hiển thị thêm Số lượt đặt. Số đêm của lượt hủy là số đêm dự kiến, chưa cho biết phòng có được bán lại hay không.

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

| Thành viên                 | Công việc dự kiến                                         |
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
