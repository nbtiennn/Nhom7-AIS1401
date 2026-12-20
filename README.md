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

```text
Nhom7-AIS1401/
├── README.md
├── requirements.txt
├── data/
│   └── hotel_bookings.csv          # Tải theo hướng dẫn
├── notebooks/
│   ├── 01_TV1_Tien_xu_ly.ipynb
│   ├── 02_TV2_Phan_tich.ipynb
│   └── 03_TV3_Truc_quan_hoa_va_bao_cao.ipynb
├── outputs/                       # Sinh khi chạy notebook
│   ├── hotel_bookings_clean.csv
│   ├── summary_tables/
│   ├── charts/
│   └── Bao_cao_tom_tat.md
└── powerbi/
    └── Hotel_Booking_Dashboard.pbix # Khi nhóm hoàn thiện Power BI
```

Notebook `Hotel_Booking_Analysis.ipynb` là bản phân tích liền mạch trước khi chia việc. Quy trình hiện tại sử dụng ba notebook TV1 → TV2 → TV3.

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

Tải `hotel_bookings.csv` từ nguồn ở mục 2, đặt trong `data/` hoặc thư mục gốc. Mở và chọn Run All lần lượt theo thứ tự

1. **TV1** đọc, kiểm tra, tạo biến và xuất `outputs/hotel_bookings_clean.csv`.
2. **TV2** đọc CSV đã xử lý, trả lời 10 câu hỏi bằng Pandas, kiểm tra tổng và xuất các bảng vào `outputs/summary_tables/`.
3. **TV3** đọc các bảng của TV2, xuất 10 biểu đồ vào `outputs/charts/` và báo cáo tóm tắt.

Có thể mở Jupyter từ thư mục gốc hoặc `notebooks/`. Khi thay dữ liệu, chạy lại theo thứ tự trên. CSV và kết quả sinh ra có thể dùng tiếp trong Power BI.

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
| previous_cancel_group | Từng hủy nếu previous_cancellations > 0, còn lại chưa ghi nhận hủy |

Sau xử lý vẫn có 119.390 dòng. Quy ước mùa theo Bắc bán cầu. Số lượt theo tháng/mùa được gộp qua các năm và chưa chuẩn hóa theo thời gian quan sát.

## 6. Câu hỏi nghiên cứu

| STT | Câu hỏi | Phương pháp | Biểu đồ |
|---:|---|---|---|
| 1 | Nhu cầu đặt phòng của City Hotel và Resort Hotel biến động theo tháng, năm và mùa thế nào? | Grouper, groupby, size | Đường |
| 2 | Mối liên hệ giữa thời gian đặt trước và tỷ lệ hủy có khác nhau giữa hai khách sạn không? | cut, groupby, pivot | Cột nhóm |
| 3 | Tỷ lệ hủy thay đổi thế nào theo loại đặt cọc tại từng khách sạn? | groupby, pivot | Heatmap |
| 4 | Kênh nào đóng góp nhiều lượt hủy nhất và tỷ lệ hủy có tương xứng với quy mô đặt phòng? | agg, sum, mean | Cột so sánh tỷ trọng |
| 5 | Phân khúc thị trường nào có nhiều lượt đặt nhất và phân khúc nào có tỷ lệ hủy thấp nhất? | groupby, agg, sort_values | Scatter |
| 6 | ADR biến động theo mùa và loại khách sạn thế nào? | loc, groupby, median | Đường |
| 7 | Bao nhiêu đêm dự kiến gắn với lượt đặt bị hủy và khách sạn nào có tỷ trọng cao hơn? | groupby, sum, unstack | Cột chồng |
| 8 | Khách mới và quay lại có tỷ lệ hủy khác nhau thế nào khi xét lịch sử hủy? | where, groupby, pivot | Heatmap |
| 9 | Lượt đặt có trẻ em/trẻ sơ sinh khác nhóm còn lại về số đêm và loại phòng dự kiến thế nào? | groupby, crosstab | Cột chồng |
| 10 | Tỷ lệ hủy thay đổi ra sao theo số yêu cầu đặc biệt? | groupby, size, mean | Cột |

Notebook có mã, bảng kết quả, biểu đồ và nhận xét cho từng câu. Tỷ lệ hủy được tính bằng số lượt hủy chia tổng lượt trong nhóm.

## 7. Kết quả nổi bật

- City Hotel có 79.330 lượt, Resort Hotel có 40.060 lượt. Tỷ lệ hủy chung là 37,04%.
- Kênh TA/TO có 97.870 lượt đặt và 40.152 lượt hủy, tương ứng tỷ lệ hủy 41,03%. Direct có tỷ lệ hủy 17,46%.
- Online TA là phân khúc có nhiều lượt nhất với 56.477 lượt. Trong các phân khúc có ít nhất 1.000 lượt, Direct có tỷ lệ hủy thấp nhất, khoảng 15,34%.
- City Hotel có 101.103 đêm dự kiến gắn với lượt hủy, Resort Hotel có 53.114 đêm. Chưa thể xác định số đêm thực sự mất vì phòng có thể được bán lại.
- Nhóm không có yêu cầu đặc biệt có tỷ lệ hủy 47,72%, nhóm có một yêu cầu là 22,02%. Có thể khảo sát thêm đặc điểm khách trước khi áp dụng biện pháp xác nhận.

Có thể theo dõi nhu cầu theo mùa để lập kế hoạch nhân sự, theo dõi tỷ lệ hủy theo kênh và thời gian đặt trước, đồng thời kiểm tra các nhóm có tỷ lệ hủy cao. Các đề xuất cần được kiểm chứng. Dữ liệu chỉ phản ánh hai khách sạn trong giai đoạn thu thập, chưa cho biết công suất phòng hay tất cả yếu tố gây nhiễu. ADR âm được loại riêng khỏi câu phân tích giá. Với câu 5, ngưỡng 1.000 lượt giúp hạn chế diễn giải nhóm rất nhỏ.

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

Tạo thêm các measure sau bằng **New measure** để đối chiếu câu 4, 6 và 7.

```dax
Đêm dự kiến = SUM(Bookings[total_nights])
```

```dax
Đêm gắn với lượt hủy =
CALCULATE([Đêm dự kiến], Bookings[is_canceled] = 1)
```

```dax
Tỷ trọng đêm hủy = DIVIDE([Đêm gắn với lượt hủy], [Đêm dự kiến], 0)
```

```dax
ADR trung vị = CALCULATE(MEDIAN(Bookings[adr]), Bookings[adr] >= 0)
```

Định dạng Tỷ trọng đêm hủy và Tỷ lệ hủy thành Percentage. Với câu 8, cột `previous_cancel_group` trong CSV phân biệt từng hủy và chưa ghi nhận hủy. Với câu 9, dùng `reserved_room_type` cho loại phòng dự kiến.

**Trang 1 – Tổng quan kinh doanh**

| Visual | Trường và measure |
|---|---|
| Card | Số lượt đặt, Số lượt hủy, Tỷ lệ hủy |
| Line chart | Ngày đến theo tháng và năm, Số lượt đặt |
| Line chart | season, ADR trung vị, chú giải hotel |
| Scatter chart | market_segment làm nhóm, Số lượt đặt và Tỷ lệ hủy |

**Trang 2 – Hủy phòng**

| Visual | Trường và measure |
|---|---|
| Clustered column | lead_time_group, Tỷ lệ hủy, chú giải hotel |
| Matrix có màu nền | deposit_type theo hotel, Tỷ lệ hủy |
| Bar chart | distribution_channel, Số lượt hủy và Số lượt đặt |
| Stacked column | hotel, total_nights tổng hợp theo is_canceled |

**Trang 3 – Hành vi khách**

| Visual | Trường và measure |
|---|---|
| Matrix có màu nền | guest_type theo previous_cancel_group, Tỷ lệ hủy |
| Matrix | has_children theo reserved_room_type, Số lượt đặt |
| Column chart | has_children, Số đêm TB |
| Column chart | total_of_special_requests, Tỷ lệ hủy |

Thêm **Slicer** cho hotel, arrival_date và season. Dùng **Edit interactions** để kiểm tra bộ lọc. Sắp xếp mùa theo thứ tự muốn trình bày và nhóm thời gian đặt trước theo mục 8.3. Khi so sánh nhóm ít lượt, hiển thị thêm Số lượt đặt. Số đêm của lượt hủy là số đêm dự kiến, chưa cho biết phòng có được bán lại hay không.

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
