# Phân tích dữ liệu đặt phòng khách sạn

**AIS1401 · Lập trình Khoa học Dữ liệu · Nhóm 07 · Hotel Booking Demand**

Dự án dùng Pandas để phân tích nhu cầu đặt phòng, tỷ lệ hủy và đặc điểm lượt đặt tại City Hotel và Resort Hotel. Mỗi dòng là một lượt đặt. Kết quả mang tính mô tả và chưa chứng minh quan hệ nhân quả.

## 1. Nguồn dữ liệu

- [Hotel Booking Demand trên Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- [CSV trong repository](data/hotel_bookings.csv)
- Antonio, de Almeida và Nunes, [Hotel booking demand datasets](https://doi.org/10.1016/j.dib.2018.11.126).

Dữ liệu gốc có 119.390 lượt và 32 cột, với ngày dự kiến đến trong giai đoạn 2015–2017.

## 2. Cấu trúc và cách chạy

```text
data/hotel_bookings.csv
notebooks/thu_thap_va_tien_xu_ly.ipynb
notebooks/Phan_tich.ipynb
notebooks/Hotel_Booking_Analysis.ipynb  # Bản phân tích liền mạch trước đây
outputs/summary_tables/              # Bảng do Phan_tich sinh
outputs/charts/                      # 10 hình do Phan_tich sinh
requirements.txt
README.md
```

```bash
git clone https://github.com/nbtiennn/Nhom7-AIS1401.git
cd Nhom7-AIS1401
python -m venv .venv
```

Kích hoạt môi trường bằng `source .venv/bin/activate` trên macOS/Linux hoặc `.venv\\Scripts\\Activate.ps1` trên Windows PowerShell.

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

1. Chạy toàn bộ `notebooks/thu_thap_va_tien_xu_ly.ipynb` để kiểm tra và xuất dữ liệu đã xử lý.
2. Chạy toàn bộ `notebooks/Phan_tich.ipynb`. Notebook tìm CSV đã xử lý ở các vị trí được liệt kê trong ô đầu, gồm `outputs/hotel_bookings_clean.csv`, `outputs/hotel_bookings_cleaned.csv` và `hotel_bookings_cleaned.csv` ở thư mục gốc hoặc `notebooks/`.
3. Nếu chưa có CSV đã xử lý, có thể đặt CSV gốc tại `data/hotel_bookings.csv` và chạy trực tiếp notebook phân tích. Notebook tạo lại các biến cần cho 10 câu.
4. Bảng CSV được lưu trong `outputs/summary_tables/` và hình PNG trong `outputs/charts/` tính từ thư mục gốc dự án.

Notebook phân tích chạy được từ thư mục gốc hoặc `notebooks/`. Khi thay dữ liệu, chạy lại các ô theo thứ tự. Bản `Hotel_Booking_Analysis.ipynb` là bản cũ, dùng `Phan_tich.ipynb` cho bộ câu hỏi hiện tại.

## 3. Quy ước tính

- `is_canceled = 1` là lượt hủy. Tỷ lệ hủy bằng số lượt hủy chia tổng lượt trong nhóm.
- `total_nights` là tổng đêm trong tuần và cuối tuần, tính theo dự kiến.
- Tháng và mùa dựa trên ngày dự kiến đến. Mùa Xuân là tháng 3–5, Hạ 6–8, Thu 9–11 và Đông 12–2.
- Lượt trung bình tháng theo mùa bằng tổng lượt chia số tháng lịch quan sát của mùa. Hai khách sạn dùng cùng khoảng tháng, kể cả tháng có 0 lượt ở một khách sạn. Tháng biên có thể chưa đủ ngày quan sát.
- ADR là giá phòng bình quân theo dữ liệu nguồn. Câu 6 dùng trung vị ADR không âm. Câu 7 dùng lượt không hủy và loại ADR âm riêng khỏi biểu đồ ADR.
- Khách thực đến được đại diện bằng lượt có trạng thái `Check-Out` và `is_canceled = 0`. Quốc gia thiếu được loại khỏi mẫu số tỷ trọng quốc gia và được đếm riêng.
- Lịch sử hủy dựa trên `previous_cancellations > 0`. Nhãn khách quay lại dựa trên `is_repeated_guest`.

## 4. Mười câu hỏi nghiên cứu

| STT | Câu hỏi | Biểu đồ | Cách tính |
|---:|---|---|---|
| 1 | Lượt đặt trung bình mỗi tháng và mùa khác nhau thế nào giữa hai khách sạn? | Đường | Đếm theo tháng-năm, chia tổng theo mùa cho số tháng quan sát |
| 2 | Tỷ lệ hủy thay đổi thế nào theo thời gian đặt trước ở từng khách sạn? | Cột nhóm | Chia `lead_time` thành 0–7, 8–30, 31–90, 91–180, 181–365 và trên 365 ngày |
| 3 | Tỷ lệ hủy khác nhau thế nào theo loại đặt cọc ở từng khách sạn? | Heatmap | Tính tỷ lệ theo `deposit_type` và `hotel`, kiểm tra riêng số lượt và số hủy của Non Refund |
| 4 | Phân khúc nào đóng góp nhiều lượt hủy nhất, có tương xứng với quy mô không? | Cột so tỷ trọng | Theo `market_segment`, so tỷ trọng lượt hủy với tỷ trọng lượt đặt |
| 5 | Khách thực đến chủ yếu từ quốc gia nào, cơ cấu hai khách sạn khác nhau ra sao? | Cột ngang top 10 | Chọn Check-Out không hủy, lấy top 10 chung và tỷ trọng trong từng khách sạn |
| 6 | ADR biến động thế nào theo mùa và khách sạn? | Đường | Trung vị ADR không âm theo mùa và khách sạn |
| 7 | ADR và số đêm của lượt không hủy khác nhau thế nào giữa các phân khúc? | Boxplot | Hai biểu đồ theo `market_segment` cho ADR và số đêm dự kiến |
| 8 | Khách mới và quay lại hủy khác nhau thế nào khi xét lịch sử hủy? | Heatmap | Tỷ lệ theo khách mới/quay lại và từng/chưa ghi nhận hủy |
| 9 | Bao nhiêu đêm dự kiến gắn với lượt hủy ở mỗi khách sạn? | Cột chồng | Cộng đêm theo khách sạn và trạng thái hủy |
| 10 | Tỷ lệ hủy thay đổi thế nào theo số yêu cầu đặc biệt? | Cột | Tỷ lệ theo `total_of_special_requests` |

## 5. Kết quả và kiểm tra

Mỗi câu có bảng, biểu đồ và nhận xét tính từ dữ liệu khi chạy. Các tỷ lệ trong CSV ở dạng 0–1. Bảng câu 4 chứa `booking_share`, `cancel_share` và `cancel_rate`. Câu 5 lưu cả bảng quốc gia đầy đủ và top 10. Câu 7 lưu thống kê theo phân khúc và ẩn điểm ngoại lệ trên hình để dễ đọc. Dữ liệu ngoại lệ vẫn được giữ trong thống kê phù hợp.

Notebook kiểm tra tổng lượt, tổng tỷ trọng và tổng đêm. Với dữ liệu gốc, tổng lượt là 119.390, trong đó 44.224 lượt hủy, tương ứng khoảng 37,04%.

Số đêm gắn với lượt hủy chưa phản ánh số đêm doanh thu thực sự mất vì phòng có thể được bán lại. Cần xem số lượt của từng nhóm khi đọc tỷ lệ, đặc biệt với nhóm ít quan sát. Các nhóm có thể khác nhau về nhiều yếu tố chưa được kiểm soát.

## 6. Power BI (tùy chọn)

Mở Power BI Desktop, chọn **Get data → Text/CSV**, nhập CSV đã xử lý và đặt tên bảng là `Bookings`. Nếu dùng CSV gốc, tạo các biến dẫn xuất theo mục 3 hoặc dùng CSV đã xử lý. Kiểm tra kiểu Date cho `arrival_date`, Whole Number cho `is_canceled` và `total_nights`, Decimal Number cho `adr`.

Tạo các measure bằng **New measure**.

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
Đêm dự kiến = SUM(Bookings[total_nights])
```

```dax
Đêm gắn với lượt hủy = CALCULATE([Đêm dự kiến], Bookings[is_canceled] = 1)
```

```dax
ADR trung vị = CALCULATE(MEDIAN(Bookings[adr]), Bookings[adr] >= 0)
```

Định dạng tỷ lệ hủy thành Percentage. Dùng bộ lọc khách sạn và ngày đến. Với câu 1, tạo bảng tháng theo lịch và chia tổng lượt mùa cho số tháng quan sát. Với câu 4, tính tỷ trọng lượt đặt và lượt hủy trên tổng tương ứng của các phân khúc trong ngữ cảnh lọc. Với câu 5, lọc Check-Out không hủy và loại quốc gia thiếu. Câu 7 lọc lượt không hủy. Đối chiếu từng hình với notebook trước khi lưu `powerbi/Hotel_Booking_Dashboard.pbix`.

## 7. Báo cáo và phân công

Báo cáo 5–8 trang gồm nguồn dữ liệu, phương pháp, 10 câu hỏi, biểu đồ, phát hiện, đề xuất và hạn chế. Slide tóm tắt quy trình và kết quả chính.

| Thành viên | Công việc dự kiến |
|---|---|
| Nguyễn Thuỳ Dương | Thu thập và làm sạch dữ liệu |
| Nguyễn Bá Tiến | Phân tích Pandas và diễn giải |
| Quách Phương Thuý | Trực quan hóa, báo cáo và slide |
| Cả nhóm | Kiểm thử, Power BI nếu thực hiện, thuyết trình |

Cập nhật đóng góp thực tế trước khi nộp. Kiểm tra notebook chạy hết, số liệu khớp, có nguồn dữ liệu và lịch sử commit của từng thành viên.

## 8. Tài liệu tham khảo

- [Pandas](https://pandas.pydata.org/docs/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [Microsoft Learn – Power BI](https://learn.microsoft.com/power-bi/)
