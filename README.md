<div align="center">

<img src="https://hcmus.edu.vn/wp-content/uploads/2023/04/Logo-chinh-e1681638380305.png" height="120" alt="HCMUS Logo"/>

# 📊 AI Impact on Jobs & Salaries (2020–2026)
### *Phân tích tác động của AI đến thị trường việc làm và mức lương toàn cầu*

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)](https://matplotlib.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

> **Đại học Quốc gia TP.HCM — Trường Đại học Khoa học Tự nhiên**  
> Khoa Công nghệ Thông tin · Môn: Lập trình cho Khoa học Dữ liệu (CSC17104)

</div>

---

## 📋 Mục lục (Table of Contents)

- [Giới thiệu (Overview)](#-giới-thiệu-overview)
- [Thành viên nhóm & Phân công (Team & Task Breakdown)](#-thành-viên-nhóm--phân-công-team--task-breakdown)
- [Bộ dữ liệu & Nguồn tham khảo công khai (Dataset)](#-bộ-dữ-liệu--nguồn-tham-khảo-công-khai-dataset)
- [Danh sách 6 câu hỏi & Phát hiện chính (Questions & Key Findings)](#-danh-sách-6-câu-hỏi--phát-hiện-chính-questions--key-findings)
- [Cấu trúc thư mục (Project Structure)](#-cấu-trúc-thư-mục-project-structure)
- [Hướng dẫn cài đặt & chạy (Setup & Usage)](#-hướng-dẫn-cài-đặt--chạy-setup--usage)
- [Kế hoạch thực hiện & Quy trình Git (Task Management & Workflow)](#-kế-hoạch-thực-hiện--quy-trình-git-task-management--workflow)
- [Tài liệu tham khảo (References)](#-tài-liệu-tham-khảo-references)

---

## 🔍 Giới thiệu (Overview)

Dự án thực hiện quy trình khoa học dữ liệu hoàn chỉnh trên bộ dữ liệu khảo sát lương ngành AI/ML/Data (**71.913 bản ghi, 17 cột**, giai đoạn 2020–2025) nhằm tìm hiểu chênh lệch lương theo nhóm nghề AI, theo cấp kinh nghiệm, theo hình thức làm việc, sự dịch chuyển cơ cấu nhân sự theo thời gian, cùng hai bài toán học máy dự đoán mức lương USD và gợi ý nhãn hình thức làm việc.

---

## 👥 Thành viên nhóm & Phân công (Team & Task Breakdown)

### Danh sách thành viên và câu hỏi phụ trách

| STT | Họ và Tên | MSSV | Email | GitHub | Câu hỏi phụ trách |
| :-: | :--- | :-: | :--- | :--- | :--- |
| 1 | Võ Nguyễn Việt Hoàng | `24120249` | asimpleemail299@gmail.com | [@Djoko-Vic](https://github.com/Djoko-Vic) | **Câu 2** (Non-ML: chênh lệch lương Senior–Mid) · **Câu 6** (ML: dự đoán hình thức làm việc) |
| 2 | Nguyễn Ngọc Bảo An | `24120254` | baoanisa0001@gmail.com | [@KMA-K](https://github.com/KMA-K) | **Câu 3** (Non-ML: so sánh lương Remote–On-site) · **Câu 4** (Non-ML: cơ cấu cấp kinh nghiệm AI/ML) |
| 3 | Lê Tấn Dũng | `24120290` | lemydung41@gmail.com | [@DungLe939](https://github.com/DungLe939) | **Câu 1** (Non-ML: chênh lệch lương AI/ML vs Data Engineer) · **Câu 5** (ML: dự đoán lương USD theo thời gian) |

### Phân công chi tiết các phần dùng chung

| Hạng mục dùng chung | Lê Tấn Dũng (`24120290`) | Võ Nguyễn Việt Hoàng (`24120249`) | Nguyễn Ngọc Bảo An (`24120254`) |
| :--- | :--- | :--- | :--- |
| **Thiết lập repo & môi trường** | Khởi tạo repo, chuẩn hóa `environment.yml` (`min_ds-env`), cấu hình `nbdime`, quản lý PR/Issues | Đồng bộ chuỗi notebook, chuẩn hóa bố cục đề mục và mục lục giữa các notebook | Rà soát tương thích chạy notebook trên `min_ds-env` |
| **Thu thập & Khám phá dữ liệu (`01_collection_exploration.ipynb`)** | Mục 1 (nguồn gốc, giấy phép, thu thập), tổng quan dữ liệu, tinh chỉnh biểu đồ & kết luận EDA dẫn sang 6 câu hỏi | Chuẩn hóa EDA theo ngữ nghĩa, kiểm tra ngoại lệ lương (`IQR`/cấp bậc), hồ sơ biến phân loại & kiểm tra trùng lặp | Khám phá chi tiết phân phối biến số (Mục 2.2) và tần suất biến phân loại (Mục 2.3) |
| **Tổng hợp, Reflection & Slide (`04_summary_reflection.ipynb` / `slides.pdf`)** | Tổng hợp bảng kết quả chung, viết Individual Reflection (Câu 1, 5), review PR chéo & trình bày phần Câu 1, 5 | Tổng hợp nhận xét nhóm, biên soạn khung `slides.pdf`, viết Individual Reflection (Câu 2, 6) & trình bày phần Câu 2, 6 | Viết Individual Reflection (Câu 3, 4), rà soát tổng thể kết quả & trình bày phần Câu 3, 4 |

---

## 📦 Bộ dữ liệu & Nguồn tham khảo công khai (Dataset)

| Thông tin | Chi tiết |
| :--- | :--- |
| **Tên** | AI Impact on Jobs & Salaries (2020–2026) |
| **Nguồn** | [Kaggle – debayank2024](https://www.kaggle.com/datasets/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026) |
| **Tác giả** | Debayan Bandyopadhyay |
| **Giấy phép** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| **File sử dụng** | `data/ai_jobs_salaries_clean.csv` (71.913 dòng × 17 cột) |
| **Nguồn gốc thành phần** | Lương khảo sát từ [foorilla/ai-jobs-net-salaries](https://github.com/foorilla/ai-jobs-net-salaries) (aijobs.net, CC0 1.0) và điểm phơi nhiễm AI của Gmyrek, Berg et al. (2025, CC BY) |

**Khai báo nguồn công khai liên quan (Existing work):** Bộ dữ liệu gốc từ aijobs.net và bản tổng hợp trên Kaggle có nhiều notebook công khai thực hiện thống kê mô tả tổng quan (lương trung bình theo năm, chức danh hoặc quốc gia). Nhóm tự xây dựng toàn bộ 6 câu hỏi và mã nguồn phân tích theo hướng kiểm soát biến nhiễu trong từng phân nhóm (`D4`), lượng hóa bất định bằng khoảng bootstrap 95% (`D5`), kiểm tra độ nhạy theo quy mô công ty/ngoại lệ/ngưỡng cỡ mẫu (`D6`), đồng thời áp dụng chia tập theo thời gian và phân tích lỗi chi tiết cho hai bài toán học máy — không sao chép câu hỏi hay code từ các notebook công khai.

---

## 🧭 Danh sách 6 câu hỏi & Phát hiện chính (Questions & Key Findings)

1. **Câu 1 (Dũng — Non-ML, `D2, D3, D4, D6`):** *Lương trung vị của `Machine Learning Engineer` và `AI Engineer` chênh bao nhiêu so với `Data Engineer` (và `Data Scientist`) khi cố định cùng cấp bậc và hình thức làm việc tại Mỹ (2023–2025)?*
   - **Phát hiện chính:** Cả `MLE` (+20,17% đến +32,54%) và `AI Engineer` (+5,84% đến +21,03%) đều cao hơn `Data Engineer` ở mọi phân nhóm đủ mẫu; chiều chênh lệch giữ nguyên 100% khi lọc công ty quy mô `M` hoặc loại bỏ ngoại lệ lương. Đáng chú ý, `MLE` nới rộng ở nhóm `On-site` (+5,59 đến +10,96 pp) nhưng lại thu hẹp ở `SE–Remote` (−3,01 pp).
2. **Câu 2 (Hoàng — Non-ML, `D2, D3, D4, D5, D6`):** *Trong cùng chức danh (công ty vừa tại Mỹ, 2024–2025), lương trung vị và độ rộng IQR giữa bậc Senior và Mid chênh nhau bao nhiêu và thay đổi ra sao?*
   - **Phát hiện chính:** Trên 33 chức danh đủ mẫu (38.352 dòng), Senior hưởng trung vị cao hơn Mid ở 31/33 chức danh năm 2025 (riêng `Associate` ngược chiều, âm ~15% cả hai năm). Tuy nhiên khi gắn khoảng bootstrap 95%, **chỉ duy nhất `Data Scientist`** có thay đổi chênh trung vị đáng tin cậy (+9,49 pp, CI `+1,24` đến `+17,98`), 0/33 chức danh có thay đổi IQR loại trừ 0, và mọi cú nhảy lớn đều tập trung ở nhóm ít mẫu (`n < 150`).
3. **Câu 3 (An — Non-ML, `D3, D4`):** *Khi ghép theo cùng quốc gia cư trú, chức danh, cấp bậc, loại hình việc làm và năm, lương trung vị Remote (nội địa và quốc tế) chênh bao nhiêu so với On-site nội địa?*
   - **Phát hiện chính:** Không có lợi thế lương nhất quán cho làm việc từ xa: trong 97 cặp Remote nội địa đủ mẫu (`n ≥ 30` mỗi phía, Mỹ và Canada 2022–2025), 58 cặp có lương Remote thấp hơn On-site (trung vị chênh lệch `−2.750 USD`), nhưng phân hóa mạnh theo quốc gia năm 2025 (Mỹ `−4.080,50 USD`, Canada `+17.739,25 USD`). Remote quốc tế chỉ ghép được 7 cặp và không cặp nào đạt `n ≥ 30`.
4. **Câu 4 (An — Non-ML, `D2, D3, D6`):** *Giai đoạn 2020–2025, cơ cấu bốn cấp kinh nghiệm (`EN, MI, SE, EX`) dịch chuyển khác nhau thế nào giữa nhóm chức danh AI/ML và nhóm còn lại?*
   - **Phát hiện chính:** Nhóm AI/ML luôn có tỷ trọng `SE` cao hơn và `EN` thấp hơn nhóm còn lại. Từ 2020–2023 sang 2024–2025, tỷ trọng `MI` tăng đồng loạt (+7,51 pp ở AI/ML và +8,29 pp ở nhóm còn lại), còn `SE` giảm trên toàn mẫu — nhưng kiểm tra độ nhạy cho thấy chiều biến động của `EN` và `SE` ở nhóm AI/ML phụ thuộc mạnh vào phạm vi `US–FT` và việc có giữ năm 2023 hay không.
5. **Câu 5 (Dũng — ML Regression):** *Mô hình học trên 2020–2024 dự đoán `salary_in_usd` năm 2025 (`FT`, Mỹ) từ 4 đặc trưng vị trí chính xác đến đâu so với mốc trung vị, và sai số lớn nhất nằm ở đâu?*
   - **Phát hiện chính:** `Ridge (alpha=10.0)` đạt `MAE = 50.667 USD` trên Test 2025 (giảm 11,82% so với mốc trung vị `57.456 USD`) và vượt `RandomForestRegressor` ổn định qua cả CV lẫn Test. Sai số lớn nhất rơi vào cấp `EX` (`62.079 USD`), chức danh mới chưa gặp (`58.201 USD`) và nhóm lương cao `> 179.000 USD` (`MAE = 71.107 USD`), trong khi `work_mode` và `company_size` có mức ảnh hưởng gần 0.
6. **Câu 6 (Hoàng — ML Classification):** *Với 6 trường đầu vào có sẵn trên bản ghi khảo sát thiếu `work_mode`, mô hình gợi ý nhãn `On-site` hay `Remote` chính xác đến đâu?*
   - **Phát hiện chính:** Trên tập lệch lớp (~75,6% `On-site` vs ~24,4% `Remote`), mô hình được chọn đạt `macro-F1 = 0,5497` (chia ngẫu nhiên 80/20, rừng ngẫu nhiên) và `0,5337` (chia theo năm sang 2025, hồi quy logistic), vượt mốc luôn đoán `On-site` (`0,4304` và `0,4342`). Điểm bất ngờ là cấp `SE` đông mẫu nhất nhưng tỷ lệ đoán sai cao nhất (`57,26%` và `52,51%`), còn precision lớp `Remote` chỉ ~29–32% nên mô hình chỉ nên dùng để gợi ý người rà soát kiểm tra lại.

---

## 📁 Cấu trúc thư mục (Project Structure)

```text
P4DS-Final-Project/
├── README.md                                  # Mô tả dự án, phân công và hướng dẫn chạy
├── environment.yml                            # Môi trường Conda chuẩn (min_ds-env)
├── LLM_USAGE.md                               # Nhật ký sử dụng công cụ LLM theo quy định môn học
├── slides.pdf                                 # Slide thuyết trình cuối kỳ (~15 phút + 10 phút Q&A)
├── data/
│   ├── ai_jobs_salaries_clean.csv             # Dữ liệu chính đã làm sạch (71.913 dòng × 17 cột)
│   └── data_dictionary.md                     # Từ điển mô tả chi tiết 17 cột
├── notebooks/
│   ├── 01_collection_exploration.ipynb        # Thu thập dữ liệu và khám phá tổng quan (EDA)
│   ├── 02_analysis.ipynb                      # Phân tích 4 câu hỏi Non-ML (Câu 1–4) & Reflection
│   └── 03_ml_question.ipynb                   # Hai câu hỏi học máy (Câu 5–6)
└── documents/
    ├── guide/nbdime.md                        # Hướng dẫn diff/merge notebook bằng nbdime
    ├── materials/CSC17104_2026_Final_Project.pdf
    └── opening-question/                      # Tài liệu đặc tả câu hỏi của từng thành viên
```

---

## 🚀 Hướng dẫn cài đặt & chạy (Setup & Usage)

### 1. Cài đặt môi trường `min_ds-env`

```bash
# Clone repository
git clone https://github.com/DungLe939/P4DS-Final-Project.git
cd P4DS-Final-Project

# Tạo môi trường chuẩn của đồ án (nếu máy chưa có)
conda env create -f environment.yml
conda activate min_ds-env

# Đăng ký kernel cho Jupyter (chạy một lần)
python -m ipykernel install --user --name min_ds-env --display-name "Python (min_ds-env)"

# Bật nbdime để diff/merge file .ipynb (chạy một lần)
nbdime config-git --enable
```

### 2. Chạy chuỗi notebook theo thứ tự

Mở JupyterLab (`jupyter lab`) hoặc VS Code, chọn kernel **`Python (min_ds-env)`**, và chạy tuần tự từ đầu đến cuối (Restart & Run All):

1. `notebooks/01_collection_exploration.ipynb` — Kiểm tra dữ liệu nguồn, chất lượng dữ liệu và các quan sát EDA nền tảng.
2. `notebooks/02_analysis.ipynb` — Phân tích 4 câu hỏi Non-ML (Câu 1–4) và phần nhìn lại quá trình.
3. `notebooks/03_ml_question.ipynb` — Huấn luyện, kiểm tra chéo, đánh giá và phân tích lỗi cho 2 câu hỏi ML (Câu 5–6).

*(File dữ liệu `data/ai_jobs_salaries_clean.csv` đã nằm sẵn trong thư mục `data/`; các notebook tự xác định đường dẫn tương đối từ thư mục gốc repo hoặc `notebooks/`.)*

---

## 📅 Kế hoạch thực hiện & Quy trình Git (Task Management & Workflow)

- **Bảng quản lý công việc & theo dõi tiến độ nhóm:** [GitHub Issues — P4DS-Final-Project](https://github.com/DungLe939/P4DS-Final-Project/issues) và [Pull Requests](https://github.com/DungLe939/P4DS-Final-Project/pulls).
- **Hướng dẫn diff/merge notebook bằng `nbdime`:** [documents/guide/nbdime.md](documents/guide/nbdime.md).

### Chiến lược nhánh & phối hợp

```text
main
├── dungle939             # Nhánh làm việc của Lê Tấn Dũng (Câu 1, Câu 5)
├── hoang/*               # Nhánh làm việc của Võ Nguyễn Việt Hoàng (Câu 2, Câu 6, đồng bộ bố cục)
└── An/*                  # Nhánh làm việc của Nguyễn Ngọc Bảo An (Câu 3, Câu 4)
```

1. Mỗi thành viên tạo nhánh riêng từ `main` để phát triển phần câu hỏi mình phụ trách.
2. Trước khi mở PR, kéo `origin/main` về đồng bộ, xử lý xung đột `.ipynb` bằng `nbdime` và chạy lại notebook sạch trên kernel `Python (min_ds-env)`.
3. Các thành viên review PR chéo qua GitHub trước khi merge vào `main`; mọi người đều nắm được phương pháp và kết quả của cả 6 câu để sẵn sàng cho phần hỏi đáp cá nhân.

### Các mốc chính (Milestones)

| Mốc | Công việc |
| :--- | :--- |
| **x − 2** (trước 9:00 AM) | Đẩy phiên bản đầy đủ lên GitHub, mở GitHub Issue mời review chéo |
| **x − 2** (sau 9:00 AM) | Review dự án nhóm khác qua GitHub Issue |
| **x − 1** | Hoàn thiện theo góp ý review, kiểm tra tổng thể và nộp bản cuối lên GitHub & Moodle |
| **x** (Presentation Day) | Báo cáo ~15 phút (mỗi thành viên trình bày 2 câu hỏi phụ trách) + 10 phút Q&A |

---

## 📚 Tài liệu tham khảo (References)

- [Kaggle – AI Impact on Jobs & Salaries (2020–2026)](https://www.kaggle.com/datasets/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026)
- [foorilla/ai-jobs-net-salaries](https://github.com/foorilla/ai-jobs-net-salaries)
- Gmyrek, P., Berg, J., et al. (2025). *Global Index of Occupational Exposure to Generative AI*.

---

<p align="center">
  <i>Made with ❤️ by Nhóm 01 - The Three Bugs 🐛 — HCMUS 2026</i>
</p>
