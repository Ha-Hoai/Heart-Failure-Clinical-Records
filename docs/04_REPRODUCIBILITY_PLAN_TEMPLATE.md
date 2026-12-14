# 04. Kế hoạch tái lập

> Ví dụ đã điền: [04_REPRODUCIBILITY_PLAN_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/04_REPRODUCIBILITY_PLAN_TEMPLATE.md)

| Mục đích | Bảo đảm người khác chạy lại được từ dữ liệu thô |
|---|---|
| Chuẩn đầu ra | CLO6 |
| Hạn | Kế hoạch M2; cập nhật M3 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Quản lý

**Quy ước nhánh và commit** (theo CONTRIBUTING hoặc quy ước riêng)

[ĐIỀN M2: quy ước nhánh và commit]

**Môi trường** (phiên bản Python, tệp khoá phiên bản)

- Python-3.15.3 và Python-3.12.10
- 
**Từ điển dữ liệu** (vị trí và người cập nhật; xem data/data_dictionary.csv)

- Ngôn ngữ & Môi trường ảo: Python 3.12+ chạy trong môi trường ảo `.venv`, danh sách thư viện khóa phiên bản tại `requirements.txt` (`scikit-survival`, `lifelines`, `scikit-learn`, `pandas`, `numpy`, `scipy`, `openpyxl`).
- Hạt giống ngẫu nhiên: Cố định `random_state = 42` cho bước tách Train/Test (70/30 phân tầng), huấn luyện RSF (`n_estimators = 200`, `max_features = "sqrt"`), 5-Fold CV và Bootstrap 1.000 lần.
- **Quy ước GitHub:** [ĐIỀN THÊM: Quy ước tên nhánh `feat/...`, `fix/...` và quy trình Pull Request của nhóm].
- | Tên biến | Mô tả ý nghĩa y sinh | Kiểu dữ liệu | Đơn vị | Khoảng giá trị gốc [11] |

| `age` | Tuổi của bệnh nhân | Continuous | Năm | 40 – 95 |
| `anaemia` | Giảm hồng cầu hoặc hemoglobin | Boolean (0/1) | Nhị phân | 0 (Không), 1 (Có) |
| `creatinine_phosphokinase` | Nồng độ enzyme CPK trong máu | Continuous | mcg/L | 23 – 7861 |
| `diabetes` | Bệnh nhân có mắc tiểu đường hay không | Boolean (0/1) | Nhị phân | 0 (Không), 1 (Có) |
| `ejection_fraction` | Phân suất tống máu thất trái | Continuous | % | 14 – 80 |
| `high_blood_pressure` | Bệnh nhân có tăng huyết áp hay không | Boolean (0/1) | Nhị phân | 0 (Không), 1 (Có) |
| `platelets` | Số lượng tiểu cầu trong máu | Continuous | kiloplatelets/mL | 25,01 – 850,00 |
| `serum_creatinine` | Nồng độ creatinine huyết thanh | Continuous | mg/dL | 0,50 – 9,40 |
| `serum_sodium` | Nồng độ natri huyết thanh | Continuous | mEq/L | 114 – 148 |
| `sex` | Giới tính bệnh nhân | Binary (0/1) | Nhị phân | 0 (Nữ), 1 (Nam) [51] |
| `smoking` | Tình trạng hút thuốc lá | Boolean (0/1) | Nhị phân | 0 (Không), 1 (Có) |
| `time` | Thời gian theo dõi đến biến cố hoặc kiểm duyệt | Continuous | Ngày | 4 – 285 |
| `DEATH_EVENT` | Biến cố tử vong trong thời gian theo dõi | Boolean (0/1) | Nhị phân | 0 (Sống/Kiểm duyệt), 1 (Tử vong) |


## Thực thi

**Trình tự chạy** (lệnh và notebook theo thứ tự)

1. Cài đặt môi trường: `pip install -r requirements.txt` (hoặc `python run.py setup`).
2. Chạy tuần tự các notebook trong `notebooks/`: `01_cleaning.ipynb` -> `02_eda.ipynb` -> `03_inference.ipynb` (hoặc chạy `python run.py analysis`).

**Hạt giống ngẫu nhiên** (mặc định 42)

- Hạt giống ngẫu nhiên: Cố định `random_state = 42` cho bước tách Train/Test (70/30 phân tầng), huấn luyện RSF (`n_estimators = 200`, `max_features = "sqrt"`), 5-Fold CV và Bootstrap 1.000 lần.

**Kết quả chạy lại trên máy sạch** (ai chạy, ngày, kết quả, khác biệt)

-Người chạy: Hiệp, Hoài
-Kết quả: RSF,CPHR cho kết quả tốt
-Khác biệt: kết quả đánh giá cao hơn, ICI = 0,4837 (vượt mức 0,476 của GBM* và 0,235 của RSF trong Moreno-Sánchez, 2023)

## Tiêu chí đạt

- Chạy lại được trên môi trường mới; nhóm từ 2 người thì do người không viết mã thực hiện.

## Lỗi thường gặp

- Sửa dữ liệu bằng tay ngoài mã.
- Đường dẫn tuyệt đối trên máy cá nhân.
