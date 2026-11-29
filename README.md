<div align="center">

<img src="https://hcmus.edu.vn/wp-content/uploads/2023/04/Logo-chinh-e1681638380305.png" height="120" alt="HCMUS Logo"/>

# 📊 AI Impact on Jobs & Salaries (2020–2026)
### *Phân tích tác động của AI đến thị trường việc làm và mức lương toàn cầu*

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)](https://matplotlib.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)

> **Đại học Quốc gia TP.HCM — Trường Đại học Khoa học Tự nhiên**  
> Khoa Công nghệ Thông tin · Môn: Lập trình cho khoa học dữ liệu (CSC17104)

</div>

---

## 📋 Mục lục (Table of Contents)

- [Giới thiệu (Overview)](#-giới-thiệu-overview)
- [Thành viên nhóm (Team Members)](#-thành-viên-nhóm-team-members)
- [Bộ dữ liệu & Công việc công khai liên quan (Dataset & Existing Work)](#-bộ-dữ-liệu--công-việc-công-khai-liên-quan-dataset--existing-work)
- [Danh sách 6 câu hỏi & Phân công (Questions & Ownership)](#-danh-sách-6-câu-hỏi--phân-công-questions--ownership)
- [Các phát hiện chính (Key Findings)](#-các-phát-hiện-chính-key-findings)
- [Cấu trúc thư mục (Project Structure)](#-cấu-trúc-thư-mục-project-structure)
- [Hướng dẫn cài đặt & chạy (Setup & Usage)](#-hướng-dẫn-cài-đặt--chạy-setup--usage)
- [Kế hoạch thực hiện & Quy trình Git (Task Management & Workflow)](#-kế-hoạch-thực-hiện--quy-trình-git-task-management--workflow)
- [Tài liệu tham khảo (References)](#-tài-liệu-tham-khảo-references)

---

## 🔍 Giới thiệu (Overview)

Dự án phân tích bộ dữ liệu **AI Impact on Jobs & Salaries (2020–2026)** nhằm khám phá chênh lệch lương, cơ cấu hình thức làm việc, cấp bậc kinh nghiệm và khả năng dự đoán bằng học máy trên thị trường việc làm AI/ML/Data. Dù tên bộ dữ liệu ghi giai đoạn `2020–2026`, tệp CSV thực tế chứa **71.913 bản ghi** khảo sát lương giai đoạn **2020–2025**.

**Quy trình thực hiện:**
1. **Thu thập & Khám phá dữ liệu (`01`):** Kiểm tra nguồn gốc, giấy phép, chất lượng dữ liệu (phân phối, ngoại lệ, giá trị thiếu, quan hệ biến) và tổng quan 6 câu hỏi.
2. **Phân tích thống kê Non-ML (`02a`, `02b`):** Trả lời **4 câu hỏi Non-ML** bao phủ 5/6 tiêu chí chiều sâu (`D2–D6`).
3. **Mô hình hóa học máy ML (`03a`, `03b`):** Trả lời **2 câu hỏi ML** (1 bài toán phân loại nhị phân và 1 bài toán hồi quy) với `Pipeline` chống rò rỉ dữ liệu, cross-validation và phân tích lỗi.
4. **Tổng kết & Nhìn lại (`04`):** Tổng hợp phát hiện chính, giới hạn, hướng phát triển và đánh giá cá nhân của từng thành viên.

---

## 👥 Thành viên nhóm (Team Members)

| STT | Họ và Tên | MSSV | Email | GitHub | Phụ trách chính |
| :-: | :--- | :-: | :--- | :--- | :--- |
| 1 | Võ Nguyễn Việt Hoàng | 24120249 | asimpleemail299@gmail.com | [@Djoko-Vic](https://github.com/Djoko-Vic) | EDA; **Câu 4** (Non-ML) & **Câu 5** (ML Classification) |
| 2 | Nguyễn Ngọc Bảo An | 24120254 | baoanisa0001@gmail.com | [@KMA-K](https://github.com/KMA-K) | EDA; **Câu 1** & **Câu 2** (Non-ML) |
| 3 | Lê Tấn Dũng | 24120290 | lemydung41@gmail.com | [@DungLe939](https://github.com/DungLe939) | EDA; **Câu 3** (Non-ML) & **Câu 6** (ML Regression) |

---

## 📦 Bộ dữ liệu & Công việc công khai liên quan (Dataset & Existing Work)

| Thông tin | Chi tiết |
| :--- | :--- |
| **Tên** | AI Impact on Jobs & Salaries (2020–2026) |
| **Nguồn** | [Kaggle – debayank2024](https://www.kaggle.com/datasets/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026) |
| **Tác giả** | Debayan Bandyopadhyay |
| **Giấy phép** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| **File sử dụng** | `data/ai_jobs_salaries_clean.csv` (`71.913` dòng × `17` cột) và `data/data_dictionary.md` |
| **Mô tả** | Dữ liệu lương tự báo cáo của các công việc AI/ML/Data, kèm nhãn phân loại nghề gần đúng và cờ ngoại lệ lương theo IQR |

**Nguồn dữ liệu gốc:**
- **Dữ liệu lương:** [foorilla/ai-jobs-net-salaries](https://github.com/foorilla/ai-jobs-net-salaries) — khảo sát hàng tuần từ `aijobs.net` (2020–2025), giấy phép CC0 1.0.
- **Tham chiếu phân nhóm nghề AI:** Gmyrek, P., Berg, J., et al. (2025). *Global Index of Occupational Exposure to Generative AI*, giấy phép CC BY.

**Các phân tích công khai hiện có & Điểm khác biệt của nhóm:**
- **Phân tích/notebook công khai đã có:** Theo [`data/data_dictionary.md`](data/data_dictionary.md) trên cùng nguồn Kaggle của `debayank2024`, tác giả bộ dữ liệu cung cấp notebook công khai đi kèm ([*AI Impact on Jobs & Salaries — Open Data Pipeline*](https://www.kaggle.com/code/debayank2024/ai-impact-on-jobs-salaries-open-data-pipeline)) để làm sạch dữ liệu khảo sát, gắn cờ `salary_outlier_flag` (theo quy tắc 1,5×IQR toàn mẫu) và ánh xạ thủ công các cột `role_family`, `isco_group_hint`.
- **Điểm khác biệt của nhóm (`01 - The Three Bugs`):** Nhóm kiểm chứng lại chất lượng ánh xạ ở notebook `01` (phát hiện `56,37%` bản ghi thuộc `Other / Unclassified` và thiếu `isco_group_hint`), nên không dùng `role_family` làm phép đo phơi nhiễm AI; thay vào đó nhóm trả lời **6 câu hỏi định lượng mới**: kiểm soát đồng thời biến nhiễu theo nhóm tương đương (`D4` ở Câu 1, Câu 3, Câu 4), kiểm tra độ nhạy dưới các bộ lọc thay thế (`D6` ở Câu 2, Câu 3, Câu 4), ước lượng khoảng tin cậy bootstrap 95% (`D5` cho cả trung vị lẫn IQR ở Câu 4), và thiết kế **2 bài toán học máy** chia tập theo thời gian chống rò rỉ dữ liệu kèm phân tích lỗi theo nhóm (`Câu 5`, `Câu 6`).

---

## ❓ Danh sách 6 câu hỏi & Phân công (Questions & Ownership)

| Mã | Câu hỏi nghiên cứu | Phụ trách | Loại & Tiêu chí | Notebook |
| :---: | :--- | :--- | :--- | :--- |
| **Câu 1** | Trong cùng năm ghi nhận, quốc gia cư trú, chức danh, cấp kinh nghiệm và loại hình việc làm, lương trung vị nhóm Remote (nội địa & quốc tế) chênh bao nhiêu USD so với On-site nội địa? | Nguyễn Ngọc Bảo An (`24120254`) | **Non-ML:** `D3 + D4` | [`02a_analysis_workmode_experience.ipynb`](notebooks/02a_analysis_workmode_experience.ipynb) |
| **Câu 2** | Giai đoạn 2020–2025, cơ cấu bốn cấp kinh nghiệm (`EN`, `MI`, `SE`, `EX`) thay đổi ra sao giữa nhóm chức danh `AI/ML` (nhận diện qua từ khóa) và `Nhóm còn lại` giữa `2020–2023` và `2024–2025`, có giữ chiều khi lọc `US + FT` hoặc bỏ năm 2023? | Nguyễn Ngọc Bảo An (`24120254`) | **Non-ML:** `D2 + D3 + D6` | [`02a_analysis_workmode_experience.ipynb`](notebooks/02a_analysis_workmode_experience.ipynb) |
| **Câu 3** | Tại Mỹ (`FT`, 2023–2025), khi so trong cùng cấp kinh nghiệm và hình thức làm việc, lương trung vị của `Machine Learning Engineer` và `AI Engineer` chênh bao nhiêu so với `Data Engineer`, thay đổi thế nào theo năm và giữ chiều không dưới kiểm tra độ nhạy `M` / bỏ ngoại lệ / đổi mốc `Data Scientist`? | Lê Tấn Dũng (`24120290`) | **Non-ML:** `D4 + D6` *(kèm `D2`, `D3`)* | [`02b_analysis_salary_gaps.ipynb`](notebooks/02b_analysis_salary_gaps.ipynb) |
| **Câu 4** | Tại công ty quy mô vừa (`M`) ở Mỹ (`FT`, 2024–2025), lương trung vị và IQR giữa bậc Senior và Mid trong từng chức danh (33 chức danh đủ mẫu) chênh bao nhiêu %, biến động thế nào qua năm (kèm bootstrap 95%) và thay đổi ra sao ở ngưỡng 50 dòng/ô? | Võ Nguyễn Việt Hoàng (`24120249`) | **Non-ML:** `D2 + D3 + D4 + D5 + D6` | [`02b_analysis_salary_gaps.ipynb`](notebooks/02b_analysis_salary_gaps.ipynb) |
| **Câu 5** | Với bản ghi khảo sát có đủ 6 trường đầu vào (`job_title`, `experience_level`, `company_size`, `salary_in_usd`, `employee_residence`, `company_location`) nhưng thiếu `work_mode`, mô hình gợi ý nhãn `On-site` hay `Remote` chính xác đến đâu trên chia ngẫu nhiên 80/20 và chia theo năm 2025? | Võ Nguyễn Việt Hoàng (`24120249`) | **ML (Classification):** Random 80/20 + Time split + `TargetEncoder` | [`03a_ml_workmode_prediction.ipynb`](notebooks/03a_ml_workmode_prediction.ipynb) |
| **Câu 6** | Từ 4 đặc trưng vị trí (`job_title`, `experience_level`, `work_mode`, `company_size`), mô hình học trên dữ liệu Mỹ (`FT`, 2020–2024) dự đoán `salary_in_usd` năm 2025 chính xác đến đâu so với mốc luôn đoán trung vị, và sai số lớn nhất nằm ở nhóm nào? | Lê Tấn Dũng (`24120290`) | **ML (Regression):** Time split + `Pipeline` + Error Analysis | [`03b_ml_salary_prediction.ipynb`](notebooks/03b_ml_salary_prediction.ipynb) |

---

## 💡 Các phát hiện chính (Key Findings)

- **Đặc điểm mẫu EDA (`01`):** Dữ liệu có phân phối lương lệch phải mạnh (trung vị **138.750 USD**, P99 **391.000 USD**, `1.754` ngoại lệ theo IQR) và dồn mạnh vào **2024–2025 (`91,74%`)**, Mỹ (**`83,64%`**), quy mô `M` (**`97,49%`**) và việc toàn thời gian (**`98,96%`**).
- **Câu 1 (Remote không mặc định lương cao hơn On-site):** Trên `97` cặp nội địa đủ ngưỡng `30` bản ghi mỗi phía (Mỹ & Canada, 2022–2025), `58` cặp có lương Remote nội địa thấp hơn On-site với trung vị chênh lệch **`−2.750 USD`** (năm 2025 tại Mỹ là `−4.080,50 USD`, tại Canada là `+17.739,25 USD`); `Remote quốc tế` chỉ ghép được `7` cặp và `0` cặp đạt ngưỡng 30.
- **Câu 2 (Dịch chuyển cơ cấu kinh nghiệm):** Tỷ trọng Mid-level tăng mạnh giữa `2020–2023` và `2024–2025` (`+7,51 pp` ở `AI/ML`, `+8,29 pp` ở `Nhóm còn lại`), trong khi `Entry-level` ở `AI/ML` giảm `−2,62 pp` trên toàn mẫu nhưng đổi chiều sang `+0,58 pp` khi lọc riêng `US + FT`.
- **Câu 3 (Phân hóa `On-site` vs `Remote` ở nghề AI):** Trong 3 nhóm đủ mẫu tại Mỹ (`MI–On-site`, `SE–On-site`, `SE–Remote`), `Machine Learning Engineer` cao hơn `Data Engineer` từ `+20,17%` đến `+32,54%`, mở rộng ở `On-site` (`+5,59 pp`, `+10,96 pp`) nhưng lại **thu hẹp `-3,01 pp` ở `SE–Remote`**; khi bỏ `2,65%` ngoại lệ lương, mức tăng trung bình của `MLE` giảm từ `+4,51 pp` xuống `+1,03 pp` (còn `AI Engineer` giữ ổn định `+6,87 → +6,37 pp`).
- **Câu 4 (Bất định mẫu ở chênh lệch Senior–Mid):** Trung vị Senior cao hơn Mid ở 31/33 chức danh năm 2025 (`Associate` thấp hơn khoảng `15%`), nhưng với khoảng bootstrap 95%, **chỉ duy nhất `Data Scientist` (`+9,49 pp`, CI 95%: `+1,24` đến `+17,98`, `n = 2.128`)** có khoảng không chứa `0`; biến động lớn chủ yếu tập trung ở các chức danh cỡ mẫu nhỏ (`n < 150`).
- **Câu 5 & Câu 6 (Giới hạn thông tin của các đặc trưng cơ bản trong ML):** Ở bài toán gợi ý `work_mode` (**Câu 5**), `Rừng ngẫu nhiên` được chọn ở cả hai thiết lập với `macro-F1` `0,5497` (ngẫu nhiên 80/20) và `0,5470` (năm 2025; `Hồi quy logistic` đạt `0,5337`), nhưng trong số các dòng được gợi ý `Remote`, chỉ khoảng `30%–32%` là nhãn thật. Ở bài toán dự đoán lương (**Câu 6**), `Ridge (alpha=10.0)` dự đoán lương 2025 đạt `MAE = 50.667 USD` (giảm `11,82%` so với baseline `57.456 USD`, vượt `RandomForestRegressor`), chủ yếu nhờ `experience_level` và `job_title` nhưng vẫn bị kéo dự đoán về giữa ở nhóm lương cao (`> 179.000 USD`, median signed error `−54.932 USD`).

> **Điểm phát hiện bất ngờ nhất (Most Surprising Insight):** Trên toàn mẫu EDA (`01`), lương trung vị nhóm `Remote` nhỉnh hơn `On-site` `+1.700 USD` (`140.000` so với `138.300 USD`), nhưng khi kiểm soát đồng thời 5 yếu tố ở **Câu 1**, `58/97` cặp nội địa đủ mẫu lại cho thấy `Remote` thấp hơn với trung vị `−2.750 USD` (Mỹ 2025 là `−4.080,50 USD`, trái ngược Canada `+17.739,25 USD`); tương tự ở **Câu 4**, có tới `32/33` chức danh có khoảng bootstrap 95% của biến động Senior–Mid chứa `0`, còn ở **Câu 6** mô hình tuyến tính `Ridge` lại vượt `RandomForestRegressor`.

---

## 📁 Cấu trúc thư mục (Project Structure)

```
P4DS-Final-Project/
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
    ├── 02a_analysis_workmode_experience.ipynb       # Non-ML Cụm 1: Câu 1 & Câu 2 (An)
    ├── 02b_analysis_salary_gaps.ipynb               # Non-ML Cụm 2: Câu 3 (Dũng) & Câu 4 (Hoàng)
    ├── 03a_ml_workmode_prediction.ipynb             # ML Classification: Câu 5 (Hoàng)
    ├── 03b_ml_salary_prediction.ipynb               # ML Regression: Câu 6 (Dũng)
    └── 04_summary_reflection.ipynb                  # Tổng kết Key findings, giới hạn, Reflection & References
```

---

## 🚀 Hướng dẫn cài đặt & chạy (Setup & Usage)

### Yêu cầu hệ thống
- Conda (Miniconda hoặc Anaconda)
- Môi trường Conda chuẩn của đồ án là **`min_ds-env`**, được khai báo trong [`environment.yml`](environment.yml) (`Python 3.11.5`, `numpy 1.26.0`, `pandas 2.1.1`, `scikit-learn 1.3.1`, `matplotlib 3.8.0`). Dùng môi trường này cho toàn bộ notebook và lệnh `nbdime`.

### Cài đặt

```bash
# Clone repository
git clone https://github.com/DungLe939/P4DS-Final-Project.git
cd P4DS-Final-Project

# Chỉ tạo nếu máy chưa có môi trường min_ds-env
conda env create -f environment.yml

# Kích hoạt môi trường mỗi lần mở terminal mới
conda activate min_ds-env

# Đăng ký kernel của môi trường này cho Jupyter (mỗi máy chạy một lần)
python -m ipykernel install --user --name min_ds-env --display-name "Python (min_ds-env)"

# Bật diff/merge notebook bằng nbdime cho repo này (mỗi máy chạy một lần)
nbdime config-git --enable
```

### Chạy lần lượt các Notebook

Dữ liệu đã có sẵn trong `data/ai_jobs_salaries_clean.csv` (hoặc được tải tự động trong notebook `01` nếu chưa có). Mở JupyterLab từ thư mục gốc repo và chọn kernel **Python (min_ds-env)**:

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
6. [`notebooks/04_summary_reflection.ipynb`](notebooks/04_summary_reflection.ipynb)

*(Hoặc chạy lại hàng loạt từ dòng lệnh tại gốc repo:)*

```bash
for nb in \
  notebooks/01_collection_exploration.ipynb \
  notebooks/02a_analysis_workmode_experience.ipynb \
  notebooks/02b_analysis_salary_gaps.ipynb \
  notebooks/03a_ml_workmode_prediction.ipynb \
  notebooks/03b_ml_salary_prediction.ipynb \
  notebooks/04_summary_reflection.ipynb; do
  jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=min_ds-env "$nb"
done
```

---

## 🔄 Kế hoạch thực hiện & Quy trình Git (Task Management & Workflow)

- **Tài liệu đề xuất & đối chiếu câu hỏi ban đầu:** [`documents/opening-question/README.md`](documents/opening-question/README.md) (kèm bảng ánh xạ `Q1–Q6` sang `Câu 1–6`).
- **Hướng dẫn dùng `nbdime` khi merge notebook:** [`documents/guide/nbdime.md`](documents/guide/nbdime.md).

- **Bảng quản lý công việc & theo dõi tiến độ nhóm:** [GitHub Issues — P4DS-Final-Project](https://github.com/DungLe939/P4DS-Final-Project/issues) và [Pull Requests](https://github.com/DungLe939/P4DS-Final-Project/pulls).

### Phân công chi tiết các phần dùng chung

| Hạng mục dùng chung | Lê Tấn Dũng (`24120290`) | Võ Nguyễn Việt Hoàng (`24120249`) | Nguyễn Ngọc Bảo An (`24120254`) |
| :--- | :--- | :--- | :--- |
| **Thiết lập repo & môi trường** | Khởi tạo repo, chuẩn hóa `environment.yml` (`min_ds-env`), cấu hình `nbdime`, tách chuỗi 6 notebook & quản lý PR/Issues | Đồng bộ bố cục đề mục, mục lục và kiểm tra tính nhất quán giữa các notebook | Rà soát chạy tương thích trên `min_ds-env` và kiểm tra đầu ra phần phụ trách |
| **[`01_collection_exploration.ipynb`](notebooks/01_collection_exploration.ipynb)** | Mục 1 (nguồn gốc, giấy phép, thu thập), tổng quan dữ liệu, hoàn thiện biểu đồ & kết luận EDA dẫn sang 6 câu hỏi | Chuẩn hóa EDA theo ngữ nghĩa, kiểm tra ngoại lệ lương (`IQR`/cấp bậc), hồ sơ biến phân loại & kiểm tra trùng lặp | Khám phá chi tiết phân phối biến số (Mục 2.2) và tần suất biến phân loại (Mục 2.3) |
| **[`04_summary_reflection.ipynb`](notebooks/04_summary_reflection.ipynb) & `slides.pdf`** | Khung tổng hợp 6 câu, viết Individual Reflection (Câu 3, 6), review PR chéo & trình bày Câu 3, 6 | Viết Individual Reflection (Câu 4, 5), cập nhật nhận xét phối hợp nhóm & trình bày Câu 4, 5 | Viết Individual Reflection (Câu 1, 2), rà soát tổng thể kết quả & trình bày Câu 1, 2 |

### Branching Strategy

Mỗi thành viên làm việc trên nhánh riêng theo tài khoản GitHub (`dungle939`, `hoang/q3-q4-review`, `hoang/chore`, `An/data_exploration`, `An/q5-q6`) và tạo Pull Request review chéo trước khi gộp vào `main`.

### Các mốc chính

| Mốc | Công việc |
| :--- | :--- |
| **x - 2** (trước 9:00 AM) | Upload dự án lên GitHub, mở GitHub Issue mời review chéo |
| **x - 2** (sau 9:00 AM) | Mỗi thành viên review dự án nhóm khác qua GitHub Issue |
| **x - 1** | Hoàn thiện theo review, điền Reflection cá nhân & xuất `slides.pdf`, nộp GitHub & Moodle |
| **x** (Presentation Day) | Báo cáo online khoảng 15 phút + 10 phút Q&A |

---

## 📚 Tài liệu tham khảo (References)

- [Kaggle – AI Impact on Jobs & Salaries (2020–2026)](https://www.kaggle.com/datasets/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026)
- [Kaggle Notebook – AI Impact on Jobs & Salaries: Open Data Pipeline](https://www.kaggle.com/code/debayank2024/ai-impact-on-jobs-salaries-open-data-pipeline)
- [foorilla/ai-jobs-net-salaries](https://github.com/foorilla/ai-jobs-net-salaries)
- Gmyrek, P., Berg, J., et al. (2025). *Global Index of Occupational Exposure to Generative AI*.

---

<p align="center">
  <i>Made with ❤️ by Nhóm 01 - The Three Bugs 🐛 — HCMUS 2026</i>
</p>
