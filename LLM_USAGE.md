# Nhật ký sử dụng công cụ LLM (`LLM_USAGE.md`)

Nhóm sử dụng các công cụ LLM với vai trò **gia sư (tutor)** để tìm hiểu khái niệm thống kê/học máy, tra cứu cách dùng hàm thư viện, phản biện lỗi trực quan hóa và rà soát trình bày tài liệu. Toàn bộ mã nguồn thực nghiệm, số liệu kết quả, nội dung phân tích và phần tự nhìn lại (`Reflection`) đều do các thành viên tự thực hiện và kiểm chứng trên dữ liệu thực tế.

---

## 1. Nguyễn Ngọc Bảo An (`24120254`) — EDA (`01`) & Câu 1, Câu 2 (`02a`)

### 1.1. Tra cứu hàm tổng hợp `pandas`, ý nghĩa `IQR` và ngưỡng cỡ mẫu
- **Công cụ:** ChatGPT.
- **Nội dung hỏi:** Giải thích cơ chế hoạt động và sự khác nhau của `merge()`, `agg()`, `unstack()` trong `pandas`; ý nghĩa của khoảng tứ phân vị (`IQR`) trên phân phối lương lệch phải và cơ sở chọn ngưỡng cỡ mẫu tối thiểu khi so sánh nhiều nhóm con.
- **Cách sử dụng & điều chỉnh:** Tự viết pipeline ghép cặp đồng nhất 5 đặc điểm ở **Câu 1** kèm quy tắc sàng lọc `n ≥ 30` mỗi phía (từ đó chủ động không rút kết luận cho nhánh `Remote quốc tế` vì không có cặp nào đủ mẫu), và dùng `unstack()` kết hợp kiểm tra độ nhạy phạm vi (`US + FT`, bỏ năm `2023`) ở **Câu 2**.

### 1.2. Rà soát chính tả và độ rõ ràng của mô tả tiền xử lý
- **Công cụ:** ChatGPT.
- **Nội dung hỏi:** Kiểm tra lỗi chính tả và chỉ ra các câu mô tả bước lọc dữ liệu còn tối nghĩa trong Markdown của `02a_analysis_workmode_experience.ipynb`.
- **Cách sử dụng & điều chỉnh:** Chỉ chọn sửa các lỗi diễn đạt và chính tả để người đọc dễ theo dõi luồng xử lý; giữ nguyên toàn bộ số liệu kiểm đếm dòng, lập luận kết quả và phần tự nhận xét cá nhân.

---

## 2. Võ Nguyễn Việt Hoàng (`24120249`) — EDA (`01`), Câu 4 (`02b`) & Câu 5 (`03a`)

### 2.1. Phản biện cách biểu diễn khoảng tin cậy bootstrap ở Câu 4 (`02b`)
- **Công cụ:** Google Antigravity, OpenAI Codex.
- **Nội dung hỏi:** Đánh giá hạn chế thống kê của bảng nhiệt phụ lục dạng `Δ ± nửa CI` trên khoảng bootstrap bất đối xứng của tỷ số `IQR`, và nhận xét lỗi thị giác khi vẽ chồng hai dải tin cậy `50%` và `95%` trên cùng một Forest plot.
- **Cách sử dụng & điều chỉnh:** Quyết định loại bỏ bảng nhiệt phụ lục bị trùng thông tin và bỏ dải `50%` dễ gây hiểu nhầm ý nghĩa thống kê; tự thiết kế lại biểu đồ chính tách hai tầng cỡ mẫu (`n ≥ 150` và `n < 150`) kết hợp Dumbbell plot và Funnel plot để thể hiện rõ mối liên hệ giữa cỡ mẫu nhỏ và độ rộng nhiễu mẫu.

### 2.2. Kiểm tra rủi ro rò rỉ dữ liệu và cách diễn giải sai số phân loại ở Câu 5 (`03a`)
- **Công cụ:** Google Antigravity, OpenAI Codex.
- **Nội dung hỏi:** Rà soát nguy cơ data leakage khi mã hóa biến phân loại nhiều nhãn (`job_title`, quốc gia), lý do chọn thước đo trên dữ liệu lệch lớp và cách phân biệt `precision` với `recall` của lớp thiểu số `Remote`.
- **Cách sử dụng & điều chỉnh:** Loại bỏ cột `remote_ratio` (trùng trực tiếp với nhãn mục tiêu), đưa `TargetEncoder` vào bên trong `scikit-learn Pipeline` khi kiểm định chéo, chọn `macro-F1` thay cho `accuracy` và bổ sung phân tích tỷ lệ sai theo cấp kinh nghiệm (`SE` sai cao nhất) để kết luận mô hình chỉ phù hợp làm gợi ý rà soát thủ công (`precision Remote ~30–32%`).

---

## 3. Lê Tấn Dũng (`24120290`) — EDA (`01`), Câu 3 (`02b`), Câu 6 (`03b`) & Tài liệu chung

### 3.1. Thiết kế nhóm đối chiếu kiểm soát biến nhiễu (`D4`) và độ nhạy (`D6`) ở Câu 3 (`02b`)
- **Công cụ:** ChatGPT / OpenAI Codex, Google Antigravity.
- **Nội dung hỏi:** Phân tích giới hạn suy luận khi cột `role_family` có sẵn để lọt `56,37%` dòng vào `Other / Unclassified`, ý nghĩa việc tương quan `Pearson` lương–năm toàn mẫu gần `0`, và rủi ro hiểu sai khi khoảng cách lương tương đối (`%`) tăng qua các năm.
- **Cách sử dụng & điều chỉnh:** Không dùng `role_family` mà đối chiếu trực tiếp theo `job_title` (`Machine Learning Engineer`, `AI Engineer` so với `Data Engineer`) trong các ô cố định `experience_level × work_mode` đạt `n ≥ 30`; tách riêng giai đoạn `2024–2025` cho `AI Engineer` (vì năm `2023` chỉ có `35` dòng rời rạc), báo cáo kèm trung vị USD gốc của hai phía và tự cài đặt 3 kịch bản kiểm tra độ bền (`D6`: chỉ công ty `M`, loại `2,65%` ngoại lệ lương, đổi mốc sang `Data Scientist`).

### 3.2. Thiết kế chia tập theo thời gian và kiểm định chéo chống rò rỉ ở Câu 6 (`03b`)
- **Công cụ:** ChatGPT / OpenAI Codex, Google Antigravity.
- **Nội dung hỏi:** So sánh chia ngẫu nhiên `80/20` (hoặc `70/20/10` theo từng năm) với `time-based split` khi dự đoán lương năm kế tiếp, và cơ chế *temporal target leakage* nếu dùng K-Fold ngẫu nhiên bên trong tập huấn luyện `2020–2024`.
- **Cách sử dụng & điều chỉnh:** Bác bỏ phương án chia ngẫu nhiên vì làm lộ mặt bằng lương cùng năm và che mất tỷ lệ chức danh mới (`unseen job_title`); giữ riêng `Test 2025` chỉ đánh giá một lần cuối, tự cài đặt kiểm định chéo tịnh tiến theo chiều thời gian trên tập `2020–2024` và khóa `OneHotEncoder(handle_unknown="ignore")` hoàn toàn trong `Pipeline`.

### 3.3. Lựa chọn họ mô hình hồi quy và phân tích sai số ở Câu 6 (`03b`)
- **Công cụ:** Google Antigravity.
- **Nội dung hỏi:** Tra cứu vai trò các hàm trong `scikit-learn` (`ColumnTransformer`, `DummyRegressor`, `permutation_importance`) và so sánh ưu/nhược điểm của 3 họ mô hình (`Ridge`, `RandomForestRegressor`, `HistGradientBoostingRegressor`) trên dữ liệu bảng phân loại lệch phải.
- **Cách sử dụng & điều chỉnh:** Chọn lọc giữ 2 mô hình đại diện là `Ridge` (tuyến tính điều chuẩn L2, xử lý trực tiếp ma trận One-Hot thưa) và `RandomForestRegressor` (tổ hợp cây phi tuyến) đối chiếu với baseline trung vị (bỏ `HistGradientBoosting` để tránh chuyển ma trận thưa sang dense và giới hạn 255 nhãn); tự mổ xẻ sai số theo cấp bậc (`EX`), chức danh mới và dải lương để giải thích việc `Ridge` vượt rừng cây và hiện tượng dự đoán bị kéo thấp ở vùng lương `> 179.000 USD`.

### 3.4. Ôn tập khái niệm cho Q&A thuyết trình và rà soát cấu trúc tài liệu nộp
- **Công cụ:** Google Antigravity.
- **Nội dung hỏi:** Hỏi lại sự khác biệt giữa hệ số tuyến tính của `Ridge` với các siêu tham số cấu trúc cây (`max_depth`, `min_samples_leaf`), cách đọc nhanh các biểu đồ ở Câu 3–6 để chuẩn bị Q&A, và đối chiếu `README.md` / `LLM_USAGE.md` với checklist Mục 4 & Mục 6 của đề bài.
- **Cách sử dụng & điều chỉnh:** Dùng lời giải thích để tự nắm vững bản chất từng biểu đồ và mô hình khi thuyết trình; đối chiếu xác nhận `README.md` đã đủ các mục yêu cầu và biên tập chuẩn hóa lại `LLM_USAGE.md` cho súc tích, không thay đổi bất kỳ code, số liệu hay kết luận nào trong chuỗi 6 notebook.
