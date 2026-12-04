# BÁO CÁO CHẨN ĐOÁN KINH DOANH CHUYÊN SÂU — TẬP ĐOÀN TH (TH TRUE MILK)
**Chủ đề:** Phân rã nguyên nhân hụt thu 8.50 tỷ VNĐ (-8.50% vs Kế hoạch 100.00 tỷ VNĐ) & Kế hoạch Hành động 30–60–90 ngày  
**Đơn vị thực hiện:** Senior Business Diagnostic Analyst Agent  
**Phương pháp kiểm chứng:** Python Deterministic Sandbox (`output/diagnostic_pipeline.py`) — đối chiếu tuyệt đối với `DATA_DICTIONARY.md`, `thtruemilk_regional_sales.csv` (360 bản ghi) và `thtruemilk_product_master.csv` (25 SKU).

---

## 1. EXECUTIVE SUMMARY (KẾT LUẬN TRỌNG TÂM — CẤU TRÚC MINTO PYRAMID)

### 1.1. Kết luận cốt lõi (Governing Thought)
Khoản hụt doanh thu **-8.50 tỷ VNĐ (-8,500.00 triệu VNĐ, tương đương -8.50%)** so với kế hoạch **100.00 tỷ VNĐ** (thực đạt **91.50 tỷ VNĐ**) **KHÔNG phải do dịch chuyển cơ cấu sản phẩm sang sữa chua giá rẻ** như Marketing nhận định, và cũng **KHÔNG chủ yếu do bị ép giá** như Bán hàng phản ánh.

**Nguyên nhân gốc rễ áp đảo là Sụt giảm Sản lượng — Volume Effect = -7,089.09 triệu VNĐ (-7.09 tỷ VNĐ, chiếm 83.40% tổng khoản hụt thu)**, bị thúc đẩy bởi **gọng kìm kép (Dual Drivers)**:
1. **Áp lực cạnh tranh khuyến mãi dồn toàn lực vào Kênh Modern Trade (MT):** Riêng kênh MT hụt **-4,837.22 triệu VNĐ (-4.84 tỷ, chiếm 56.91% tổng thâm hụt toàn quốc)**, chỉ đạt **85.24%** kế hoạch (so với GT đạt **94.60%** và TH True Mart đạt **94.50%**). Toàn bộ **114/114 bản ghi** gắn cờ `COMPETITOR_PROMO_PRESSURE` đều tập trung tại kênh MT (gây hụt `-4,432.59 triệu VNĐ`, chiếm `52.15%` tổng hụt thu).
2. **Đứt gãy hàng hóa (OOS) mang tính hệ thống chứ không chỉ "cục bộ":** Tỷ lệ OOS bình quân toàn mạng lưới đạt **6.83%**, tạo ra **7,009.44 triệu VNĐ (7.01 tỷ)** doanh số tiềm năng bị mất (**Lost Sales**, tương đương **98.88%** quy mô Volume Effect). Đáng báo động nhất là **99/360 bản ghi (27.50%) vượt ngưỡng cảnh báo `OOS > 8%`**, trực tiếp làm bốc hơi **3,078.10 triệu VNĐ (3.08 tỷ, tương đương 43.42% Volume Effect)** — trong đó dòng **Sữa tươi thanh trùng** (hạn sử dụng ngắn 1 tháng) bị đứt hàng trên diện rộng (**64/72 bản ghi `OOS > 8%`**, OOS TB **10.58%**) và bùng phát thành điểm nghẽn nghiêm trọng nhất tại **Kênh MT Miền Nam** (100% gắn cờ `OOS_SUPPLY_BOTTLENECK`, OOS TB **12.81%**, đỉnh **14.79%**, chỉ đạt **75.42%** kế hoạch).

Trong khi đó:
- **Price Effect (PE)** chỉ gây tác động thứ yếu: **-1,382.94 triệu VNĐ (-1.38 tỷ, chiếm 16.27% tổng hụt thu)** do đơn giá thực tế giảm nhẹ bình quân 1.4%–1.5% trên cả 4 dòng sản phẩm.
- **Mix Effect (ME)** gần như bằng 0: **-27.97 triệu VNĐ (-0.028 tỷ, chiếm vỏn vẹn 0.33% tổng hụt thu)** — hoàn toàn **bác bỏ** giả thuyết dịch chuyển sang sữa chua giá rẻ.

### 1.2. Phân xử tranh luận liên phòng ban (Departmental Verdict Scorecard)

| Phòng ban | Giả thuyết ban đầu | Bằng chứng định lượng (Python Audit) | Kết luận thẩm định |
| :--- | :--- | :--- | :--- |
| **Chuỗi cung ứng** | Chỉ đứt hàng OOS "cục bộ" | `99/360` bản ghi (**27.5%**) vượt ngưỡng `OOS > 8%`; tổng Lost Sales toàn mạng lưới **7.01 tỷ** (riêng nhóm `> 8%` là **3.08 tỷ**). Sữa tươi thanh trùng bị `OOS > 8%` ở **88.9%** số điểm bán (`64/72` bản ghi). | **ĐÁNH GIÁ THẤP NGHIÊM TRỌNG** — OOS mang tính hệ thống ở chuỗi lạnh và là 1 trong 2 gốc rễ chính. |
| **Bán hàng (Sales)** | Đổ lỗi cho bị "ép giá" | `Price Effect = -1,382.94 triệu` (**16.27%**) — chưa bằng 1/5 tác động của sụt giảm sản lượng (`VE = -7,089.09 triệu`). Tuy nhiên kênh MT bị mất thị phần nặng trước áp lực khuyến mãi đối thủ (`-4.84 tỷ`, **56.91%** tổng hụt). | **CHỈ ĐÚNG MỘT PHẦN NHỎ** — Vấn đề cốt lõi ở MT là mất sản lượng/độ phủ kệ trước promo đối thủ, không phải thuần túy ép giá. |
| **Marketing** | Dịch chuyển cơ cấu sang sữa chua giá rẻ | `Mix Effect = -27.97 triệu` (**0.33%**). Tỷ trọng sản lượng *Sữa chua ăn* thực tế **giảm nhẹ** từ `19.64%` xuống `19.63%` (`-0.011 điểm %`). | **BÁC BỎ HOÀN TOÀN** — Không tồn tại hiệu ứng dịch chuyển sang sữa chua giá rẻ. |

### 1.3. Biểu đồ Cầu nối Suy giảm Doanh thu (Revenue Waterfall Bridge)
![Cầu nối phân rã suy giảm doanh thu TH True Milk từ 100.0 tỷ xuống 91.5 tỷ VNĐ](./revenue_waterfall_chart.png)

---

## 2. DEEP-DIVE FINDINGS (BẰNG CHỨNG SỐ LIỆU CHI TIẾT)

### 2.0. Kiểm toán Dữ liệu & Đối soát Control Totals (Bước 0 — Data Sanity Check)
Toàn bộ 360 bản ghi bán hàng (`thtruemilk_regional_sales.csv`) và 25 bản ghi danh mục chuẩn (`thtruemilk_product_master.csv`) đã được kiểm toán tự động trong `output/diagnostic_pipeline.py`:
- **Chất lượng dữ liệu:** `0` giá trị Null/NaN, `0` bản ghi trùng lặp (`Record_ID` và `SKU` duy nhất 100%), `100%` khớp khóa ngoại `Product_SKU = SKU`, `0` sai lệch tên sản phẩm/ngành hàng và `0` sai lệch `Prior_Price` so với `Base_Price`.
- **Đối soát Control Totals với `DATA_DICTIONARY.md`:**

| Chỉ tiêu kiểm soát | Giá trị chuẩn (`DATA_DICTIONARY.md`) | Kết quả Python Audit | Trạng thái |
| :--- | :---: | :---: | :---: |
| Số bản ghi giao dịch | 360 dòng | 360 dòng | **PASS** |
| Tổng Doanh thu Kế hoạch (`SUM(Prior_Revenue)`) | 100,000.00 triệu VNĐ | 100,000.00 triệu VNĐ | **PASS** |
| Tổng Doanh thu Thực tế (`SUM(Current_Revenue)`) | 91,500.00 triệu VNĐ | 91,500.00 triệu VNĐ | **PASS** |
| Tổng Biến động Doanh thu (`SUM(Revenue_Variance)`) | -8,500.00 triệu VNĐ | -8,500.00 triệu VNĐ | **PASS** |
| Tổng Sản lượng Thực tế (`SUM(Current_Volume)`) | 255,741 thùng | 255,741 thùng | **PASS** |
| Tỷ lệ OOS bình quân (`MEAN(OOS_Rate_Pct)`) | 6.83% | 6.83% | **PASS** |

- **Ghi nhận bất thường kiểm toán (Quarantine Log):** Phát hiện **1/360 bản ghi (`TH_REC_0001` — `TH_SKU_01`, Miền Bắc, GT)** có chênh lệch số học giữa cột doanh thu báo cáo và tích `Volume × Price / 10⁶`:
  - `Prior_Revenue = 197.520` triệu vs `576 × 340,000 / 10⁶ = 195.840` triệu (chênh `+1.680` triệu).
  - `Current_Revenue = 180.449` triệu vs `530 × 338,000 / 10⁶ = 179.140` triệu (chênh `+1.309` triệu).
  - Bản ghi này được xác định là **bút toán cân đối làm tròn tổng (Control-Total Plug)** giúp tổng toàn bảng khớp tuyệt đối `100,000.00` và `91,500.00` triệu VNĐ. Hệ thống đã ghi log cách ly kiểm toán vào tệp `output/thtruemilk_anomaly_quarantine.csv` và gắn cờ `CONTROL_TOTAL_PLUG_DISCREPANCY` trong tệp sạch `output/thtruemilk_cleaned_diagnostic_data.csv` (vẫn giữ nguyên để đảm bảo khớp chuẩn Control Totals).

---

### 2.1. Phân rã Biến động Doanh thu PVM (Price – Volume – Mix)
Áp dụng mô hình phân rã PVM cộng tính chính xác (Zero-Residual Additive PVM) trên 4 dòng sản phẩm với đơn giá bình quân gia quyền hàm ẩn $P_{0,i} = R_{0,i}/Q_{0,i}$, $P_{1,i} = R_{1,i}/Q_{1,i}$ và tỷ trọng sản lượng $s_{0,i} = Q_{0,i}/Q_0$, $s_{1,i} = Q_{1,i}/Q_1$:
- $\text{PE}_i = (P_{1,i} - P_{0,i}) \times Q_{1,i}$
- $\text{VE}_i = (Q_1 - Q_0) \times s_{0,i} \times P_{0,i}$  *(với $\sum_i \text{VE}_i = (Q_1 - Q_0)\bar{P}_0$)*
- $\text{ME}_i = (s_{1,i} - s_{0,i}) \times Q_1 \times P_{0,i}$  *(với $\sum_i \text{ME}_i = \sum_i (s_{1,i} - s_{0,i}) Q_1 (P_{0,i} - \bar{P}_0)$)*

#### Ma trận Đóng góp PVM theo 4 Dòng Sản phẩm (Đơn vị: Triệu VNĐ)

| Dòng sản phẩm | SL Kế hoạch (thùng) | SL Thực tế (thùng) | Doanh thu KH | Doanh thu TT | $\Delta$ Doanh thu | Price Effect (PE) | Volume Effect (VE) | Mix Effect (ME) | Dịch chuyển Mix (điểm %) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sữa tươi tiệt trùng** | 110,786 | 103,150 | 32,677.52 | 29,958.25 | **-2,719.27** | -466.95 | -2,316.54 | +64.22 | +0.085% |
| **Sữa hạt cao cấp** | 55,451 | 51,476 | 28,834.52 | 26,365.31 | **-2,469.21** | -402.21 | -2,044.10 | -22.90 | -0.017% |
| **Sữa tươi thanh trùng** | 54,949 | 50,907 | 23,078.58 | 21,076.46 | **-2,002.12** | -304.48 | -1,636.06 | -61.58 | -0.057% |
| **Sữa chua ăn** | 54,068 | 50,208 | 15,409.38 | 14,099.97 | **-1,309.41** | -209.31 | -1,092.38 | -7.72 | -0.011% |
| **TỔNG TOÀN HỆ THỐNG** | **275,254** | **255,741** | **100,000.00** | **91,500.00** | **-8,500.00** | **-1,382.94** | **-7,089.09** | **-27.97** | **0.000%** |
| **% Tỷ trọng tác động** | **100.00%** | **-7.09%** | **100.00%** | **91.50%** | **100.00%** | **16.27%** | **83.40%** | **0.33%** | — |

**Kiểm chứng Sanity Check bắt buộc:**
$$\sum(\text{PE} + \text{VE} + \text{ME}) = (-1,382.9398) + (-7,089.0886) + (-27.9715) = -8,500.0000\text{ triệu VNĐ} \equiv \Delta \text{Revenue}$$
*(Sai số kiểm toán = `0.000007 VNĐ` — sai số dấu phẩy động máy tính, khớp tuyệt đối đến từng đồng).*

**Nhận định chuyên sâu từ PVM:**
- Toàn bộ 4 dòng sản phẩm đều sụt giảm sản lượng đồng loạt quanh mức **-6.9% đến -7.4%**, trong đó **Sữa tươi thanh trùng** giảm sản lượng sâu nhất (`-7.36%`), khiến tỷ trọng sản lượng rớt `-0.057 điểm %` và tạo ra phần Mix Effect âm lớn nhất (`-61.58 triệu`).
- **Sữa hạt cao cấp** (giá bán cao nhất `520,000 đ/thùng`, biên lợi nhuận cao nhất) đóng góp tới `-2,469.21 triệu` vào tổng mức hụt thu (`29.05%`), trong đó `VE = -2,044.10 triệu` và `PE = -402.21 triệu`.
- Biến động lợi nhuận gộp toàn công ty (`GP_Variance`) đạt **-3,275.87 triệu VNĐ** (-3.28 tỷ), đồng thời chi phí khuyến mãi (`Promo_Spend_Mil`) ở mức **5,024.28 triệu VNĐ** (tương đương **5.49%** doanh thu thực tế).

---

### 2.2. Phân tích Khoan sâu Đa chiều (Ma trận 4 Vùng × 3 Kênh) & Top 3 Điểm nóng

#### Bảng Tổng hợp Chéo 2 chiều: Kế hoạch | Thực tế | Chênh lệch ($\Delta$) | `% Target Achieved` (Đơn vị: Triệu VNĐ)

| Vùng miền | Chỉ tiêu | General Trade (GT) | Modern Trade (MT) | TH True Mart | **TỔNG VÙNG** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Miền Bắc** | Kế hoạch / Thực tế | 8,482.50 / 8,012.99 | 8,173.35 / 6,969.70 | 8,077.13 / 7,582.52 | **24,732.97 / 22,565.21** |
| | Chênh lệch ($\Delta$) / % Đạt | -469.50 (**94.47%**) | **-1,203.65 (85.27%)** | -494.61 (**93.88%**) | **-2,167.76 (91.24%)** |
| **Miền Nam** | Kế hoạch / Thực tế | 8,490.77 / 8,008.75 | 7,778.78 / 6,560.37 | 8,436.18 / 7,956.47 | **24,705.74 / 22,525.59** |
| | Chênh lệch ($\Delta$) / % Đạt | -482.02 (**94.32%**) | **-1,218.42 (84.34%)** | -479.72 (**94.31%**) | **-2,180.15 (91.18%)** |
| **Miền Trung** | Kế hoạch / Thực tế | 8,524.33 / 8,059.56 | 8,161.94 / 6,973.94 | 8,585.82 / 8,144.39 | **25,272.10 / 23,177.88** |
| | Chênh lệch ($\Delta$) / % Đạt | -464.78 (**94.55%**) | **-1,188.01 (85.44%)** | -441.43 (**94.86%**) | **-2,094.21 (91.71%)** |
| **Tây Nguyên** | Kế hoạch / Thực tế | 8,535.23 / 8,114.41 | 8,651.27 / 7,424.12 | 8,102.70 / 7,692.80 | **25,289.20 / 23,231.32** |
| | Chênh lệch ($\Delta$) / % Đạt | -420.82 (**95.07%**) | **-1,227.15 (85.82%)** | -409.90 (**94.94%**) | **-2,057.87 (91.86%)** |
| **TỔNG KÊNH** | **Kế hoạch / Thực tế** | **34,032.82 / 32,195.71** | **32,765.35 / 27,928.12** | **33,201.83 / 31,376.17** | **100,000.00 / 91,500.00** |
| | **Chênh lệch ($\Delta$) / % Đạt** | **-1,837.12 (94.60%)** | **-4,837.22 (85.24%)** | **-1,825.66 (94.50%)** | **-8,500.00 (91.50%)** |

#### Xác định Vùng/Kênh suy giảm sâu nhất & Top 3 Điểm giao thoa (Intersection Nodes)
- **Kênh suy giảm sâu nhất:** **Modern Trade (MT)** — hụt `-4,837.22 triệu VNĐ`, chỉ đạt **85.24%** kế hoạch, chiếm tới **56.91%** tổng khoản thâm hụt toàn công ty (gấp **2.6 lần** mức hụt của GT hoặc TH True Mart).
- **Vùng suy giảm sâu nhất:** **Miền Nam** — hụt `-2,180.15 triệu VNĐ`, đạt **91.18%** kế hoạch (thấp nhất trong 4 vùng) và có tỷ lệ OOS cao nhất toàn quốc (**7.15%**, với **31/90** bản ghi vượt ngưỡng `OOS > 8%`).
- **Top 3 Điểm giao thoa (Intersection Nodes) gây thâm hụt ngân sách nặng nhất:**

| Hạng | Điểm giao thoa (Vùng × Kênh) | Kế hoạch (tr) | Thực tế (tr) | Thâm hụt $\Delta$ (tr) | % Đạt KH | % Tổng hụt thu | OOS TB (%) | Số dòng OOS > 8% |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **#1** | **Tây Nguyên × Modern Trade (MT)** | 8,651.27 | 7,424.12 | **-1,227.15** | 85.82% | **14.44%** | 7.49% | 9 / 30 |
| **#2** | **Miền Nam × Modern Trade (MT)** | 7,778.78 | 6,560.37 | **-1,218.42** | **84.34%** *(thấp nhất)* | **14.33%** | **8.84%** *(cao nhất)* | **19 / 30** *(cao nhất)* |
| **#3** | **Miền Bắc × Modern Trade (MT)** | 8,173.35 | 6,969.70 | **-1,203.65** | 85.27% | **14.16%** | 7.61% | 10 / 30 |
| *Tổng Top 3* | **3/12 nút giao thoa (25% mạng lưới)** | **24,603.40** | **20,954.19** | **-3,649.21** | **85.17%** | **42.93%** | **7.98%** | **38 / 90** |

> **Lưu ý chiến lược:** Vị trí #4 là **Miền Trung × Modern Trade (MT)** (`-1,188.01 triệu`, `85.44%` KH, `13/30` dòng OOS > 8%) bám rất sát Top 3. Điều này khẳng định cuộc khủng hoảng kênh MT mang tính **toàn quốc**, nhưng **Miền Nam × MT** là nút nguy hiểm nhất vì gánh **rủi ro kép**: vừa mất sản lượng vì áp lực khuyến mãi đối thủ, vừa bị tê liệt nguồn cung lạnh (`8.84%` OOS TB, `19/30` bản ghi vượt ngưỡng cảnh báo).

---

### 2.3. Chẩn đoán Đứt gãy Hàng hóa (OOS) & Định lượng Doanh số Bị mất (Lost Sales)

Áp dụng công thức định lượng doanh số tiềm năng bị mất do đứt hàng:
$$\text{Lost Sales} = \text{Revenue}_{Actual} \times \frac{\text{OOS\_Rate}}{1 - \text{OOS\_Rate}}$$

#### A. Tổng hợp OOS & Lost Sales theo Dòng Sản phẩm

| Dòng sản phẩm | Hạn SD (tháng) | OOS Chuẩn Master (%) | OOS Thực tế TB (%) | Bản ghi OOS > 8% | Doanh thu TT (tr) | Lost Sales Toàn bộ (tr) | Lost Sales nhóm OOS > 8% (tr) | Volume Effect (tr) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sữa tươi thanh trùng** | **1** | 11.50% | **10.58%** | **64 / 72 (88.9%)** | 21,076.46 | **2,491.62** | **2,297.89** | -1,636.06 |
| **Sữa hạt cao cấp** | 9 | 6.50% | 6.85% | 7 / 72 (9.7%) | 26,365.31 | 1,937.54 | 244.10 | -2,044.10 |
| **Sữa tươi tiệt trùng** | 12 | 4.25% | 5.33% | 17 / 144 (11.8%) | 29,958.25 | 1,670.01 | 340.59 | -2,316.54 |
| **Sữa chua ăn** | 2 | 5.20% | 6.07% | 11 / 72 (15.3%) | 14,099.97 | 910.27 | 195.51 | -1,092.38 |
| **TỔNG CỘNG** | — | — | **6.83%** | **99 / 360 (27.5%)** | **91,500.00** | **7,009.44** | **3,078.10** | **-7,089.09** |

#### B. Tổng hợp OOS & Lost Sales theo Vùng miền và Ma trận Vùng × Sản phẩm (Đơn vị: Triệu VNĐ)

| Vùng miền | OOS TB (%) | Bản ghi OOS > 8% | Lost Sales Toàn bộ | Lost Sales nhóm OOS > 8% | Sữa thanh trùng (LS) | Sữa hạt cao cấp (LS) | Sữa tiệt trùng (LS) | Sữa chua ăn (LS) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Miền Nam** | **7.15%** | **31 / 90** | **1,788.35** | **948.31** | **660.49** | 475.48 | 418.98 | 233.40 |
| **Miền Trung** | 6.70% | 25 / 90 | 1,754.03 | 753.89 | 616.79 | 483.29 | 406.27 | 247.68 |
| **Tây Nguyên** | 6.69% | 21 / 90 | 1,761.42 | 706.09 | 607.34 | 539.67 | 417.92 | 196.48 |
| **Miền Bắc** | 6.78% | 22 / 90 | 1,705.64 | 669.80 | 607.00 | 439.10 | 426.83 | 232.71 |
| **TỔNG CỘNG** | **6.83%** | **99 / 360** | **7,009.44** | **3,078.10** | **2,491.62** | **1,937.54** | **1,670.01** | **910.27** |

#### C. Đối chiếu Lost Sales với Volume Effect & Kiểm chứng Giả thuyết Sữa tươi thanh trùng MT Miền Nam
1. **Phân biệt OOS nền (Structural Baseline) và OOS vượt ngưỡng (Acute Bottleneck):**
   - Tổng Lost Sales trên 360 bản ghi (`7,009.44 triệu`) tương đương **98.88%** tổng Volume Effect (`-7,089.09 triệu`). Tuy nhiên, đối chiếu với `Master_Benchmark_OOS_Pct` cho thấy một phần OOS nền (`4%–6%`) vốn đã tồn tại thường trực trong kỳ gốc (ví dụ tại GT và TH True Mart doanh thu vẫn đạt ~94.5% kế hoạch).
   - Phần **OOS nghiêm trọng vượt ngưỡng `> 8%`** (`99 bản ghi`, **3,078.10 triệu VNĐ**, chiếm **43.42%** tổng Volume Effect) chính là **lỗ hổng cung ứng cấp tính** — trong đó riêng **Sữa tươi thanh trùng** chiếm tới **74.65%** (`2,297.89 / 3,078.10 triệu`) tổng thiệt hại của nhóm cảnh báo đỏ!
2. **Kiểm chứng giả thuyết đứt hàng Sữa tươi thanh trùng tại Kênh MT Miền Nam — XÁC NHẬN 100% (CONFIRMED):**
   - Trong toàn bộ 360 bản ghi, **6/6 bản ghi** của nút **Miền Nam × Modern Trade (MT) × Sữa tươi thanh trùng (`TH_SKU_02`)** là **6 bản ghi DUY NHẤT** mang cờ `OOS_SUPPLY_BOTTLENECK` (`TH_REC_0037, 0097, 0157, 0217, 0277, 0337`) và **100% đều có `OOS > 11%`**.
   - **Kết quả tài chính thảm khốc nhất trong 48 ô (Vùng × Kênh × Sản phẩm):**
     - Doanh thu kế hoạch: `1,645.98 triệu` → Thực tế: `1,241.35 triệu` → Hụt **-404.63 triệu VNĐ (-24.58%)**, chỉ đạt **75.42%** kế hoạch (mức đạt thấp nhất toàn hệ thống).
     - Phân rã độc lập tại nút này: **Volume Effect = -391.86 triệu (96.84%)**, Price Effect chỉ `-12.77 triệu (3.16%)`.
     - **OOS trung bình đạt 12.81%** (đỉnh điểm **14.79%** tại `TH_REC_0097`), tạo ra **178.18 triệu VNĐ** Lost Sales trực tiếp — giải thích trực tiếp **45.47%** mức sụt giảm sản lượng của nút này. Phần sản lượng sụt giảm còn lại (`~213.68 triệu`) là **hiệu ứng mất kệ dây chuyền (Secondary Shelf-Loss & Brand Switching)** khi người tiêu dùng MT liên tục gặp kệ lạnh trống và chuyển sang đối thủ đang chạy khuyến mãi rầm rộ.

---

## 3. KẾ HOẠCH HÀNH ĐỘNG 30 – 60 – 90 NGÀY (ACTION PLAN & KPI MỤC TIÊU)

Mục tiêu tổng thể sau 90 ngày: **Khôi phục +6.0 đến +7.8 tỷ VNĐ doanh thu/quý** (đưa doanh thu từ 91.50 tỷ về vùng **97.50 – 99.30+ tỷ VNĐ**, đạt `≥ 97.5% – 99.3%` kế hoạch), đồng thời bảo vệ biên lợi nhuận gộp.

### 3.1. Giai đoạn 0–30 Ngày: Cấp cứu Điểm nóng & Chặn đà Chảy máu (Stabilize & Quick Wins)

| Phòng ban chủ trì | Hành động cụ thể | Phạm vi ưu tiên | KPI đo lường (Sau 30 ngày) |
| :--- | :--- | :--- | :--- |
| **Chuỗi cung ứng** *(Lead)* | 1. Kích hoạt lịch bổ sung hàng lạnh hằng ngày (**Daily Cold-Chain Replenishment**) và tăng tồn kho an toàn +25% cho `TH_SKU_02` (Sữa tươi thanh trùng).<br>2. Thiết lập cảnh báo sớm OOS tự động ở ngưỡng **6.5%** (trước khi chạm ngưỡng đỏ 8%). | **Miền Nam × MT** (6 điểm nghẽn `OOS_SUPPLY_BOTTLENECK`) & 64 nút Sữa thanh trùng `OOS > 8%` | • OOS Sữa thanh trùng MT Miền Nam: `12.81% → ≤ 7.5%`<br>• Thu hồi tức thì: **+1.2 – 1.5 tỷ VNĐ/quý** Lost Sales |
| **Bán hàng (Key Account MT)** *(Lead)* | 1. Triển khai gói **Counter-Promo có điều kiện** tại các chuỗi MT lớn để chặn đà mất sản lượng.<br>2. Chấm dứt chiết khấu thẳng vào giá (gây `PE = -1.38 tỷ`), chuyển sang thưởng theo bậc sản lượng (**Tiered Volume Rebate**). | **Top 3 điểm nóng MT**: Tây Nguyên, Miền Nam, Miền Bắc (và Miền Trung MT) | • `% Target Achieved` kênh MT: `85.24% → ≥ 90.5%`<br>• Hạn chế `Price Effect` dưới **-0.9 tỷ/quý** |
| **Marketing** *(Support)* | 1. Ngừng phân bổ ngân sách cho bài toán giả định "chống dịch chuyển sữa chua".<br>2. Dồn nguồn lực **POSM, tủ mát nhận diện & sampling cuối tuần** ngay tại điểm bán MT cho *Sữa tươi thanh trùng* và *Sữa hạt cao cấp*. | Chuỗi siêu thị MT thuộc 114 bản ghi `COMPETITOR_PROMO_PRESSURE` | • Tốc độ bán ra (Sell-out velocity) tại điểm kích hoạt MT tăng **+12% – 15%** |

---

### 3.2. Giai đoạn 31–60 Ngày: Tái cấu trúc Chuỗi lạnh & Tối ưu Trade Spend (Structural Fixes)

| Phòng ban chủ trì | Hành động cụ thể | Phạm vi ưu tiên | KPI đo lường (Sau 60 ngày) |
| :--- | :--- | :--- | :--- |
| **Chuỗi cung ứng** *(Lead)* | 1. Kết nối dữ liệu bán ra POS theo ngày (mô hình **VMI / CPFR**) với Top 5 chuỗi siêu thị MT khu vực Miền Nam & Tây Nguyên để dự báo động cho dòng hạn ngắn 1 tháng.<br>2. Tối ưu tuyến **Cold-chain Cross-docking** tại trung tâm phân phối phía Nam, rút ngắn thời gian giao hàng (Lead time) xuống `< 24 giờ`. | Toàn bộ danh mục Sữa tươi thanh trùng (4 vùng) & Kênh MT | • OOS bình quân Sữa tươi thanh trùng: `10.58% → ≤ 6.5%`<br>• Số bản ghi `OOS > 8%` toàn mạng lưới: `99 → ≤ 35 dòng` (`< 10%`) |
| **Bán hàng & Trade Marketing** *(Lead)* | 1. Tái phân bổ ngân sách **5.02 tỷ Trade Promo** (`5.49%` doanh thu) theo hiệu suất ROI: giữ chi tiêu ổn định ở GT & TH True Mart, dồn gói tài trợ đầu kệ (**End-cap / Chiller Eye-level**) gắn với cam kết độ phủ kệ (**OSA ≥ 95%**) tại MT.<br>2. Đàm phán lại điều khoản trưng bày và tồn kho tối thiểu (Min-Display Stock) với các hệ thống MT. | Toàn kênh MT (đặc biệt Tây Nguyên, Miền Nam, Miền Bắc, Miền Trung) | • Thu hồi sản lượng kênh MT: **+2.5 – 3.0 tỷ VNĐ/quý**<br>• Giữ tỷ lệ `Promo Spend / Revenue ≤ 5.2%` |
| **Marketing** *(Lead)* | 1. Tung **Combo bán chéo (Cross-sell Bundle)**: mua *Sữa tươi tiệt trùng* tặng voucher/dùng thử *Sữa hạt cao cấp* (biên 38%+) & *Sữa thanh trùng* (biên 35%+).<br>2. Truyền thông nhấn mạnh lợi thế "Sữa tươi sạch thanh trùng giao lạnh mỗi ngày" để tách biệt giá trị với đối thủ chỉ cạnh tranh bằng hạ giá. | Kênh MT & TH True Mart toàn quốc | • Đảo chiều `Mix Effect` từ âm (`-0.03 tỷ`) sang **dương (+0.4 – 0.6 tỷ/quý)**<br>• Doanh số *Sữa hạt cao cấp* tăng trưởng **+8% vs kỳ hiện tại** |

---

### 3.3. Giai đoạn 61–90 Ngày: Chuẩn hóa Quản trị & Tăng trưởng Bền vững (Governance & Scale)

| Phòng ban chủ trì | Hành động cụ thể | Phạm vi ưu tiên | KPI đo lường (Sau 90 ngày) |
| :--- | :--- | :--- | :--- |
| **Chuỗi cung ứng** *(Lead)* | 1. Chuẩn hóa **SLA On-Shelf Availability** toàn quốc và tích hợp pipeline chẩn đoán tự động (`diagnostic_pipeline.py`) chạy hàng tuần để cảnh báo sớm điểm nút OOS/Lost Sales.<br>2. Rà soát lại chuẩn tồn kho và nâng cấp năng lực kho lạnh cho dòng sản phẩm hạn ngắn 1–2 tháng. | Toàn hệ thống 4 vùng × 3 kênh | • OOS bình quân toàn mạng lưới: `6.83% → ≤ 4.8%`<br>• Tổng Lost Sales giảm **≥ 40%** (thu hồi **+2.8 – 3.2 tỷ/quý**) |
| **Bán hàng** *(Lead)* | 1. Ban hành cơ chế **Price Realization Floor** (trần chiết khấu thực tế không vượt quá `-0.8%` so với `Base_Price`).<br>2. Chuyển hệ thống thưởng kinh doanh sang KPI kép (**Net Revenue + Gross Profit Variance**) nhằm bảo vệ biên lợi nhuận. | Toàn bộ đội ngũ GT, MT & TH True Mart | • `% Target Achieved` toàn hệ thống đạt **≥ 98.0% – 100.0%**<br>• Khôi phục **≥ 70%** khoản hụt lợi nhuận gộp (`GP_Variance` từ `-3.28 tỷ` về `≥ -0.9 tỷ`) |
| **Marketing** *(Lead)* | 1. Xây dựng mô hình **Promo Elasticity** theo từng vùng × kênh để tối ưu hóa từng đồng khuyến mãi trước mùa cao điểm.<br>2. Mở rộng mô hình **O2O (đặt hàng online giao lạnh 2 giờ từ TH True Mart)** tại đô thị Miền Nam nhằm hấp thụ cầu tràn khi siêu thị MT biến động. | Miền Nam & các đô thị lớn | • Doanh thu kênh TH True Mart đạt **≥ 98% – 102%** kế hoạch<br>• ROI khuyến mãi tăng **+20%** |

---

### 3.4. Tổng hợp Lộ trình Khôi phục Doanh thu Dự kiến (90 Ngày)

| Động lực khôi phục | Mục tiêu thu hồi (Tỷ VNĐ / Quý) | Phòng ban chịu trách nhiệm chính |
| :--- | :---: | :--- |
| 1. Giảm OOS nghiêm trọng (`> 8%`) & thông tắc chuỗi lạnh Sữa thanh trùng | **+2.5 – 3.2 tỷ** | Chuỗi cung ứng (Lead) + Bán hàng MT |
| 2. Phản công khuyến mãi & tối ưu trưng bày tại Top 4 nút Kênh MT | **+2.5 – 3.2 tỷ** | Bán hàng MT (Lead) + Trade Marketing |
| 3. Kỷ luật giá bán (Price Floor) & tăng Mix sản phẩm biên cao (Combo) | **+1.0 – 1.4 tỷ** | Bán hàng + Marketing |
| **TỔNG KHÔI PHỤC KỲ VỌNG** | **+6.0 – 7.8 tỷ VNĐ / Quý** | **Đưa doanh thu về 97.5 – 99.3+ tỷ VNĐ (≥ 97.5% – 99.3% KH)** |

---
*Phụ lục kiểm toán kỹ thuật: Toàn bộ mã nguồn xử lý, đối soát Control Totals, tính toán PVM, ma trận đa chiều, định lượng OOS và xuất biểu đồ được lưu trữ đầy đủ tại `output/diagnostic_pipeline.py`.*
