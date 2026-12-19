# PHÂN TÍCH DỮ LIỆU ĐẶT PHÒNG KHÁCH SẠN (HOTEL BOOKING DEMAND)

> **Học phần:** AIS1401 – Lập trình Khoa học Dữ liệu  
> **Nhóm:** 07  
> **Đề tài:** Đề 2 – Hotel Booking Demand  
> **Ngôn ngữ lập trình:** Python  
> **Thư viện chính:** Pandas, NumPy, Matplotlib, Seaborn  
> **Trạng thái:** Đang thực hiện

---

## 1. Giới thiệu đề tài

Trong lĩnh vực kinh doanh khách sạn, dữ liệu đặt phòng phản ánh nhu cầu lưu trú, đặc điểm khách hàng, kênh phân phối và hành vi hủy đặt phòng. Việc phân tích dữ liệu lịch sử giúp khách sạn hiểu rõ hơn về tình hình đặt phòng, nhận diện những nhóm đặt phòng có tỷ lệ hủy cao và hỗ trợ quá trình lập kế hoạch kinh doanh.

Dự án sử dụng bộ dữ liệu **Hotel Booking Demand** để thực hiện quy trình phân tích dữ liệu bằng Python. Nhóm tập trung khám phá dữ liệu, xử lý dữ liệu thiếu và dữ liệu không hợp lệ, xây dựng các biến phục vụ phân tích, sử dụng Pandas để trả lời các câu hỏi nghiên cứu và trực quan hóa kết quả.

Hai loại hình khách sạn được xem xét trong bộ dữ liệu là:

- **City Hotel:** Khách sạn thành phố.
- **Resort Hotel:** Khách sạn nghỉ dưỡng.

Phạm vi dự án là phân tích khám phá dữ liệu (Exploratory Data Analysis – EDA). Các mối liên hệ được tìm thấy thể hiện xu hướng hoặc tương quan trong dữ liệu, không mặc nhiên chứng minh quan hệ nhân quả.

## 2. Mục tiêu nghiên cứu

Dự án hướng đến các mục tiêu sau:

1. Tìm hiểu cấu trúc, ý nghĩa và chất lượng của bộ dữ liệu Hotel Booking Demand.
2. Thực hiện làm sạch dữ liệu: kiểm tra kiểu dữ liệu, giá trị thiếu, bản ghi trùng lặp và giá trị bất hợp lý.
3. Tạo thêm các biến có ích cho việc phân tích hành vi đặt phòng.
4. Phân tích số lượng đặt phòng theo loại khách sạn, thời gian và các đặc điểm đặt phòng.
5. Khảo sát tỷ lệ hủy đặt phòng và sự khác biệt giữa các nhóm dữ liệu.
6. Trực quan hóa kết quả bằng các biểu đồ phù hợp.
7. Đưa ra nhận xét, kết luận, đề xuất và nêu giới hạn của phân tích.

## 3. Câu hỏi nghiên cứu

Nhóm triển khai tối thiểu 10 câu hỏi phân tích sau:

| STT | Câu hỏi nghiên cứu | Phương pháp dự kiến |
|---:|---|---|
| 1 | Số lượng đặt phòng của City Hotel và Resort Hotel khác nhau như thế nào? | `groupby()`, `size()`, `sort_values()` |
| 2 | Tỷ lệ đặt phòng bị hủy trên toàn bộ dữ liệu là bao nhiêu? | `value_counts()`, `mean()` |
| 3 | Tỷ lệ hủy của City Hotel và Resort Hotel có khác biệt không? | `groupby()`, `agg()` |
| 4 | Những tháng nào có số lượng đặt phòng cao và thấp nhất? | `groupby()`, `value_counts()`, sắp xếp tháng |
| 5 | Nhu cầu đặt phòng phân bố như thế nào giữa các mùa? | Tạo biến mùa, `groupby()` |
| 6 | Thời gian đặt trước (`lead_time`) liên quan như thế nào đến tỷ lệ hủy? | Chia nhóm bằng `pd.cut()`, `groupby()` |
| 7 | Khách thường lưu trú bao nhiêu đêm? Có khác biệt giữa hai loại khách sạn không? | Thống kê mô tả, `value_counts()`, `groupby()` |
| 8 | Tỷ lệ hủy thay đổi như thế nào theo kênh phân phối đặt phòng? | `groupby()`, `pivot_table()` |
| 9 | Đặt phòng có trẻ em/trẻ sơ sinh có đặc điểm gì so với nhóm không có trẻ em? | Lọc dữ liệu, tạo biến nhóm, `groupby()` |
| 10 | Khách quay lại và khách mới có tỷ lệ hủy khác nhau không? | `groupby()`, `agg()` |

Các câu hỏi có thể được điều chỉnh sau khi kiểm tra dữ liệu thực tế, nhưng cần bảo đảm có ít nhất 10 nội dung phân tích và sử dụng các thao tác Pandas theo yêu cầu bài tập.

## 4. Nguồn dữ liệu

- **Tên bộ dữ liệu:** Hotel Booking Demand
- **Nguồn tham khảo:** [Hotel Booking Demand – Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- **Tệp dữ liệu chính:** `hotel_bookings.csv`
- **Định dạng:** CSV
- **Đơn vị quan sát:** Một bản ghi đặt phòng.
- **Các nhóm thông tin chính:** thông tin khách sạn, thời gian đặt và đến, thời gian lưu trú, số lượng khách, kênh đặt phòng, thông tin khách hàng và trạng thái hủy.

### Một số biến quan trọng

| Biến | Ý nghĩa |
|---|---|
| `hotel` | Loại khách sạn: City Hotel hoặc Resort Hotel |
| `is_canceled` | Trạng thái hủy đặt phòng (1: hủy, 0: không hủy) |
| `lead_time` | Số ngày từ khi đặt phòng đến ngày đến |
| `arrival_date_year` | Năm khách dự kiến đến |
| `arrival_date_month` | Tháng khách dự kiến đến |
| `arrival_date_day_of_month` | Ngày trong tháng khách dự kiến đến |
| `stays_in_weekend_nights` | Số đêm lưu trú cuối tuần |
| `stays_in_week_nights` | Số đêm lưu trú trong tuần |
| `adults` | Số người lớn |
| `children` | Số trẻ em |
| `babies` | Số trẻ sơ sinh |
| `country` | Quốc gia xuất phát của khách |
| `market_segment` | Phân khúc thị trường |
| `distribution_channel` | Kênh phân phối |
| `is_repeated_guest` | Khách đã từng lưu trú/đặt phòng trước đó theo định nghĩa của bộ dữ liệu |
| `previous_cancellations` | Số lần hủy trước đó |
| `booking_changes` | Số lần thay đổi đặt phòng |
| `deposit_type` | Loại hình đặt cọc |
| `customer_type` | Loại khách hàng |
| `reservation_status` | Trạng thái đặt phòng |
| `reservation_status_date` | Ngày cập nhật trạng thái đặt phòng |

> Nhóm cần đối chiếu mô tả biến với dữ liệu gốc trước khi diễn giải. Không suy diễn ý nghĩa của mã số hoặc giá trị phân loại nếu chưa kiểm tra tài liệu dữ liệu.

## 5. Quy trình thực hiện

### Bước 1 – Thu thập và khám phá dữ liệu

- Đọc tệp CSV bằng `pandas.read_csv()`.
- Kiểm tra số dòng, số cột bằng `shape`.
- Xem các bản ghi đầu/cuối bằng `head()`, `tail()`.
- Kiểm tra kiểu dữ liệu bằng `info()`, `dtypes`.
- Thống kê mô tả bằng `describe()`.
- Đếm giá trị thiếu bằng `isna().sum()`.
- Kiểm tra bản ghi trùng lặp bằng `duplicated()`.

### Bước 2 – Làm sạch dữ liệu

Các bước xử lý sẽ được quyết định dựa trên kết quả kiểm tra thực tế:

- Xác định và xử lý bản ghi trùng lặp; ghi rõ số lượng bản ghi trước và sau xử lý.
- Kiểm tra giá trị thiếu theo từng cột. Không thay thế hàng loạt nếu chưa xem xét ý nghĩa của biến.
- Với các cột như `children`, `country`, `agent`, `company`, nhóm sẽ lựa chọn cách xử lý phù hợp và giải thích lý do.
- Kiểm tra giá trị bất hợp lý, chẳng hạn số lượng khách âm, số đêm lưu trú âm hoặc ngày tháng không hợp lệ.
- Chuyển đổi kiểu dữ liệu khi cần thiết.
- Không tự động xóa ngoại lệ chỉ vì giá trị lớn/nhỏ; cần đánh giá ngữ cảnh và ảnh hưởng đến phân tích.

### Bước 3 – Tạo biến mới

Một số biến dẫn xuất dự kiến:

| Biến mới | Cách xây dựng | Mục đích |
|---|---|---|
| `total_nights` | `stays_in_weekend_nights + stays_in_week_nights` | Tổng số đêm lưu trú |
| `total_guests` | `adults + children + babies` | Tổng số khách |
| `arrival_date` | Ghép năm, tháng và ngày đến | Phân tích theo thời gian |
| `lead_time_group` | Chia `lead_time` thành các khoảng | So sánh tỷ lệ hủy theo thời gian đặt trước |
| `season` | Quy đổi tháng đến thành mùa | Phân tích tính mùa vụ |
| `guest_type` | Dựa trên `is_repeated_guest` | Phân biệt khách mới và khách quay lại |
| `has_children` | Kiểm tra `children + babies > 0` | Phân nhóm đặt phòng có trẻ em |

### Bước 4 – Phân tích dữ liệu với Pandas

Các thao tác dự kiến sử dụng:

- Lọc dữ liệu: `loc[]`, `query()`, điều kiện Boolean.
- Sắp xếp: `sort_values()`.
- Nhóm và tổng hợp: `groupby()`, `agg()`, `mean()`, `count()`, `size()`.
- Bảng tổng hợp: `pivot_table()`, `crosstab()`.
- Tạo biến phân nhóm: `map()`, `apply()`, `pd.cut()`.
- Thống kê mô tả: `describe()`, `value_counts()`.

Mỗi câu hỏi nghiên cứu cần có đoạn mã, kết quả đầu ra và nhận xét bằng lời.

### Bước 5 – Trực quan hóa dữ liệu

Nhóm dự kiến xây dựng ít nhất 5 biểu đồ, gồm:

1. Số lượng đặt phòng theo loại khách sạn.
2. Số lượng đặt phòng theo tháng đến.
3. Tỷ lệ hủy theo loại khách sạn.
4. Phân bố thời gian đặt trước (`lead_time`).
5. Heatmap tỷ lệ hủy theo kênh phân phối và loại khách sạn.
6. Phân bố số đêm lưu trú theo loại khách sạn.
7. Tỷ lệ hủy theo các nhóm thời gian đặt trước.

Mỗi biểu đồ cần có tiêu đề, tên trục, đơn vị hoặc chú giải phù hợp và phần nhận xét dựa trên số liệu hiển thị.

### Bước 6 – Kết luận và đề xuất

- Tóm tắt các phát hiện nổi bật từ kết quả phân tích.
- Đưa ra tối thiểu 3 nhận định/đề xuất có căn cứ từ dữ liệu.
- Phân biệt kết quả quan sát được với giả thuyết hoặc suy luận.
- Nêu hạn chế dữ liệu và hạn chế của phương pháp phân tích.

## 6. Công nghệ và thư viện

| Công cụ/thư viện | Mục đích |
|---|---|
| Python 3 | Ngôn ngữ lập trình |
| Jupyter Notebook | Viết và chạy quy trình phân tích |
| Pandas | Đọc, làm sạch, biến đổi và phân tích dữ liệu |
| NumPy | Tính toán số học |
| Matplotlib | Xây dựng biểu đồ |
| Seaborn | Trực quan hóa thống kê |
| Git và GitHub | Quản lý mã nguồn, lưu trữ và cộng tác |

## 7. Cài đặt và hướng dẫn chạy

### Yêu cầu

- Python 3.9 trở lên (khuyến nghị).
- Git.
- Jupyter Notebook hoặc JupyterLab.

### Bước 1 – Clone repository

```bash
git clone https://github.com/nbtiennn/Nhom7-AIS1401.git
cd Nhom7-AIS1401
```

### Bước 2 – Tạo môi trường ảo (khuyến nghị)

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Bước 3 – Cài đặt thư viện

Khi repository có tệp `requirements.txt`:

```bash
pip install -r requirements.txt
```

Hoặc cài đặt trực tiếp:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Bước 4 – Chuẩn bị dữ liệu

1. Tải bộ dữ liệu từ [Kaggle – Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand).
2. Giải nén và lấy tệp `hotel_bookings.csv`.
3. Đặt tệp vào thư mục `data/` theo cấu trúc dự án.
4. Không commit dữ liệu nếu dung lượng lớn hoặc điều khoản nguồn dữ liệu không cho phép. Có thể thêm hướng dẫn tải dữ liệu vào repository.

### Bước 5 – Chạy notebook

```bash
jupyter notebook
```

Mở notebook phân tích trong thư mục `notebooks/` và chạy lần lượt từ trên xuống dưới. Nếu đường dẫn dữ liệu trong notebook khác cấu trúc trên, hãy cập nhật biến đường dẫn trước khi chạy.

## 8. Cấu trúc repository dự kiến

Cấu trúc dưới đây là cấu trúc mục tiêu để nhóm hoàn thiện dự án; các thư mục/tệp chỉ được xem là đã có khi được cập nhật thực tế lên repository.

```text
Nhom7-AIS1401/
├── README.md
├── requirements.txt
├── data/
│   ├── README.md
│   └── hotel_bookings.csv          # Dữ liệu gốc (không nhất thiết commit)
├── notebooks/
│   └── Hotel_Booking_Analysis.ipynb
├── src/
│   └── analysis.py                 # Mã nguồn hỗ trợ (nếu tách riêng)
├── outputs/
│   ├── hotel_bookings_clean.csv
│   └── summary_tables/
├── images/
│   └── charts/                     # Biểu đồ xuất từ notebook
└── reports/
    ├── Bao_cao_phan_tich.pdf
    └── Slide_thuyet_trinh.pptx
```

## 9. Phân công công việc nhóm

Nhóm gồm 3 thành viên. Tên thành viên và tỷ lệ đóng góp sẽ được cập nhật theo thông tin thống nhất của nhóm.

| Thành viên | Phần việc chính | Công việc cụ thể | Minh chứng |
|---|---|---|---|
| Thành viên 1 – Nguyễn Thuỳ Dương | Thu thập và tiền xử lý dữ liệu | Tìm hiểu dữ liệu, kiểm tra chất lượng, xử lý dữ liệu thiếu/trùng/lỗi, tạo biến mới | Notebook và phần mô tả tiền xử lý |
| Thành viên 2 – Nguyễn Bá Tiến | Phân tích dữ liệu | Xây dựng câu hỏi, thực hiện lọc, nhóm, tổng hợp, pivot và diễn giải kết quả | Notebook và bảng kết quả |
| Thành viên 3 – Quách Phương Thuý | Trực quan hóa và báo cáo | Thiết kế biểu đồ, tổng hợp phát hiện, soạn báo cáo và slide | Hình ảnh biểu đồ, báo cáo và slide |
| Cả nhóm | Kiểm thử và thuyết trình | Rà soát mã, kiểm tra kết quả, thống nhất kết luận và chuẩn bị thuyết trình | Lịch sử commit và nội dung thuyết trình |

> Nhóm cần cập nhật tên thật, nhiệm vụ thực tế và đóng góp thực tế của từng thành viên; không sử dụng bảng phân công này như minh chứng cho công việc chưa thực hiện.

## 10. Kết quả và sản phẩm cần bàn giao

Theo yêu cầu bài tập, nhóm hướng đến các sản phẩm:

- [ ] Bộ dữ liệu được kiểm tra và làm sạch (hoặc hướng dẫn tải dữ liệu nếu không thể lưu trên GitHub).
- [ ] Notebook có mã nguồn, giải thích từng bước và kết quả chạy.
- [ ] Tối thiểu 10 câu hỏi phân tích sử dụng Pandas.
- [ ] Ít nhất 5 biểu đồ có tiêu đề, nhãn và nhận xét.
- [ ] Ít nhất 3 phát hiện/đề xuất dựa trên kết quả.
- [ ] Báo cáo phân tích từ 5–8 trang.
- [ ] Slide thuyết trình.
- [ ] README mô tả đề tài, dữ liệu, phương pháp, cách chạy và phân công.
- [ ] Lịch sử commit thể hiện quá trình đóng góp của các thành viên.

## 11. Định hướng trình bày kết quả

Khi hoàn tất phân tích, nhóm sẽ trình bày kết quả theo các chủ đề:

- Quy mô và cơ cấu đặt phòng giữa City Hotel và Resort Hotel.
- Biến động số lượng đặt phòng theo thời gian.
- Tỷ lệ hủy chung và sự khác biệt giữa các nhóm.
- Mối liên hệ giữa thời gian đặt trước, kênh phân phối, thời gian lưu trú và tình trạng hủy.
- Đặc điểm của khách mới, khách quay lại và nhóm khách đi cùng trẻ em.
- Các hàm ý quản trị có thể tham khảo từ dữ liệu.

**Lưu ý:** Các mục trên là định hướng phân tích, không phải kết luận đã được chứng minh. Nhóm chỉ điền số liệu, nhận định và đề xuất sau khi notebook được chạy trên dữ liệu và kết quả được kiểm tra.

## 12. Hạn chế của dự án

1. Dữ liệu phản ánh một tập hợp đặt phòng trong phạm vi và thời gian thu thập nhất định; không đại diện mặc nhiên cho toàn bộ ngành khách sạn.
2. Giá trị thiếu hoặc cách mã hóa biến có thể ảnh hưởng đến kết quả.
3. Các biến quan sát không bao quát tất cả yếu tố có thể tác động đến quyết định đặt/hủy phòng.
4. Phân tích mô tả và so sánh nhóm không đủ để khẳng định quan hệ nhân quả.
5. Kết quả phụ thuộc vào cách làm sạch, phân nhóm và lựa chọn chỉ số.

## 13. Tài liệu tham khảo

1. Jesse Mostipak, **Hotel Booking Demand**, Kaggle: https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand
2. Pandas Documentation: https://pandas.pydata.org/docs/
3. NumPy Documentation: https://numpy.org/doc/
4. Matplotlib Documentation: https://matplotlib.org/stable/
5. Seaborn Documentation: https://seaborn.pydata.org/

---

## 14. Thông tin nhóm

- **Tên nhóm:** Nhóm 7
- **Mã học phần:** AIS1401
- **Đề tài:** Hotel Booking Demand
- **Repository:** https://github.com/nbtiennn/Nhom7-AIS1401

*Cập nhật README lần cuối: 14/12/2026.*
