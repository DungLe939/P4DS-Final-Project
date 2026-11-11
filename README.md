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
- [Bộ dữ liệu (Dataset)](#-bộ-dữ-liệu-dataset)
- [Cấu trúc thư mục (Project Structure)](#-cấu-trúc-thư-mục-project-structure)
- [Hướng dẫn cài đặt & chạy (Setup & Usage)](#-hướng-dẫn-cài-đặt--chạy-setup--usage)
- [Kế hoạch thực hiện (Task Management)](#-kế-hoạch-thực-hiện-task-management)
- [Quy trình làm việc nhóm (Workflow)](#-quy-trình-làm-việc-nhóm-workflow)

---

## 🔍 Giới thiệu (Overview)

Dự án phân tích bộ dữ liệu **AI Impact on Jobs & Salaries (2020–2026)** nhằm khám phá tác động của trí tuệ nhân tạo (AI) đến thị trường việc làm và mức lương trên toàn cầu. Bộ dữ liệu kết hợp dữ liệu lương tự báo cáo từ các công việc AI/ML/Data với **điểm phơi nhiễm AI** (AI-exposure risk scores) theo ngành nghề, giúp phân tích cách AI đang tái định hình cơ cấu lương và vai trò công việc.

**Quy trình thực hiện:**
1. **Thu thập dữ liệu (Collecting Data):** Tìm hiểu nguồn gốc và giấy phép sử dụng dữ liệu.
2. **Khám phá dữ liệu (Exploring Data):** Phân tích tổng quan, kiểm tra chất lượng dữ liệu.
3. **Đặt câu hỏi ý nghĩa (Asking Meaningful Questions):** Xác định các câu hỏi nghiên cứu có giá trị.
4. **Tiền xử lý & Phân tích (Preprocessing & Analyzing):** Trả lời từng câu hỏi bằng code và trực quan hóa.

---

## 👥 Thành viên nhóm (Team Members)

| STT | Họ và Tên | MSSV | Email | GitHub |
| :-: | :--- | :-: | :--- | :--- |
| 1 | Võ Nguyễn Việt Hoàng | 24120249 | asimpleemail299@gmail.com | [@Djoko-Vic](https://github.com/Djoko-Vic) |
| 2 | Nguyễn Ngọc Bảo An | 24120254 | baoanisa0001@gmail.com | [@KMA-K](https://github.com/KMA-K) |
| 3 | Lê Tấn Dũng | 24120290 | lemydung41@gmail.com | [@DungLe939](https://github.com/DungLe939) |

---

## 📦 Bộ dữ liệu (Dataset)

| Thông tin | Chi tiết |
| :--- | :--- |
| **Tên** | AI Impact on Jobs & Salaries (2020–2026) |
| **Nguồn** | [Kaggle – debayank2024](https://www.kaggle.com/datasets/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026) |
| **Tác giả** | Debayan Bandyopadhyay |
| **Giấy phép** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| **File sử dụng** | `ai_jobs_salaries_clean.csv` |
| **Mô tả** | Dữ liệu lương ngành AI/ML/Data trên toàn cầu, kết hợp với điểm phơi nhiễm AI (AI-exposure risk scores) theo ngành nghề |

**Nguồn dữ liệu gốc:**
- **Dữ liệu lương:** [foorilla/ai-jobs-net-salaries](https://github.com/foorilla/ai-jobs-net-salaries) — dữ liệu khảo sát hàng tuần từ aijobs.net (2020–2025). Giấy phép: CC0 1.0.
- **Điểm phơi nhiễm AI:** Gmyrek, P., Berg, J., et al. (2025). *Global Index of Occupational Exposure to Generative AI*. Giấy phép: CC BY.

**Lưu ý:** Phần dữ liệu lương (CC0) không yêu cầu ghi nguồn, nhưng khi kết hợp với dữ liệu điểm phơi nhiễm AI (CC BY), cần ghi nguồn theo quy định CC BY 4.0.

---

## 📁 Cấu trúc thư mục (Project Structure)

```
P4DS-Final-Project/
├── .gitignore                         # Danh sách file/thư mục bị Git bỏ qua
├── README.md                          # File mô tả dự án (file này)
├── Final_Project.ipynb                # Jupyter Notebook chính
├── data/
│   ├── ai_jobs_salaries_clean.csv     # Bộ dữ liệu chính (8.8 MB)
│   └── data_dictionary.md            # Từ điển dữ liệu (mô tả các cột)
└── documents/
    └── Final_Project_Requirement.md   # Yêu cầu đồ án chi tiết
```

---

## 🚀 Hướng dẫn cài đặt & chạy (Setup & Usage)

### Yêu cầu hệ thống
- Conda (Miniconda hoặc Anaconda)
- Môi trường Conda chuẩn của đồ án là **`min_ds-env`**, được khai báo trong
  `environment.yml` (Python 3.11.5). Dùng môi trường này cho notebook và các
  lệnh nbdime.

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

### Chạy Notebook

```bash
conda activate min_ds-env
jupyter lab Final_Project.ipynb
```

Trong Jupyter hoặc VS Code, chọn kernel **Python (min_ds-env)** cho notebook.
Kiểm tra môi trường đang chạy bằng `import sys; print(sys.executable)` trong
một cell; đường dẫn Python phải thuộc môi trường `min_ds-env`.

---

## 📅 Kế hoạch thực hiện (Task Management)

> **📌 Link kế hoạch làm việc nhóm:**  
> 🔗 [Google Sheets / Trello – Task Board](#) *(cập nhật link tại đây)*

---

## 🔄 Quy trình làm việc nhóm (Workflow)

Hướng dẫn cài đặt và dùng **nbdime** để xem thay đổi, merge và xử lý xung đột
notebook: [Dùng nbdime trong đồ án P4DS](documents/guide/nbdime.md).

### Branching Strategy

```
main
├── hoang-24120249    # Nhánh của Võ Nguyễn Việt Hoàng
├── an-24120254       # Nhánh của Nguyễn Ngọc Bảo An
└── dung-24120290     # Nhánh của Lê Tấn Dũng
```

### Quy trình

1. **Tạo khung sườn (Skeleton):** Một thành viên tạo notebook cơ bản và push lên `main`.
2. **Làm việc độc lập:** Mỗi thành viên checkout sang nhánh riêng, thực hiện phần việc được phân công.
3. **Họp nhóm & Merge:** Thảo luận, thống nhất và merge các nhánh vào `main`.
4. **Trả lời câu hỏi:** Mỗi thành viên phụ trách câu hỏi riêng, nhưng tất cả phải hiểu cách làm của nhau.

### Các mốc quan trọng (Milestones)

| Mốc | Công việc |
| :--- | :--- |
| **x - 2** (trước 9:00 AM) | Upload dự án lên GitHub, mở GitHub Issue mời review chéo |
| **x - 2** (sau 9:00 AM) | Mỗi thành viên review dự án nhóm khác qua GitHub Issue |
| **x - 1** | Hoàn thiện theo review, upload phiên bản cuối lên GitHub & Moodle |
| **x** (Presentation Day) | Báo cáo online ~15 phút + ~5 phút Q&A |

---

## 📚 Tài liệu tham khảo (References)

- [Kaggle – AI Impact on Jobs & Salaries (2020–2026)](https://www.kaggle.com/datasets/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026)
- [foorilla/ai-jobs-net-salaries](https://github.com/foorilla/ai-jobs-net-salaries)
- Gmyrek, P., Berg, J., et al. (2025). *Global Index of Occupational Exposure to Generative AI*.

---

<p align="center">
  <i>Made with ❤️ by Nhóm The Three Bugs 🐛 — HCMUS 2026</i>
</p>
