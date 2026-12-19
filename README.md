# Dự đoán giá rao bán căn hộ chung cư TP. Hồ Chí Minh bằng học máy (dữ liệu CafeLand)

Final Project môn **Lập trình Phân tích Dữ liệu (2101681)** – Khoa Công nghệ Thông tin, Trường Đại học Công nghiệp TP.HCM (IUH).

## 1. Business Question

> **Có thể dự đoán giá rao bán căn hộ chung cư tại TP.HCM từ các thông tin trong tin đăng (diện tích, vị trí, dự án, pháp lý, số phòng ngủ, loại hình) với sai số đủ nhỏ để hỗ trợ định giá sơ bộ hay không, và yếu tố nào chi phối giá nhiều nhất?**

Ba câu hỏi nghiên cứu cụ thể:

| Mã | Câu hỏi |
|----|---------|
| CH1 | Học máy dự đoán giá rao chính xác đến đâu, và có vượt cách định giá đơn giản (đơn giá phường × diện tích) không? |
| CH2 | Yếu tố nào ảnh hưởng giá nhiều nhất? |
| CH3 | Sai số khác nhau thế nào giữa các phường, và mô hình tổng quát hóa ra sao với dự án chưa từng xuất hiện trong dữ liệu huấn luyện? |

> Mô hình dự đoán **giá rao bán**, không phải giá giao dịch. Kết quả chỉ dùng để định giá sơ bộ và tham khảo.

## 2. Dữ liệu

- **Nguồn:** chuyên mục "Bán căn hộ chung cư tại TP. Hồ Chí Minh" của [nhadat.cafeland.vn](https://nhadat.cafeland.vn/), thu ngày 10–11/11/2026 bằng Python (`requests` + `BeautifulSoup`).
- **Phạm vi:** 235 trang danh sách (26 tin/trang); chỉ gồm tin rao bán công khai của một nền tảng tại một thời điểm.
- **Quy mô:** 6.086 tin thô (34 trường) → 5.501 tin sau làm sạch cơ bản → **5.334 tin** dùng để phân tích (113 phường/xã, 294 dự án).
- **Biến chính:** giá rao (tỷ đồng), diện tích (m²), số phòng ngủ, phường/xã, dự án, pháp lý, loại hình, ngày đăng. Từ điển dữ liệu đầy đủ nằm trong `data/processed/data_dictionary.csv`.
- Dữ liệu không dùng thông tin liên hệ của người đăng tin.

## 3. Cấu trúc thư mục

```
.
├── Bai2_cafeland_scraper.ipynb   # Thu thập CafeLand, làm sạch, kiểm tra chất lượng, xuất Excel
├── Bai3_EDA_CafeLand.ipynb       # EDA, xử lý thiếu/ngoại lai, tạo đặc trưng, 15 biểu đồ
├── Bai4_Mo_hinh.ipynb            # Huấn luyện, tinh chỉnh, đánh giá, CH2, CH3, lưu mô hình
├── requirements.txt
├── data/
│   ├── raw/                      # listings_raw.csv (6.086 × 34)
│   ├── processed/                # dữ liệu sạch, bộ đặc trưng, từ điển dữ liệu, bảng kết quả (CSV)
│   └── excel/                    # bản Excel của dữ liệu
├── models/                       # model.joblib, model_meta.json
├── figures/                      # biểu đồ EDA (Bài 3)
├── figures4/                     # biểu đồ mô hình (Bài 4)
└── reports/                      # báo cáo, slide
```

## 4. Cài đặt môi trường

Yêu cầu **Python 3.11+**.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    |    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Notebook Bài 4 dùng `scikit-learn==1.7.2` và `random_state = 42`. Dùng phiên bản khác thì kết quả có thể lệch nhẹ và `model.joblib` có thể không nạp được.

## 5. Thứ tự chạy notebook

Mở Jupyter **từ thư mục gốc của dự án** vì các notebook dùng đường dẫn tương đối (`data/...`, `models/...`).

```bash
jupyter notebook
```

| Bước | Notebook | Đầu vào | Đầu ra chính |
|------|----------|---------|--------------|
| 1 | `Bai2_cafeland_scraper.ipynb` | `data/raw/listings_raw.csv` | `data/processed/listings_clean.csv`, `listings_clean_dropped.csv`, `data_dictionary_bai2.csv`, Excel trong `data/excel/` |
| 2 | `Bai3_EDA_CafeLand.ipynb` | `data/processed/listings_clean.csv` | `listings_cleaned_eda.csv`, `listings_features.csv`, `ghi_chu_xu_ly.csv`, `data_dictionary.csv`, 15 biểu đồ trong `figures/` |
| 3 | `Bai4_Mo_hinh.ipynb` | `data/processed/listings_cleaned_eda.csv` | các bảng kết quả `bang_so_sanh_*.csv`, `muc_quan_trong_yeu_to.csv`, `sai_so_theo_phuong.csv`, `so_sanh_chia_tap.csv`, biểu đồ trong `figures4/`, `models/model.joblib`, `models/model_meta.json` |

Ở Bài 2, đặt sẵn `listings_raw.csv` vào `data/raw/` rồi chạy các ô làm sạch và xuất file. **Bỏ qua ô thu thập lại** (ô 6) trừ khi thật sự muốn crawl lại, vì quá trình này kéo dài nhiều giờ. Trước khi thu thập lại cần kiểm tra `robots.txt` và điều khoản sử dụng của website.

## 6. Tiền xử lý và mô hình

### Thu thập
Nghỉ 1,5 giây cộng độ trễ ngẫu nhiên giữa các yêu cầu; gặp lỗi mạng hoặc HTTP 429/403/5xx thì thử lại tối đa 4 lần (chờ 5, 10, 20, 40 giây); ghi từng tin vào CSV ngay khi thu xong để chạy tiếp khi bị ngắt; loại trùng theo mã tin.

### Làm sạch (Bài 2) – 6.086 → 5.501 tin
- Chuyển giá và diện tích từ chữ sang số (ví dụ "9 tỷ 251 triệu" → 9,251 tỷ).
- Diện tích ghi "Liên hệ" được trích bằng biểu thức chính quy từ tiêu đề, rồi từ mô tả.
- Ngưỡng hợp lệ: giá 0,3–150 tỷ; diện tích 15–600 m²; đơn giá 15–1.000 triệu đồng/m².
- Loại tin không có giá, không có diện tích, trùng mã tin hoặc trùng tiêu đề.

### EDA và đặc trưng (Bài 3) – 5.501 → 5.334 tin
- Loại 75 tin không phải căn hộ để ở (căn hộ mini/dịch vụ, nhà trọ, bán nguyên tòa).
- Ngoại lai: so sánh 4 phương pháp, chọn **đơn giá lệch hơn 3 lần so với trung vị cùng dự án/phường** và loại 92 tin. IQR và z-score toàn thị trường chủ yếu bắt các căn cao cấp có thật nên không dùng.
- Diện tích: giới hạn đuôi trên tại phân vị 99% (234 m²); giá không bị chỉnh sửa.
- Thiếu dữ liệu: số phòng ngủ điền trung vị theo nhóm phường; cột thiếu trên 50% (số tầng, hướng nhà, tầng của căn, đường trước nhà, số toilet) bỏ khỏi bộ biến.
- Gom nhóm: 37 phường có từ 40 tin được giữ riêng (còn lại "Khác"); 28 dự án có từ 25 tin được giữ riêng; pháp lý gom 4 nhóm.
- Đặc trưng mới: `area_log`, `area_per_bedroom`, `is_project`, `price_log`, `price_segment`. **Không dùng đơn giá/m² làm đầu vào** vì tính trực tiếp từ giá (rò rỉ dữ liệu).

### Mô hình (Bài 4)
- **Biến mục tiêu:** log(giá, tỷ đồng) cho hồi quy; 3 phân khúc Thấp/Trung bình/Cao (tam phân vị) cho phân loại.
- **9 biến đầu vào** (5 số, 4 phân loại); `StandardScaler` và `OneHotEncoder` nằm trong `Pipeline` nên chỉ học trên tập huấn luyện.
- **Chia tập:** `GroupShuffleSplit` 80/20 theo nhóm tin trùng (giá + diện tích + phường): 4.249 tin huấn luyện, 1.085 tin kiểm tra, không nhóm nào nằm ở cả hai tập.
- **Tinh chỉnh:** `GridSearchCV` với `GroupKFold` 5 lần; chọn mô hình theo CV RMSE (log), không theo tập kiểm tra.
- **Hồi quy:** Linear Regression, Ridge, Decision Tree, Random Forest. Hai mức đối chứng: giá trung vị, và đơn giá trung vị phường × diện tích.
- **Phân loại:** Logistic Regression (baseline), Decision Tree, Random Forest.
- **Diễn giải:** hoán vị đặc trưng trên tập kiểm tra (15 lần lặp) và mô hình log-tuyến tính theo tinh thần hedonic.

## 7. Chỉ số đánh giá

| Bài toán | Chỉ số |
|----------|--------|
| Hồi quy | **MAE** và **RMSE** (tỷ đồng), **R²** trên thang log, MedAPE (sai số phần trăm tuyệt đối trung vị), MAPE |
| Phân loại | Accuracy, Precision, Recall, F1 (macro), ROC-AUC một-với-phần-còn-lại, ma trận nhầm lẫn |
| Diễn giải | Mức tăng RMSE (log) khi hoán vị, kiểm định Kruskal–Wallis và tương quan Spearman cho sai số theo phường |

## 8. Kết quả chính và insight

### Hồi quy (tập kiểm tra, 1.085 tin)

| Mô hình | MAE (tỷ) | RMSE (tỷ) | MedAPE (%) | R² (log) |
|---------|---------:|----------:|-----------:|---------:|
| Đối chứng: giá trung vị | 4,024 | 7,640 | 48,9 | -0,038 |
| Đối chứng: đơn giá phường × diện tích | 1,814 | 4,095 | 15,5 | 0,796 |
| Hồi quy tuyến tính | 1,728 | 3,739 | 14,4 | 0,821 |
| Ridge | 1,728 | 3,684 | 14,2 | 0,821 |
| Cây quyết định | 1,878 | 4,464 | 15,8 | 0,760 |
| **Rừng ngẫu nhiên** | **1,496** | 3,787 | **10,9** | **0,832** |

Rừng ngẫu nhiên có MAE thấp nhất và giảm MAE khoảng 17,5% so với cách định giá đơn giản. RMSE của nó không thấp hơn Ridge và hồi quy tuyến tính, nghĩa là ưu thế nằm ở các căn phổ biến chứ không ở các căn đắt hoặc bất thường.

### Phân loại phân khúc giá

| Mô hình | Accuracy | F1 (macro) | ROC-AUC |
|---------|---------:|-----------:|--------:|
| Đối chứng: đoán theo tỷ lệ nhóm | 0,325 | 0,164 | 0,500 |
| Hồi quy logistic | 0,802 | 0,799 | 0,943 |
| Cây quyết định | 0,779 | 0,778 | 0,902 |
| **Rừng ngẫu nhiên** | **0,830** | **0,830** | 0,940 |

### Insight chính

1. **Giá lệch phải mạnh:** giá trung vị 4,50 tỷ trong khi trung bình 7,15 tỷ, nên mô hình hóa trên thang log.
2. **Vị trí chi phối giá:** đơn giá trung vị theo phường từ 30 đến 221 triệu đồng/m² (chênh khoảng 7,4 lần); phường/xã giải thích 62% biến thiên log(giá) khi xét riêng.
3. **Diện tích là yếu tố quan trọng nhất:** mức quan trọng theo hoán vị là 0,443 (phường/xã 0,290, dự án 0,055, pháp lý 0,010, số phòng ngủ 0,001). Diện tích tăng 10% đi kèm giá tăng khoảng 12,4% khi giữ các yếu tố khác không đổi.
4. **Học máy chỉ hơn cách đơn giản một phần:** phần lớn thông tin giá nằm ở vị trí và diện tích, hai yếu tố mà cách định giá theo đơn giá phường đã nắm được.
5. **Sai số không đồng đều giữa các phường:** MedAPE từ 3,5% (Đông Hưng Thuận) đến 31,4% (Cầu Ông Lãnh), khác biệt có ý nghĩa thống kê (Kruskal–Wallis p < 0,001); sai số cao hơn ở các phường giá cao.
6. **Dự án mới làm sai số tăng gấp đôi:** MedAPE tăng từ 10,9% lên 21,2% và MAE từ 1,50 lên 2,64 tỷ đồng khi dự án chưa xuất hiện trong dữ liệu huấn luyện, nên luôn cần kèm khoảng dự đoán.

### Dùng mô hình đã lưu

```python
import joblib

models = joblib.load("models/model.joblib")   # {"reg": Pipeline RandomForest, "clf": Pipeline Logistic}
reg, clf = models["reg"], models["clf"]
```

Tên cột đầu vào, ánh xạ phường/dự án và hệ số khoảng dự đoán nằm trong `models/model_meta.json`. Ví dụ trong notebook: căn 70 m², 2 phòng ngủ, phường Bình Trưng, có sổ hồng → dự đoán khoảng 6,57 tỷ đồng, khoảng dự đoán 80% khoảng 4,8–9,1 tỷ (nhân giá dự đoán với 0,73 và 1,38).

## 9. Giới hạn dữ liệu và phương pháp

- Dữ liệu là giá rao bán, từ một nền tảng tại một thời điểm; không có tầng, hướng, view, nội thất, quận/huyện hay tọa độ. Khoảng 77% tin không ghi pháp lý và 45% không gắn dự án.
- 45% tin được đăng trong tháng 7/2026 nên dữ liệu không đo được biến động giá theo thời gian.
- Khoảng 21,3% tin có thể là tin đăng lại; khoảng 25% diện tích được trích bằng biểu thức chính quy và chưa kiểm tra thủ công toàn bộ.
- Việc loại 92 tin đơn giá bất thường có thể loại nhầm một số căn siêu sang, nên mô hình phù hợp với tin rao thông thường.
- **Nguy cơ rò rỉ dữ liệu:** Bài 3 điền thiếu, xác định ngưỡng ngoại lai, giới hạn diện tích và chia phân khúc giá trên toàn bộ dữ liệu trước khi Bài 4 chia tập. Kết quả vì vậy có thể lạc quan; các bước này nên chuyển vào từng fold ở lần hoàn thiện sau.
- Khoảng dự đoán 80% được hiệu chỉnh từ chính sai số ngoài mẫu, chưa kiểm tra độc lập.
- Kết luận theo từng phường có mẫu nhỏ cần thận trọng. Các hệ số là quan hệ liên kết, không phải quan hệ nhân quả.
- Demo Streamlit mới ở mức đề xuất: repo chưa có `app.py`.

**Hướng phát triển:** bổ sung tọa độ và khoảng cách đến tiện ích, thu dữ liệu lặp theo thời gian, thử gradient boosting, lặp lại việc chia tập với nhiều hạt giống và hoàn thiện demo Streamlit.

## 10. Khai báo sử dụng AI

Nhóm sử dụng Claude (Anthropic) để hỗ trợ soạn mã nguồn và bản nháp, và ChatGPT để hỗ trợ bố cục, biên tập báo cáo, đối chiếu code/output và soạn hướng dẫn tái lập. Nhóm chịu trách nhiệm kiểm tra số liệu, kết quả và tài liệu; từng thành viên hiểu và giải thích được phần mã nguồn mình phụ trách.

## 11. Nhóm thực hiện

| STT | Họ và tên | MSSV |
|----|-----------|------|
| 1 | Nguyễn Minh Hoàng | 24707521 |
| 2 | Lê Thanh Khoa | 24647811 |  
| 3 | Nguyễn Thiện Nhân | 24669631 |  
| 4 | Nguyễn Ngọc Anh Thư | 24672641 |
| 5 | Giang Thị Lê Trân | 24744391 |

Giảng viên hướng dẫn: Nguyễn Hữu Tình
