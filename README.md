<div align="center">

<img src="https://hcmus.edu.vn/wp-content/uploads/2023/04/Logo-chinh-e1681638380305.png" height="120" alt="HCMUS Logo"/>

# 📊 AI Impact on Jobs & Salaries (2020–2026)
### *Phân tích tác động của AI đến thị trường việc làm và mức lương toàn cầu*

[![Python](https://img.shields.io/badge/Python-3.11.5-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26.0-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.1.1-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3.1-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8.0-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)](https://matplotlib.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

> **Đại học Quốc gia TP.HCM — Trường Đại học Khoa học Tự nhiên**  
> Khoa Công nghệ Thông tin · Môn: Lập trình cho Khoa học Dữ liệu (`CSC17104`) · **Nhóm:** `01 - The Three Bugs`  
> 🔗 **GitHub Repository:** [https://github.com/DungLe939/P4DS-Final-Project](https://github.com/DungLe939/P4DS-Final-Project)

</div>

---

## 📋 Mục lục

- [Giới thiệu](#gioi-thieu)
- [Thành viên nhóm](#thanh-vien-nhom)
- [Bộ dữ liệu & Công việc công khai liên quan](#bo-du-lieu)
- [Danh sách 6 câu hỏi & Phân công](#danh-sach-cau-hoi)
- [Các phát hiện chính](#cac-phat-hien-chinh)
- [Cấu trúc thư mục](#cau-truc-thu-muc)
- [Hướng dẫn cài đặt & chạy](#huong-dan-cai-dat)
- [Kế hoạch thực hiện & Quy trình Git](#ke-hoach-quy-trinh)
- [Tài liệu tham khảo](#tai-lieu-tham-khao)

---

<a id="gioi-thieu"></a>

## 🔍 Giới thiệu

Dự án thực hiện quy trình khoa học dữ liệu trọn vẹn trên bộ dữ liệu **AI Impact on Jobs & Salaries (2020–2026)** nhằm khám phá chênh lệch lương, cơ cấu hình thức làm việc, cấp bậc kinh nghiệm và khả năng dự đoán bằng học máy trên thị trường việc làm AI/ML/Data. Dù tên bộ dữ liệu ghi giai đoạn `2020–2026`, tệp CSV thực tế chứa **71.913 bản ghi** khảo sát lương giai đoạn **2020–2025**.

**Quy trình thực hiện qua chuỗi 6 notebook:**

1. **Thu thập & Khám phá dữ liệu ([`01`](notebooks/01_collection_exploration.ipynb)):** Kiểm tra nguồn gốc, giấy phép, chất lượng dữ liệu (phân phối, ngoại lệ, giá trị thiếu, quan hệ biến) và đặt 6 câu hỏi nghiên cứu.

2. **Phân tích thống kê Non-ML ([`02a`](notebooks/02a_analysis_workmode_experience.ipynb), [`02b`](notebooks/02b_analysis_salary_gaps.ipynb)):** Trả lời **4 câu hỏi Non-ML** (`Câu 1–4`) bao phủ **5/6 tiêu chí chiều sâu** (`D2–D6`).

3. **Mô hình hóa học máy ML ([`03a`](notebooks/03a_ml_workmode_prediction.ipynb), [`03b`](notebooks/03b_ml_salary_prediction.ipynb)):** Trả lời **2 câu hỏi ML** (`Câu 5` phân loại nhị phân, `Câu 6` hồi quy) với `Pipeline` chống rò rỉ dữ liệu, kiểm định chéo đúng chiều thời gian, khoảng tin cậy bootstrap 95% và phân tích sai số theo nhóm.

4. **Tổng kết & Nhìn lại ([`04`](notebooks/04_summary_reflection.ipynb)):** Tổng hợp 5 phát hiện trọng tâm, giới hạn chung, hướng phát triển và phần tự nhìn lại của từng thành viên.

---

<a id="thanh-vien-nhom"></a>

## 👥 Thành viên nhóm

| STT | Họ và Tên | MSSV | Email | GitHub | Phụ trách chính |
| :-: | :--- | :-: | :--- | :--- | :--- |
| 1 | Võ Nguyễn Việt Hoàng | `24120249` | asimpleemail299@gmail.com | [@Djoko-Vic](https://github.com/Djoko-Vic) | EDA; **Câu 4** (Non-ML) & **Câu 5** (ML Classification) |
| 2 | Nguyễn Ngọc Bảo An | `24120254` | baoanisa0001@gmail.com | [@KMA-K](https://github.com/KMA-K) | EDA; **Câu 1** & **Câu 2** (Non-ML) |
| 3 | Lê Tấn Dũng | `24120290` | lemydung41@gmail.com | [@DungLe939](https://github.com/DungLe939) | EDA; **Câu 3** (Non-ML) & **Câu 6** (ML Regression) |

---

<a id="bo-du-lieu"></a>

## 📦 Bộ dữ liệu & Công việc công khai liên quan

| Thông tin | Chi tiết |
| :--- | :--- |
| **Tên bộ dữ liệu** | AI Impact on Jobs & Salaries (2020–2026) |
| **Nền tảng & URL** | [Kaggle – debayank2024](https://www.kaggle.com/datasets/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026) |
| **Tác giả công bố** | Debayan Bandyopadhyay (`debayank2024`) · Ngày phát hành đầu tiên: `17/08/2026` (theo metadata Kaggle) |
| **Giấy phép** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (dữ liệu gốc trên GitHub: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)) |
| **Tệp sử dụng** | [`data/ai_jobs_salaries_clean.csv`](data/ai_jobs_salaries_clean.csv) (`71.913` dòng × `17` cột) và [`data/data_dictionary.md`](data/data_dictionary.md) |
| **Bản chất thu thập** | Khảo sát lương ẩn danh hàng tuần từ `aijobs.net` giai đoạn `2020–2025`, kèm nhãn phân loại nghề gần đúng và cờ ngoại lệ lương theo IQR |

**Nguồn dữ liệu gốc & tham chiếu:**

- **Kho dữ liệu lương gốc:** [foorilla/ai-jobs-net-salaries](https://github.com/foorilla/ai-jobs-net-salaries) — khảo sát mở từ `aijobs.net` (`CC0 1.0`).

- **Tham chiếu phân nhóm nghề AI của tác giả Kaggle:** Gmyrek, P., Berg, J., et al. (2025). *Global Index of Occupational Exposure to Generative AI* (`CC BY`).

**Các phân tích công khai hiện có & Điểm khác biệt của nhóm:**

- **Notebook công khai đi kèm bộ dữ liệu:** Trên Kaggle, tác giả `debayank2024` cung cấp notebook [*AI Impact on Jobs & Salaries — Open Data Pipeline*](https://www.kaggle.com/code/debayank2024/ai-impact-on-jobs-salaries-open-data-pipeline) để làm sạch dữ liệu khảo sát, gắn cờ `salary_outlier_flag` (theo quy tắc `1,5 × IQR` toàn mẫu) và ánh xạ thủ công các cột `role_family`, `isco_group_hint`.

- **Điểm khác biệt của nhóm (`01 - The Three Bugs`):** Nhóm kiểm chứng lại chất lượng ánh xạ ở notebook [`01`](notebooks/01_collection_exploration.ipynb) (phát hiện `56,37%` bản ghi thuộc `Other / Unclassified` và thiếu `isco_group_hint`), nên không dùng `role_family` làm phép đo phơi nhiễm AI; thay vào đó nhóm xây dựng **6 câu hỏi định lượng độc lập**: kiểm soát đồng thời biến nhiễu theo nhóm tương đương (`D4` ở Câu 1, 3, 4), kiểm tra độ bền kết quả dưới các bộ lọc thay thế (`D6` ở Câu 2, 3, 4), ước lượng khoảng tin cậy bootstrap 95% (`D5` cho cả trung vị lẫn `IQR` ở Câu 4), và thiết kế **2 bài toán học máy** chia tập theo thời gian chống rò rỉ dữ liệu kèm phân tích sai số chi tiết (`Câu 5`, `Câu 6`).

---

<a id="danh-sach-cau-hoi"></a>

## ❓ Danh sách 6 câu hỏi & Phân công

| Mã | Câu hỏi nghiên cứu | Phụ trách | Loại & Tiêu chí | Notebook chi tiết |
| :---: | :--- | :--- | :--- | :--- |
| **Câu 1** | Trong cùng năm ghi nhận, quốc gia cư trú, chức danh, cấp kinh nghiệm và loại hình việc làm, lương trung vị nhóm Remote (nội địa & quốc tế) chênh bao nhiêu USD so với On-site nội địa? | Nguyễn Ngọc Bảo An (`24120254`) | **Non-ML:** `D3 + D4` | [`02a#cau-hoi-1`](notebooks/02a_analysis_workmode_experience.ipynb#cau-hoi-1) |
| **Câu 2** | Giai đoạn 2020–2025, cơ cấu bốn cấp kinh nghiệm (`EN`, `MI`, `SE`, `EX`) thay đổi ra sao giữa nhóm chức danh `AI/ML` (nhận diện qua từ khóa) và `Nhóm còn lại` giữa `2020–2023` và `2024–2025`, có giữ chiều khi lọc `US + FT` hoặc bỏ năm 2023? | Nguyễn Ngọc Bảo An (`24120254`) | **Non-ML:** `D2 + D3 + D6` | [`02a#cau-hoi-2`](notebooks/02a_analysis_workmode_experience.ipynb#cau-hoi-2) |
| **Câu 3** | Tại Mỹ (`FT`, 2023–2025), khi so trong cùng cấp kinh nghiệm và hình thức làm việc, lương trung vị của từng chức danh chuyên AI (`Machine Learning Engineer`, `AI Engineer`) chênh bao nhiêu so với `Data Engineer` và khoảng cách đó thay đổi thế nào theo năm? | Lê Tấn Dũng (`24120290`) | **Non-ML:** `D4 + D6` *(kèm `D2`, `D3`)* | [`02b#cau-hoi-3`](notebooks/02b_analysis_salary_gaps.ipynb#cau-hoi-3) |
| **Câu 4** | Tại công ty quy mô vừa (`M`) ở Mỹ (`FT`, 2024–2025), lương trung vị và `IQR` giữa bậc Senior và Mid trong từng chức danh (`33` chức danh đủ mẫu) chênh bao nhiêu %, biến động thế nào qua năm (kèm bootstrap 95%) và thay đổi ra sao ở ngưỡng 50 dòng/ô? | Võ Nguyễn Việt Hoàng (`24120249`) | **Non-ML:** `D2 + D3 + D4 + D5 + D6` | [`02b#cau-hoi-4`](notebooks/02b_analysis_salary_gaps.ipynb#cau-hoi-4) |
| **Câu 5** | Với bản ghi khảo sát có đủ 6 trường đầu vào (`job_title`, `experience_level`, `company_size`, `salary_in_usd`, `employee_residence`, `company_location`) nhưng thiếu `work_mode`, mô hình gợi ý nhãn `On-site` hay `Remote` chính xác đến đâu trên chia ngẫu nhiên 80/20 và chia theo năm 2025? | Võ Nguyễn Việt Hoàng (`24120249`) | **ML (Classification):** Random 80/20 + Time split + `TargetEncoder` | [`03a#cau-hoi-5`](notebooks/03a_ml_workmode_prediction.ipynb#cau-hoi-5) |
| **Câu 6** | Từ 4 đặc trưng vị trí (`job_title`, `experience_level`, `work_mode`, `company_size`), mô hình học trên dữ liệu Mỹ (`FT`, 2020–2024) dự đoán `salary_in_usd` năm 2025 chính xác đến đâu so với mốc luôn đoán trung vị, và sai số lớn nhất nằm ở nhóm nào? | Lê Tấn Dũng (`24120290`) | **ML (Regression):** Time split + `Pipeline` + Error Analysis | [`03b#cau-hoi-6`](notebooks/03b_ml_salary_prediction.ipynb#cau-hoi-6) |

*Chú giải 5/6 tiêu chí chiều sâu Non-ML được bao phủ:* `D2 — Reshaping & time` · `D3 — Derived variables` · `D4 — Controlling for a confounder` · `D5 — Quantifying uncertainty` · `D6 — Robustness check`.

---

<a id="cac-phat-hien-chinh"></a>

## 💡 Các phát hiện chính

- **Đặc điểm mẫu EDA ([`01`](notebooks/01_collection_exploration.ipynb#eda-summary)):** Phân phối lương lệch phải mạnh (trung vị **`138.750 USD`**, P99 **`391.000 USD`**, `1.754` ngoại lệ theo `IQR`) và tập trung lớn vào **`2024–2025` (`91,74%`)**, Mỹ (**`83,64%`**), công ty quy mô `M` (**`97,49%`**) và việc toàn thời gian (**`98,96%`**).

- **Câu 1 — Remote nội địa không mặc định có lương cao hơn On-site ([`02a`](notebooks/02a_analysis_workmode_experience.ipynb#cau-hoi-1)):** Trên `97` cặp cùng 5 đặc điểm đạt `n ≥ 30` mỗi phía (`39.789` bản ghi tại Mỹ & Canada, `2022–2025`), có `58` cặp `Remote` thấp hơn và `39` cặp cao hơn với trung vị chênh lệch **`−2.750 USD`** (năm 2025: Mỹ `−4.080,50 USD`, Canada `+17.739,25 USD`); nhánh `Remote quốc tế` chỉ ghép được `7` cặp và `0` cặp đủ ngưỡng `30`.

- **Câu 2 — Mid-level tăng tỷ trọng nhưng chiều của AI/ML nhạy theo phạm vi ([`02a`](notebooks/02a_analysis_workmode_experience.ipynb#cau-hoi-2)):** Giữa `2020–2023` và `2024–2025`, tỷ trọng `MI` tăng ở cả nhóm `AI/ML` (`+7,51 pp`) và `Nhóm còn lại` (`+8,29 pp`), còn `SE` cùng giảm (`−6,80 pp` và `−10,70 pp`). Tuy nhiên `EN` của `AI/ML` đổi chiều từ `−2,62 pp` sang `+0,58 pp` khi lọc `US + FT`, và `SE` đổi sang `+12,00 pp` khi bỏ năm `2023`.

- **Câu 3 — Chênh lệch lương nghề chuyên AI phân hóa giữa On-site và Remote ([`02b`](notebooks/02b_analysis_salary_gaps.ipynb#cau-hoi-3)):** Tại Mỹ (`FT`, `2023–2025`), `Machine Learning Engineer` cao hơn `Data Engineer` từ `+20,17%` đến `+32,54%`, mở rộng ở `On-site` (`+5,59` và `+10,96 pp`) nhưng **thu hẹp `−3,01 pp` ở `SE–Remote`** (bỏ `2,65%` ngoại lệ lương làm đà tăng trung bình giảm từ `+4,51` xuống `+1,03 pp`). `AI Engineer` (`2024–2025`) cũng cao hơn `DE` (`+5,84%` đến `+21,03%`, trung bình `+6,87 pp`) và cả hai đều duy trì chênh lệch dương khi đổi mốc sang `Data Scientist`.

- **Câu 4 — Phần lớn biến động năm của chênh lệch Senior–Mid nằm trong nhiễu mẫu ([`02b`](notebooks/02b_analysis_salary_gaps.ipynb#cau-hoi-4)):** Năm `2025`, `31/33` chức danh đủ mẫu tại công ty `M` ở Mỹ có trung vị `Senior` cao hơn `Mid` (`Associate` thấp hơn khoảng `15%`), nhưng với khoảng bootstrap 95%, **chỉ duy nhất `Data Scientist` (`+9,49 pp`, CI `[+1,24; +17,98]`, `n = 2.128`)** có biến động `2024 → 2025` khác `0` đáng tin cậy; các bước nhảy lớn tập trung ở nhóm cỡ mẫu nhỏ (`n < 150`).

- **Câu 5 & Câu 6 — Chỉ 4–6 đặc trưng vị trí cơ bản mới cho mức dự đoán thô ([`03a`](notebooks/03a_ml_workmode_prediction.ipynb#cau-hoi-5), [`03b`](notebooks/03b_ml_salary_prediction.ipynb#cau-hoi-6)):** Ở **Câu 5**, `Rừng ngẫu nhiên` đạt `macro-F1 = 0,5497` (chia 80/20) và `0,5470` (Test 2025), vượt baseline (`0,4304` và `0,4342`), nhưng `precision Remote` chỉ đạt `~30–32%` nên chỉ dùng làm gợi ý rà soát. Ở **Câu 6**, `Ridge (alpha=10.0)` dự đoán lương Test 2025 đạt `MAE = 50.667 USD` (giảm `11,82%` so với baseline `57.456 USD`, vượt `RandomForestRegressor`), song vẫn lệch lớn ở bậc `EX` (`62.079 USD`) và bị kéo thấp ở vùng lương `> 179.000 USD` (`median signed error = −54.932 USD`).

> **Điểm phát hiện bất ngờ nhất:** Trên toàn mẫu EDA, lương trung vị `Remote` cao hơn `On-site` `+1.700 USD`, nhưng khi kiểm soát đồng thời 5 yếu tố tương đương ở **Câu 1** thì `58/97` cặp nội địa lại đảo chiều sang `Remote` thấp hơn (**`−2.750 USD`**). Tương tự, **Câu 4** cho thấy `32/33` biến động năm của chênh lệch `Senior–Mid` không vượt qua nhiễu mẫu bootstrap 95%, và ở **Câu 6** mô hình tuyến tính `Ridge` lại tổng quát tốt hơn `RandomForestRegressor`.

---

<a id="cau-truc-thu-muc"></a>

## 📁 Cấu trúc thư mục

```text
P4DS-Final-Project/
├── .gitattributes                                   # Cấu hình diff/merge notebook với nbdime
├── .gitignore
├── README.md
├── environment.yml                                  # Môi trường Conda chuẩn (min_ds-env)
├── LLM_USAGE.md                                     # Nhật ký sử dụng công cụ LLM
├── slides.pdf                                       # Slide thuyết trình (nhóm bổ sung trước khi nộp)
├── data/
│   ├── ai_jobs_salaries_clean.csv                   # Bộ dữ liệu chính (71.913 dòng x 17 cột)
│   └── data_dictionary.md                           # Từ điển dữ liệu và ghi chú nguồn/giới hạn
├── documents/
│   ├── guide/nbdime.md                              # Hướng dẫn cấu hình nbdime
│   ├── materials/CSC17104_2026_Final_Project.pdf    # Đề bài chính thức
│   └── opening-question/                            # Kế hoạch & phân công câu hỏi ban đầu (Q1–Q6)
└── notebooks/
    ├── 01_collection_exploration.ipynb              # Thu thập, EDA & tổng quan 6 câu hỏi
    ├── 02a_analysis_workmode_experience.ipynb       # Non-ML Cụm 1: Câu 1 & Câu 2 (Bảo An)
    ├── 02b_analysis_salary_gaps.ipynb               # Non-ML Cụm 2: Câu 3 (Dũng) & Câu 4 (Hoàng)
    ├── 03a_ml_workmode_prediction.ipynb             # ML Classification: Câu 5 (Hoàng)
    ├── 03b_ml_salary_prediction.ipynb               # ML Regression: Câu 6 (Dũng)
    └── 04_summary_reflection.ipynb                  # Tổng kết, Giới hạn, Reflection & Tài liệu tham khảo
```

---

<a id="huong-dan-cai-dat"></a>

## 🚀 Hướng dẫn cài đặt & chạy

### Yêu cầu hệ thống

- Conda (Miniconda hoặc Anaconda).
- Môi trường Conda chuẩn của đồ án là **`min_ds-env`**, khai báo trong [`environment.yml`](environment.yml) (`Python 3.11.5`, `numpy 1.26.0`, `pandas 2.1.1`, `scipy 1.11.3`, `scikit-learn 1.3.1`, `matplotlib 3.8.0`).

### Cài đặt môi trường

```bash
# Cách 1: Giải nén gói nộp bài 24120249-24120254-24120290.zip và cd vào thư mục đó
# Cách 2: Hoặc clone trực tiếp từ GitHub
git clone https://github.com/DungLe939/P4DS-Final-Project.git
cd P4DS-Final-Project

# Tạo môi trường min_ds-env (nếu máy chưa có)
conda env create -f environment.yml

# Kích hoạt môi trường
conda activate min_ds-env

# Đăng ký kernel cho Jupyter (chạy một lần trên mỗi máy)
python -m ipykernel install --user --name min_ds-env --display-name "Python (min_ds-env)"

# Tùy chọn (chỉ dùng khi clone từ Git để diff/merge notebook; bỏ qua nếu giải nén từ .zip):
nbdime config-git --enable
```

### Chạy lần lượt các Notebook

Tệp dữ liệu đã có sẵn tại `data/ai_jobs_salaries_clean.csv` (nếu chưa có, notebook `01` sẽ tự động tải và giải nén từ Kaggle). Mở JupyterLab tại thư mục gốc repo và chọn kernel **`Python (min_ds-env)`**:

```bash
conda activate min_ds-env
jupyter lab
```

Chạy các notebook theo đúng thứ tự:

1. [`notebooks/01_collection_exploration.ipynb`](notebooks/01_collection_exploration.ipynb)
2. [`notebooks/02a_analysis_workmode_experience.ipynb`](notebooks/02a_analysis_workmode_experience.ipynb)
3. [`notebooks/02b_analysis_salary_gaps.ipynb`](notebooks/02b_analysis_salary_gaps.ipynb)
4. [`notebooks/03a_ml_workmode_prediction.ipynb`](notebooks/03a_ml_workmode_prediction.ipynb)
5. [`notebooks/03b_ml_salary_prediction.ipynb`](notebooks/03b_ml_salary_prediction.ipynb)
6. [`notebooks/04_summary_reflection.ipynb`](notebooks/04_summary_reflection.ipynb) *(thuần Markdown tổng kết)*

*(Hoặc thực thi lại hàng loạt toàn bộ các notebook có code từ dòng lệnh tại gốc repo:)*

```bash
for nb in \
  notebooks/01_collection_exploration.ipynb \
  notebooks/02a_analysis_workmode_experience.ipynb \
  notebooks/02b_analysis_salary_gaps.ipynb \
  notebooks/03a_ml_workmode_prediction.ipynb \
  notebooks/03b_ml_salary_prediction.ipynb; do
  jupyter nbconvert --to notebook --execute --inplace \
    --ExecutePreprocessor.kernel_name=min_ds-env \
    --ExecutePreprocessor.timeout=600 "$nb"
done
```

---

<a id="ke-hoach-quy-trinh"></a>

## 🔄 Kế hoạch thực hiện & Quy trình Git

- **Tài liệu đề xuất & ánh xạ câu hỏi ban đầu:** [`documents/opening-question/README.md`](documents/opening-question/README.md) (đối chiếu thứ tự `Q1–Q6` ban đầu sang `Câu 1–6` chính thức).

- **Hướng dẫn xử lý xung đột notebook bằng `nbdime`:** [`documents/guide/nbdime.md`](documents/guide/nbdime.md).

- **Theo dõi tiến độ & review chéo:** [GitHub Issues](https://github.com/DungLe939/P4DS-Final-Project/issues) và [Pull Requests](https://github.com/DungLe939/P4DS-Final-Project/pulls).

### Phân công chi tiết các hạng mục dùng chung

| Hạng mục dùng chung | Lê Tấn Dũng (`24120290`) | Võ Nguyễn Việt Hoàng (`24120249`) | Nguyễn Ngọc Bảo An (`24120254`) |
| :--- | :--- | :--- | :--- |
| **Thiết lập repo & môi trường** | Khởi tạo repo, chuẩn hóa `environment.yml` (`min_ds-env`), cấu hình `nbdime`, tách chuỗi 6 notebook & quản lý PR/Issues | Đồng bộ bố cục đề mục, mục lục và kiểm tra tính nhất quán giữa các notebook | Rà soát chạy tương thích trên `min_ds-env` và kiểm tra đầu ra phần phụ trách |
| **[`01_collection_exploration.ipynb`](notebooks/01_collection_exploration.ipynb)** | Mục 1 (nguồn gốc, giấy phép, thu thập), tổng quan dữ liệu, hoàn thiện biểu đồ & kết luận EDA dẫn sang 6 câu hỏi | Chuẩn hóa EDA theo ngữ nghĩa, kiểm tra ngoại lệ lương (`IQR`/cấp bậc), hồ sơ biến phân loại & kiểm tra trùng lặp | Khám phá chi tiết phân phối biến số (Mục 2.2) và tần suất biến phân loại (Mục 2.3) |
| **[`04_summary_reflection.ipynb`](notebooks/04_summary_reflection.ipynb) & `slides.pdf`** | Khung tổng hợp 6 câu, viết Individual Reflection (Câu 3, 6), review PR chéo & trình bày Câu 3, 6 | Viết Individual Reflection (Câu 4, 5), cập nhật nhận xét phối hợp nhóm & trình bày Câu 4, 5 | Viết Individual Reflection (Câu 1, 2), rà soát tổng thể kết quả & trình bày Câu 1, 2 |

### Quy trình nhánh (Branching Strategy)

Mỗi thành viên phát triển trên nhánh riêng từ `main` (`dungle939`, `hoang/*`, `An/*`) và mở Pull Request để các thành viên còn lại review chéo trước khi gộp vào `main`.

### Các mốc thực hiện chính

| Mốc | Công việc |
| :--- | :--- |
| **`x - 2`** (trước 9:00 AM) | Đẩy dự án lên GitHub, mở GitHub Issue mời review chéo |
| **`x - 2`** (sau 9:00 AM) | Mỗi thành viên review dự án nhóm khác qua GitHub Issue |
| **`x - 1`** | Hoàn thiện theo góp ý, chốt Reflection cá nhân & xuất `slides.pdf`, nộp GitHub & Moodle |
| **`x`** (Presentation Day) | Báo cáo khoảng 15 phút + 10 phút Q&A |

---

<a id="tai-lieu-tham-khao"></a>

## 📚 Tài liệu tham khảo

- [Kaggle Dataset – AI Impact on Jobs & Salaries (2020–2026)](https://www.kaggle.com/datasets/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026)
- [Kaggle Notebook – AI Impact on Jobs & Salaries: Open Data Pipeline](https://www.kaggle.com/code/debayank2024/ai-impact-on-jobs-salaries-open-data-pipeline)
- [GitHub – foorilla/ai-jobs-net-salaries](https://github.com/foorilla/ai-jobs-net-salaries)
- Gmyrek, P., Berg, J., et al. (2025). *Global Index of Occupational Exposure to Generative AI*.

---

<p align="center">
  <i>Thực hiện bởi Nhóm 01 - The Three Bugs 🐛 — FIT@HCMUS 2026</i>
</p>
