# Dự đoán giá rao bán căn hộ chung cư TP. Hồ Chí Minh bằng học máy (dữ liệu CafeLand)

Final Project môn **Lập trình Phân tích Dữ liệu (2101681)** – Khoa Công nghệ Thông tin, Trường Đại học Công nghiệp TP.HCM (IUH).

Dự án làm trọn quy trình phân tích dữ liệu: thu thập tin rao bán căn hộ từ [nhadat.cafeland.vn](https://nhadat.cafeland.vn/), làm sạch, phân tích khám phá (EDA), rồi xây dựng và đánh giá mô hình dự đoán giá rao bán.

> **Lưu ý:** mô hình dự đoán **giá rao bán**, không phải giá giao dịch. Kết quả chỉ nên dùng để định giá sơ bộ và tham khảo.

## Câu hỏi nghiên cứu

| Mã | Câu hỏi |
|----|---------|
| CH1 | Học máy dự đoán giá rao căn hộ chính xác đến đâu, và có vượt cách định giá đơn giản (đơn giá phường × diện tích) không? |
| CH2 | Yếu tố nào (diện tích, vị trí, dự án, pháp lý, số phòng ngủ, loại hình) ảnh hưởng giá nhiều nhất? |
| CH3 | Sai số khác nhau thế nào giữa các phường, và mô hình tổng quát hóa ra sao với dự án chưa từng xuất hiện trong dữ liệu huấn luyện? |

## Dữ liệu

- **Nguồn:** chuyên mục "Bán căn hộ chung cư tại TP. Hồ Chí Minh" của CafeLand, thu ngày 10–11/11/2026.
- **Quy mô:** 235 trang danh sách (26 tin/trang) → **6.086 tin thô** (34 trường) → 5.501 tin sau làm sạch cơ bản → **5.334 tin** dùng để phân tích (113 phường/xã, 294 dự án).
- **Chia tập:** 80/20 theo nhóm tin trùng (giá + diện tích + phường): 4.249 tin huấn luyện, 1.085 tin kiểm tra.
- Không thu thập tên người đăng, số điện thoại hay thông tin liên hệ.

> Trước khi công khai dữ liệu hoặc thu thập lại, hãy kiểm tra `robots.txt` và điều khoản sử dụng của website.

## Kết quả chính

**Hồi quy (tập kiểm tra, 1.085 tin)**

| Mô hình | MAE (tỷ) | MedAPE (%) | R² (log) |
|---------|---------:|-----------:|---------:|
| Đối chứng: đơn giá phường × diện tích | 1,814 | 15,5 | 0,796 |
| Hồi quy tuyến tính | 1,728 | 14,4 | 0,821 |
| Ridge | 1,728 | 14,2 | 0,821 |
| Cây quyết định | 1,878 | 15,8 | 0,760 |
| **Rừng ngẫu nhiên** | **1,496** | **10,9** | **0,832** |

Rừng ngẫu nhiên giảm MAE khoảng 17,5% so với cách định giá đơn giản.

**Phân loại phân khúc giá (Thấp / Trung bình / Cao)**: Rừng ngẫu nhiên đạt Accuracy 0,830 (F1 macro 0,830); hồi quy logistic đạt Accuracy 0,802 và ROC-AUC 0,943.

**Yếu tố quan trọng nhất (hoán vị, tăng RMSE log):** diện tích 0,443 › phường/xã 0,290 › dự án 0,055 › pháp lý 0,010.

**Sai số theo khu vực:** MedAPE giữa các phường từ 3,5% đến 31,4% (Kruskal–Wallis p < 0,001). Với dự án chưa từng gặp, MedAPE tăng từ 10,9% lên 21,2% và MAE từ 1,50 lên 2,64 tỷ đồng.

## Cấu trúc thư mục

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

## Cài đặt

Yêu cầu Python 3.11.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    |    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Notebook Bài 4 dùng `scikit-learn==1.7.2` và `random_state = 42`. Nếu dùng phiên bản khác, kết quả có thể lệch nhẹ và file `model.joblib` có thể không nạp được.

## Cách chạy lại

Mở Jupyter **từ thư mục gốc của dự án** vì các notebook dùng đường dẫn tương đối (`data/...`, `models/...`).

```bash
jupyter notebook
```

| Bước | Notebook | Đầu vào | Đầu ra chính |
|------|----------|---------|--------------|
| 1 | `Bai2_cafeland_scraper.ipynb` | `data/raw/listings_raw.csv` | `data/processed/listings_clean.csv`, `listings_clean_dropped.csv`, `data_dictionary_bai2.csv`, Excel trong `data/excel/` |
| 2 | `Bai3_EDA_CafeLand.ipynb` | `data/processed/listings_clean.csv` | `listings_cleaned_eda.csv`, `listings_features.csv`, `ghi_chu_xu_ly.csv`, `data_dictionary.csv`, `Du_lieu_CafeLand_Bai3.xlsx`, 15 biểu đồ trong `figures/` |
| 3 | `Bai4_Mo_hinh.ipynb` | `data/processed/listings_cleaned_eda.csv` | các bảng kết quả `bang_so_sanh_*.csv`, `muc_quan_trong_yeu_to.csv`, `sai_so_theo_phuong.csv`, `so_sanh_chia_tap.csv`, biểu đồ trong `figures4/`, `models/model.joblib`, `models/model_meta.json` |

Với Bài 2, đặt sẵn `listings_raw.csv` vào `data/raw/` rồi chạy các ô làm sạch và xuất file. **Bỏ qua ô thu thập lại** (ô 6 theo báo cáo) trừ khi bạn thật sự muốn crawl lại: quá trình này kéo dài nhiều giờ.

### Bộ thu thập

- Python + `requests` + `BeautifulSoup`, nghỉ 1,5 giây cộng độ trễ ngẫu nhiên giữa các yêu cầu.
- Gặp lỗi mạng hoặc HTTP 429/403/5xx thì thử lại tối đa 4 lần với thời gian chờ 5, 10, 20, 40 giây.
- Ghi từng tin vào CSV ngay khi thu xong nên có thể chạy tiếp khi bị ngắt; loại trùng theo mã tin.

### Dùng mô hình đã lưu

```python
import joblib

models = joblib.load("models/model.joblib")   # {"reg": Pipeline RandomForest, "clf": Pipeline Logistic}
reg, clf = models["reg"], models["clf"]
```

Tên cột đầu vào, ánh xạ phường/dự án và hệ số khoảng dự đoán nằm trong `models/model_meta.json`. Ví dụ trong notebook: căn 70 m², 2 phòng ngủ, phường Bình Trưng, có sổ hồng → dự đoán khoảng 6,57 tỷ đồng, khoảng dự đoán 80% khoảng 4,8–9,1 tỷ (nhân giá dự đoán với 0,73 và 1,38).

## Hạn chế

- Dữ liệu là giá rao bán, từ một nền tảng và một thời điểm; không có tầng, hướng, view, nội thất, quận/huyện hay tọa độ.
- Bài 3 điền thiếu, xác định ngưỡng ngoại lai, giới hạn diện tích và chia phân khúc giá trên toàn bộ dữ liệu trước khi Bài 4 chia tập. Đây là nguy cơ rò rỉ gây kết quả lạc quan; các bước này nên chuyển vào từng fold ở lần hoàn thiện sau.
- Khoảng dự đoán 80% được hiệu chỉnh từ chính sai số ngoài mẫu, chưa kiểm tra độc lập.
- Sai số tăng gấp đôi với dự án mới; kết luận theo từng phường có mẫu nhỏ cần thận trọng.
- Demo Streamlit mới ở mức đề xuất: repo chưa có `app.py`.

## Hướng phát triển

Bổ sung tọa độ và khoảng cách đến tiện ích, thu dữ liệu lặp theo thời gian, thử gradient boosting, lặp lại việc chia tập với nhiều hạt giống và hoàn thiện demo Streamlit.

## Công cụ AI đã sử dụng

Claude (Anthropic) hỗ trợ soạn mã nguồn và bản nháp; ChatGPT hỗ trợ bố cục, biên tập báo cáo và hướng dẫn tái lập. Nhóm chịu trách nhiệm giải thích mã nguồn, kiểm tra số liệu và tài liệu.

## Nhóm thực hiện

| STT | Họ và tên | MSSV | Công việc |
|----|-----------|------|-----------|
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |
| 4 |  |  |  |
| 5 |  |  |  |

Giảng viên hướng dẫn: ...
