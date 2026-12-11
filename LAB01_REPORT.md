# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** Phạm Minh Duy  
**Lớp:** CNTT 18-03  
**Mã sinh viên:** 1871020192  
**Dữ liệu:** `transactions_demo.csv`  
**Link mã nguồn:** https://github.com/DuyPham-2006/fit4112_lab_1

---

## 1. Làm sạch và tạo giỏ hàng (Phần A)

- **Số dòng trước / sau làm sạch:** **152 dòng** (43 hóa đơn) / **149 dòng** (40 hóa đơn) — đã loại bỏ **3 dòng** (3 hóa đơn).
- **Lý do lọc các giao dịch không hợp lệ:**
  - *Hóa đơn hủy (bắt đầu bằng `C`)* — vd: dòng `C600041` (`Quantity = -1`): đây là giao dịch hoàn trả/hủy đơn; nếu giữ lại sẽ làm sai lệch doanh thu (tổng doanh thu sạch: `£906.8`) và tạo giao dịch ảo trong giỏ hàng.
  - *Số lượng hoặc đơn giá không dương (`Quantity <= 0` hoặc `UnitPrice <= 0`)* — vd: hóa đơn `600042` (`UnitPrice = 0.0`): phản ánh hàng tặng, điều chỉnh nội bộ hoặc lỗi nhập liệu, không thể hiện hành vi mua hàng thương mại bình thường.
  - *Ngoài phạm vi thị trường hoặc thiếu thông tin (`Description`, `InvoiceNo`)* — vd: hóa đơn `600043` (`Country = France`): lọc về `United Kingdom` giúp các lần chạy nhất quán phạm vi thị trường và tránh tạo sản phẩm/hóa đơn rác.
- **Kích thước ma trận basket (`hóa đơn × sản phẩm`):** **40 × 9** (40 hóa đơn, 9 sản phẩm: `Apples, Bread, Butter, Coffee, Cookies, Eggs, Milk, Rice, Tea`; tỷ lệ ô bằng 1 là `0.4111`).
- **5 hàng đầu của ma trận basket (`basket_bool.csv`):**

| InvoiceNo | Apples | Bread | Butter | Coffee | Cookies | Eggs | Milk | Rice | Tea |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 600001 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600002 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600003 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| 600004 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 600005 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

- **Giải thích cấu trúc và giá trị 0 / 1:**
  - **1 hàng:** đại diện cho **1 hóa đơn (`InvoiceNo`)** duy nhất.
  - **1 cột:** đại diện cho **1 sản phẩm (`Description`)**.
  - **Giá trị `0` và `1`:** `1` cho biết sản phẩm có xuất hiện trong hóa đơn (bất kể số lượng mua là 1 hay nhiều hơn); `0` nghĩa là sản phẩm không có trong hóa đơn đó. Apriori chỉ xét tính đồng xuất hiện (có/không) của các mặt hàng trong giỏ.
- **Xác nhận dữ liệu đầu ra trong `data/processed/`:** Đã tạo đủ 3 file `cleaned_transactions.csv`, `basket_bool.csv` và `association_rules.csv` sau khi chạy tuần tự 3 notebook `01 → 02 → 03`.

---

## 2. Năm luật kết hợp đáng chú ý (Phần B)

Từ kết quả chạy notebook 03 với `MIN_SUPPORT = 0.10`, `MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3` (tổng cộng 211 luật):

| STT | Nếu mua (Tiền đề) | Thì thường mua (Kết quả) | Support | Confidence | Lift |
|---:|---|---|---:|---:|---:|
| 1 | `Rice, Tea` | `Eggs` | 0.200 | 1.000 | 5.000 |
| 2 | `Eggs` | `Rice` | 0.200 | 1.000 | 4.000 |
| 3 | `Coffee` | `Milk` | 0.250 | 1.000 | 3.077 |
| 4 | `Butter` | `Bread` | 0.350 | 1.000 | 2.000 |
| 5 | `Cookies` | `Tea` | 0.700 | 1.000 | 1.250 |

---

## 3. Thử thay đổi `min_support` và phân tích Confidence vs. Lift (Phần B)

So sánh 2 ngưỡng `MIN_SUPPORT` trên `transactions_demo.csv` (giữ `MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3`):

| `min_support` | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

- **Vì sao tăng `min_support` làm giảm số luật?**  
  Theo tính chất đơn điệu ngược (*anti-monotonicity*) của thuật toán Apriori, khi nâng ngưỡng `min_support` từ `0.10` lên `0.20` (tức phải xuất hiện ở ít nhất 8/40 hóa đơn thay vì 4/40), các tập mục ít phổ biến bị loại bỏ ngay từ đầu, kéo theo mọi tập mục lớn hơn chứa chúng cũng không thể trở thành tập phổ biến. Số tập mục phổ biến giảm một nửa (từ 70 xuống 35), dẫn đến số luật sinh ra cũng giảm mạnh (từ 211 xuống 84).
- **Confidence cao nhưng Lift thấp — lý thuyết & ví dụ thực tế:**  
  Theo công thức $\text{Lift}(A \to B) = \frac{\text{Confidence}(A \to B)}{P(B)}$, nếu mặt hàng kết quả $B$ quá phổ biến trong toàn bộ tập dữ liệu ($P(B)$ lớn), Confidence của luật vẫn cao dù hai mặt hàng không thực sự kéo nhau.  
  *Ví dụ từ dữ liệu chạy:* Luật `Bread → Tea` có `support = 0.400`, `confidence = 0.800` (80% hóa đơn có Bread cũng có Tea), nhưng vì `support(Tea) = 0.800` nên **`lift = 1.000`** (hoàn toàn độc lập về mặt thống kê). Tương tự, luật `Butter → Tea` có `confidence = 0.786` nhưng **`lift = 0.982 < 1`**, cho thấy tỷ lệ mua Tea khi đã mua Butter thậm chí còn thấp hơn mức trung bình chung. Do đó, cần đánh giá đồng thời Support, Confidence và Lift để tránh ra quyết định bán kèm sai lầm.

---

## 4. Diễn giải 2 luật (Phần C)

- **Luật 1 (`Butter → Bread`, Support = 0.350, Confidence = 1.000, Lift = 2.000):**  
  Trong tập dữ liệu đã làm sạch, có 35% tổng số hóa đơn (14/40 hóa đơn) xuất hiện đồng thời cả `Butter` và `Bread`. Toàn bộ các hóa đơn có `Butter` trong mẫu này đều có mặt `Bread` (Confidence = 100%), và khả năng `Bread` xuất hiện trong giỏ hàng có `Butter` cao gấp **2.0 lần** so với xác suất xuất hiện `Bread` ngẫu nhiên trên toàn tập (`support(Bread) = 0.500`). Kết quả này chỉ phản ánh mức độ đồng xuất hiện chặt chẽ trong giỏ hàng, **không** khẳng định rằng việc mua bơ là nguyên nhân trực tiếp khiến khách hàng phải mua bánh mì.
- **Luật 2 (`Coffee → Milk`, Support = 0.250, Confidence = 1.000, Lift = 3.077):**  
  Có 25% số hóa đơn (10/40 hóa đơn) chứa cả `Coffee` và `Milk`. Trong tập mẫu hiện tại, 100% hóa đơn mua `Coffee` đều có kèm `Milk`, cao gấp **3.08 lần** tần suất mua `Milk` chung (`support(Milk) = 0.325`). Điều này cho thấy hai sản phẩm có xu hướng xuất hiện cùng nhau rất rõ rệt trong cùng một phiên mua sắm, chứ không chứng minh quan hệ nhân quả một chiều.

---

## 5. Đề xuất và giới hạn (Phần C)

- **Đề xuất một hành động bán lẻ (bán kèm / trưng bày):**  
  Bố trí kệ **Cà phê (`Coffee`)** gần khu vực **Sữa (`Milk`)** (hoặc thiết kế combo ưu đãi nhẹ cho cặp `Coffee + Milk` và `Bread + Butter` vào khung giờ mua sắm buổi sáng).
- **Dựa vào luật nào và điều kiện áp dụng:**  
  Dựa trên các luật có Lift cao và Support ổn định như `Coffee → Milk` (`lift = 3.077`, `support = 0.250`) và `Butter → Bread` (`lift = 2.000`, `support = 0.350`). **Điều kiện áp dụng:** chỉ triển khai như một giả thuyết thử nghiệm (A/B testing) trên dữ liệu bán hàng thật có quy mô lớn hơn; không áp dụng giảm giá sâu cho các cặp có Lift thấp như `Bread + Tea` (`lift = 1.000`) hay `Cookies + Tea` (`lift = 1.250`) vì khách vốn đã mua riêng lẻ với tần suất rất cao, tránh làm xói mòn biên lợi nhuận.
- **Giới hạn của kết luận:**  
  1. `transactions_demo.csv` là **dữ liệu giả lập quy mô nhỏ** (chỉ 40 hóa đơn sạch và 9 mặt hàng), không đại diện cho hành vi mua sắm thực tế.  
  2. Luật kết hợp chỉ phát hiện **tương quan đồng xuất hiện**, không chứng minh quan hệ nhân quả và chưa tính đến số lượng mua, biên lợi nhuận, yếu tố mùa vụ hay phân khúc khách hàng.
