# Ghi nhận sử dụng công cụ LLM


## 17/11/2026 — Giải thích phạm vi biểu đồ phân phối lương

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Thêm câu trình bày phạm vi phân phối lương và hướng phân tích sâu.
- **Cách sử dụng:** Bổ sung ghi chú sau hai biểu đồ lương USD, phân biệt
  `salary_in_usd` với `salary` theo tiền tệ và dẫn sang phân tích theo quốc gia.
- **Kiểm tra:** Chỉ thay đổi một cell Markdown; code và output giữ nguyên.

## 18/11/2026 — Phân tích hạn chế và hướng xử lý cho đề xuất Q1–Q2

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu (tóm tắt):** Phân tích các hạn chế của hai câu hỏi đã đề xuất,
  nêu biện pháp giảm hạn chế nếu khả thi hoặc phạm vi cần chấp nhận.
- **Cách sử dụng:** Đọc lại `documents/opening-question/task_dung.md`;
  giải thích giới hạn suy luận về AI, chọn nhóm so sánh, phạm vi mẫu và
  đánh giá mô hình dự đoán lương. Đề xuất cách kiểm tra độ nhạy, báo sai số
  theo nhóm và giới hạn diễn giải; chưa áp dụng các đề xuất vào bản task.
- **Phạm vi thay đổi:** Chỉ bổ sung mục nhật ký này; giữ nguyên tài liệu
  câu hỏi, notebook, code và dữ liệu trong lượt hỗ trợ.
- **Giới hạn:** Nhận xét dựa trên kế hoạch hiện có và cỡ mẫu đã kiểm tra
  ở lượt trước. Lượt này không chạy thêm phân tích CSV, mô hình, bootstrap
  hoặc kiểm định; chưa xác nhận hiệu quả thực tế của các biện pháp đề xuất.

## 18/11/2026 — Phân tích ý nghĩa và cách diễn giải Q1–Q2

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu (tóm tắt):** Phân tích và nhận xét kỹ hơn đề xuất của Dũng
  sau lượt review PR.
- **Cách sử dụng:** Đọc lại bản task; nhận xét giá trị câu hỏi, phạm vi
  so sánh và tính hữu ích của dự đoán. Dùng ví dụ giả định để giải thích
  chênh lệch tương đối tăng chưa đồng nghĩa lương nghề AI tăng; phân tích
  giới hạn của bộ lọc M và khác biệt chức danh mới giữa các lượt đánh giá.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa đề xuất,
  notebook, code hoặc dữ liệu, không đăng nhận xét lên PR.
- **Giới hạn:** Số liệu cỡ mẫu và tỷ lệ chức danh mới lấy từ kiểm tra ở
  lượt review trước. Lượt này không chạy lại CSV, tính kết quả Q1 hoặc
  huấn luyện mô hình; các góp ý chưa được thử nghiệm.

## 18/11/2026 — Giải thích vai trò tập kiểm tra năm 2025 trong Q2

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu (tóm tắt):** Giải thích vì sao cần dự đoán lương năm 2025
  khi bộ dữ liệu đã có thông tin của năm này.
- **Cách sử dụng:** Giải thích việc giữ riêng dữ liệu kiểm tra, chỉ cho
  mô hình dùng đặc điểm công việc để dự đoán rồi đối chiếu với lương thật.
  Phân biệt đánh giá trên năm lịch sử giữ lại với dự báo năm chưa có dữ liệu.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa câu hỏi,
  notebook, code hoặc dữ liệu, chưa huấn luyện hay đánh giá mô hình.

## 21/11/2026 — Giải thích phương pháp chia tập và dự đoán năm 2026+ trong Q2

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi nhận xét về ý tưởng đổi Q2 sang dự đoán lương
  năm 2026 trở đi bằng tập train 2021–2025, và làm rõ liệu có thể dự đoán
  tương lai khi tập kiểm tra chưa có dữ liệu năm 2026 hay không.
- **Cách sử dụng:** Phân biệt giữa khả năng xuất dự đoán cho năm 2026
  (làm được bằng mô hình học từ quá khứ) với khả năng đánh giá sai số
  (cần nhãn thật nên phải kiểm chứng qua tập giữ lại theo thời gian là
  năm 2025); giải thích bước huấn luyện lại (refit) cho dự báo minh họa,
  rủi ro lệch phân phối khi dự đoán nhiều năm sau, hạn chế ngoại suy theo
  năm của mô hình cây (Random Forest) và lưu ý khi cân nhắc loại năm 2020.
- **Phạm vi tác động:** Chỉ cập nhật mục nhật ký này; không sửa đề xuất câu
  hỏi, notebook, code hoặc dữ liệu, chưa huấn luyện hay đánh giá mô hình.
- **Giới hạn:** Trao đổi mang tính phương pháp luận dựa trên cấu trúc đề bài
  và cỡ mẫu đã ghi nhận trong `task_dung.md`; chưa chạy thực nghiệm so sánh
  giữa mốc bắt đầu 2020 và 2021.

## 21/11/2026 — Giải thích chia tập 70/20/10 (ngẫu nhiên và theo từng năm) so với chia theo thời gian trong Q2

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi về cách chia 70/20/10 (kể cả phương án chia
  đều 70/20/10 trong từng năm rồi gộp lại) để đánh giá mô hình và suy ra
  khả năng dự đoán năm 2026 trong Q2.
- **Cách sử dụng:** Giải thích rằng 70/20/10 vẫn cắt từ dữ liệu lịch sử đã
  có nhãn (không tạo nhãn thật cho 2026); phân tích lý do cả chia ngẫu nhiên
  lẫn chia 70/20/10 trong từng năm đều gây rò rỉ thông tin (nhìn trước mặt
  bằng lương cùng năm, che khuất tỷ lệ chức danh chưa gặp và dùng dữ liệu
  năm 2025 để đoán các năm trước), làm điểm test lạc quan giả tạo so với
  tình huống dự đoán năm mới chưa có dữ liệu; đối chiếu với yêu cầu
  time-based split của đề bài.
- **Phạm vi tác động:** Chỉ cập nhật mục nhật ký này; không sửa đề xuất câu
  hỏi, notebook, code hoặc dữ liệu, chưa huấn luyện hay đánh giá mô hình.

## 21/11/2026 — Giải thích ý nghĩa Q2 khi cột năm ít tương quan với lương

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi ý nghĩa của câu hỏi Q2 nếu cột `work_year`
  gần như không tương quan với mức lương.
- **Cách sử dụng:** Giải thích sự khác biệt giữa biến đầu vào dự đoán
  (4 đặc điểm công việc: chức danh, cấp kinh nghiệm, hình thức làm việc,
  quy mô công ty) với biến chia thời gian (`work_year` dùng để kiểm chứng
  mức độ tổng quát sang năm kế tiếp, không làm đặc trưng ngoại suy xu hướng);
  làm rõ giá trị thực tế của Q2 trong cả hai kịch bản mô hình cải thiện
  rõ rệt hoặc còn sai số lớn ở một số nhóm.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa đề xuất câu
  hỏi, notebook, code hoặc dữ liệu, chưa huấn luyện hay đánh giá mô hình.

## 21/11/2026 — Giải thích lựa chọn ba họ mô hình hồi quy cho Q2

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi nếu so sánh 3 mô hình cho Q2 thì nên chọn những
  mô hình nào và lý do.
- **Cách sử dụng:** Giải thích ưu và nhược điểm của 3 họ mô hình có sẵn
  trong `scikit-learn 1.3.1` trên dữ liệu phân loại có nhiều chức danh và
  lương lệch phải: `Ridge` (tuyến tính có điều chuẩn L2),
  `RandomForestRegressor` (bagging cây học tương tác) và
  `HistGradientBoostingRegressor(loss="absolute_error")` (boosting tối ưu
  trực tiếp MAE), kèm lưu ý kỹ thuật về đầu vào dense, giới hạn 255 nhãn
  của `max_bins`, `early_stopping=False` và phương án thay thế `HuberRegressor`.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook,
  đề xuất câu hỏi, code hoặc dữ liệu, chưa huấn luyện hay đánh giá mô hình.

## 22/11/2026 — Giải thích các thư viện và cấu hình trong Cell thiết lập Q2

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Giải thích chức năng của từng thư viện, hàm import
  và phần cấu hình trong Cell thiết lập của câu hỏi Q2 (`03_ml_question.ipynb`).
- **Cách sử dụng:** Giải thích vai trò và ngữ cảnh dùng trong Q2 của các
  nhóm thư viện chuẩn Python (`functools.partial`, `pathlib.Path`, `sys`),
  xử lý dữ liệu (`numpy`, `pandas`), trực quan hóa (`matplotlib`, `pyplot`,
  `LogNorm`, `FuncFormatter`), học máy `scikit-learn` (`SimpleImputer`,
  `OneHotEncoder`, `ColumnTransformer`, `Pipeline`, `DummyRegressor`,
  `Ridge`, `RandomForestRegressor`, `mean_absolute_error`,
  `mean_squared_error`, `median_absolute_error`, `permutation_importance`)
  và các dòng thiết lập (`RANDOM_STATE`, `pd.set_option`, `plt.rcParams`,
  `%matplotlib inline`).
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook,
  code hoặc dữ liệu.

## 23/11/2026 — Giải thích lý do chọn Ridge và RandomForestRegressor trong Q2

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi lý do chọn hai mô hình `Ridge` và
  `RandomForestRegressor` cho câu hỏi Q2.
- **Cách sử dụng:** Đính chính tên lớp `RandomForestRegressor`; giải thích
  mục đích ghép cặp một mô hình tuyến tính có điều chuẩn (`Ridge`) với một
  mô hình cây tổ hợp phi tuyến (`RandomForestRegressor`), lý do chọn từng
  mô hình so với phiên bản đơn giản hơn (`LinearRegression` thường và một
  cây quyết định đơn lẻ) trên dữ liệu phân loại có nhiều `job_title` sau
  one-hot, và giải thích trực giác vì sao trong kết quả Q2 `Ridge` đạt
  MAE thấp hơn `RandomForestRegressor` một chút.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook,
  code hoặc dữ liệu.

## 24/11/2026 — Giải thích các vấn đề và rủi ro thường gặp khi triển khai Q2

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Xác nhận câu hỏi Q2 và hỏi những vấn đề có thể
  gặp phải khi thực hiện câu hỏi ML này.
- **Cách sử dụng:** Hệ thống hóa các vấn đề kỹ thuật cần tránh khi xây
  dựng mô hình hồi quy theo thời gian (rò rỉ dữ liệu ở chọn cột, chia tập
  và fit tiền xử lý; tỷ lệ chức danh chưa gặp thay đổi mạnh giữa các năm;
  lệch cỡ mẫu theo năm/nhóm; phân phối lương lệch phải và sự khác nhau giữa
  hàm mất mát L2 khi huấn luyện với thước đo MAE) cùng các giới hạn vốn có
  của dữ liệu (thiếu biến giải thích quan trọng, hiện tượng dự đoán co về
  giữa ở hai đầu khoảng lương, thiếu định danh và việc đã xem EDA 2025).
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook,
  code hoặc dữ liệu.


## 27/11/2026 — Đánh giá tính cần thiết của bảng nhiệt phụ lục độ bất định trong Câu 4

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi liệu bảng nhiệt phụ lục độ bất định (Hình 2.3 cũ)
  trong Câu 4 có cần thiết giữ lại không.
- **Cách sử dụng:** Giải thích hạn chế thống kê của ký hiệu `Δ ± nửa CI`
  khi tóm tắt khoảng bootstrap phân vị bất đối xứng của tỷ số IQR, chỉ ra
  sự trùng lặp thông tin với bảng `changes_30` cùng biểu đồ Funnel và phân
  tích trường hợp nào mới cần giữ bảng phụ lục.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook,
  code hoặc dữ liệu trong lượt trao đổi đó.

## 27/11/2026 — Phân tích nhược điểm trực quan của Forest plot hai khoảng tin cậy trong Câu 4

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi nhận xét về biểu đồ Forest plot khoảng tin cậy
  50%/95% của Câu 4 vì thấy hình chưa gọn bằng các biểu đồ còn lại.
- **Cách sử dụng:** Giải thích các lỗi trực quan của phiên bản cũ (đoạn
  bootstrap 50% đậm của nhóm mẫu nhỏ tách khỏi vạch 0 dễ gây hiểu nhầm ý
  nghĩa dù khoảng 95% vẫn chứa 0; dấu chấm rỗng viền đậm làm nhóm ít mẫu
  nổi ngang nhóm đông mẫu; chia 4 họ nghề cắt khúc biểu đồ) và gợi ý hai
  hướng bố cục thay thế để người làm tự chọn.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook,
  code hoặc dữ liệu trong lượt trao đổi đó.
## 29/11/2026 — Giải thích tách tập Dev/Test và chống data leakage trong CV theo thời gian (Câu 6)

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Giải thích nội dung Mục `2.1.2.4` (tách `Dev`/`Test`)
  và Mục `2.1.3` (tránh data leakage từ tương lai vào `train_fold` khi chạy CV)
  trong `notebooks/03b_ml_salary_prediction.ipynb`.
- **Cách sử dụng:** Đọc lại ngữ cảnh Câu 6 trong
  `notebooks/03b_ml_salary_prediction.ipynb` (Cell 15–39, 42, 50, 53); giải thích
  sự khác biệt giữa chia theo thời gian với chia ngẫu nhiên `80/20` (tránh rò rỉ
  mặt bằng lương và danh mục `job_title` của năm `2025`, nơi `Test 2025` có
  `5,54%` dòng mang chức danh chưa gặp), làm rõ vai trò `dev_df` (`47,12%`) và
  `test_df` (`52,88%`), đồng thời chỉ rõ 3 thứ bị rò rỉ nếu chạy CV ngẫu nhiên
  trong `dev_df`: nhãn lương `2024` (chiếm `23.384 / 28.061` dòng của `dev_df`)
  và cùng năm lọt vào Train khi chấm năm trước, từ vựng `job_title` mới ở
  tương lai làm `OneHotEncoder` biết trước (che mất `10,93%` và `43,21%`
  `unseen` ở `Val 2023`/`2024`), và nguy cơ chọn sai siêu tham số (như `alpha`
  hoặc độ sâu cây) khi kiểm định chéo; đồng thời làm rõ khác biệt giữa
  *feature leakage* (không đưa `salary_in_usd` vào `X`) với *temporal target
  leakage* (mô hình học `intercept`, hệ số hoặc trung vị/trung bình từ `y_train`
  của năm tương lai khi `fit`); giải thích cơ chế huấn luyện cụ thể bên trong
  `Pipeline` (`OneHotEncoder`, mục tiêu tối ưu bình phương sai số + điều chuẩn L2
  của `Ridge`, quá trình bootstrap + chia nhánh giảm phương sai đến lá của
  `RandomForestRegressor`).
- **Phạm vi tác động:** Chỉ cập nhật mục nhật ký này; không sửa notebook,
  code, phân tích hoặc dữ liệu.

---

## 29/11/2026 — Đối chiếu cách trình bày kết quả học máy trong 03a và 03b

- **Công cụ:** OpenAI Codex.
- **Yêu cầu (tóm tắt):** Xem notebook 03a đã đầy đủ các ý và dễ theo dõi như 03b chưa.
- **Cách sử dụng:** Đối chiếu mục lục, phần giải thích phương pháp và các kết quả đã lưu của hai notebook. Giải thích bảng tỷ lệ sai theo cấp kinh nghiệm cho biết nhóm nào sai nhiều nhưng chưa xác định được nguyên nhân, và gợi ý vị trí đặt nhận xét để người đọc đối chiếu với bảng, hình.

---

## 29/11/2026 — Giải thích cách đọc kết quả phân loại trong 03a

- **Công cụ:** OpenAI Codex.
- **Yêu cầu (tóm tắt):** Sau khi chỉnh cách trình bày, 03a còn điểm nào cần làm rõ so với 03b?
- **Cách sử dụng:** Đọc code và output đã lưu để giải thích phạm vi đánh giá trên bản ghi đã biết nhãn, phân biệt precision với recall của lớp Remote và đối chiếu cách trình bày quyết định chọn mô hình trong hai notebook.

## 29/11/2026 — Giải thích lý do Câu 3 so theo từng `job_title` thay vì theo `role_family`

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi xác nhận Câu 3 có đang so sánh theo nhóm họ nghề (`family group` / `role_family`) hay không, và lý do không so theo họ mà lại so theo từng chức danh (`job_title`).
- **Cách sử dụng:** Đối chiếu `notebooks/02b_analysis_salary_gaps.ipynb`, `notebooks/01_collection_exploration.ipynb`, `documents/opening-question/task_dung.md` và `data/data_dictionary.md`; giải thích Câu 3 lọc trực tiếp theo 4 giá trị `job_title` cụ thể (`Machine Learning Engineer`, `AI Engineer`, `Data Engineer`, `Data Scientist`) và chia nhóm so sánh theo `experience_level × work_mode` (`D4`), đồng thời giải thích 4 lý do không dùng `role_family` (tỷ lệ `Other / Unclassified` chiếm `56,37%` bỏ sót nhiều chức danh AI/ML, mỗi `role_family` gộp các chức danh phụ hoặc quản lý có mặt bằng lương khác nhau gây nguy cơ lệch cơ cấu qua năm, cần tách riêng `Machine Learning Engineer` và `AI Engineer` vì cỡ mẫu và mức lương khác nhau, và giữ đúng `job_title` giúp kết luận bám sát đối tượng tham chiếu nghề nghiệp nhưng phải chấp nhận phạm vi giới hạn ở đúng 4 chức danh được chọn).
- **Kiểm tra:** Chạy lệnh Python đọc `data/ai_jobs_salaries_clean.csv` và output đã lưu ở Cell 8 của `02b_analysis_salary_gaps.ipynb` để đối chiếu số bản ghi `Other / Unclassified` chứa từ khóa AI/ML (`1.493` dòng, `48` chức danh) cùng số lượng và trung vị minh họa của các `job_title` bên trong 4 `role_family` trên tập `FT`, `US/US`, `2023–2025` (chỉ để minh họa việc trộn chức danh trong họ, không tính lại kết quả Câu 3).
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook, code, phân tích, tài liệu câu hỏi hoặc dữ liệu.

## 29/11/2026 — Giải thích kiểm tra độ nhạy (D6) và đối chiếu tham chiếu trong Câu 3

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Giải thích ý thứ hai về kiểm tra độ nhạy (`D6` và phần đối chiếu trong câu hỏi Câu 3 ở `02b_analysis_salary_gaps.ipynb`).
- **Cách sử dụng:** Đọc các cell và kết quả đã lưu ở Mục `1.6–1.8` của `notebooks/02b_analysis_salary_gaps.ipynb` cùng định nghĩa tiêu chí `D6` trong `documents/opening-question/README.md`; giải thích mục đích chung của kiểm tra độ nhạy `D6`, phân tích từng kịch bản (`company_size == "M"` kèm lưu ý `12/33` ô `Đầu vào không đổi`, và loại `2,65%` bản ghi `salary_outlier_flag = True` giải thích vì sao vẫn ảnh hưởng tới độ dốc `pp` của `Machine Learning Engineer` dù phép đo chính dùng trung vị), đồng thời phân biệt với phần so sánh bổ sung khi đổi chức danh tham chiếu sang `Data Scientist`.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook, code, phân tích, tài liệu câu hỏi hoặc dữ liệu.

## 29/11/2026 — Giải thích cách rút gọn và chọn các trường dữ liệu chính từ 17 cột để thuyết trình

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi khi trình bày đồ án không thể liệt kê hết 17 trường dữ liệu thì nên chọn những trường chính nào.
- **Cách sử dụng:** Đối chiếu danh sách 17 cột trong `notebooks/01_collection_exploration.ipynb` và `data/data_dictionary.md` với vai trò thực tế của từng cột ở các notebook `02a_analysis_workmode_experience.ipynb`, `02b_analysis_salary_gaps.ipynb`, `03a_ml_workmode_prediction.ipynb` và `03b_ml_salary_prediction.ipynb`; giải thích cách gom và lược 8 cột trùng lặp/phụ trợ (3 cặp mã–nhãn trùng 1–1, 2 cột tiền tệ gốc đã có `salary_in_usd`, cờ `salary_outlier_flag` dùng cho kiểm tra độ nhạy, và `role_family`/`isco_group_hint` bị thiếu phủ `56,37%`), từ đó đề xuất cách trình bày theo 5 trường xương sống (`salary_in_usd`, `job_title`, `experience_level`, `work_mode`, `work_year`) và 4 trường bối cảnh/lọc phạm vi (`company_location`, `employee_residence`, `company_size`, `employment_type`).
- **Kiểm tra:** Chạy lệnh Python kiểm tra `data/ai_jobs_salaries_clean.csv` và đọc các bảng vai trò cột cùng kết quả EDA đã lưu trong `01_collection_exploration.ipynb`, `02a`, `02b`, `03a`, `03b`.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook, slide, code phân tích, tài liệu câu hỏi hoặc dữ liệu.

## 29/11/2026 — Giải thích khái niệm và cách áp dụng tiêu chí D4, D6 trong Câu 3

- **Công cụ:** Google Antigravity.
- **Yêu cầu (tóm tắt):** Hỏi định nghĩa và ý nghĩa của hai tiêu chí `D4` và `D6`.
- **Cách sử dụng:** Đối chiếu bảng tiêu chí `D1–D6` trong `documents/opening-question/README.md` và phần triển khai Câu 3 trong `notebooks/02b_analysis_salary_gaps.ipynb`; giải thích khái niệm kiểm soát yếu tố gây nhiễu (`D4 — Controlling for a confounder`) và kiểm tra độ bền kết quả (`D6 — Robustness check`), gắn với cách chia ô `experience_level × work_mode` và hai kịch bản lọc (`company_size == "M"`, loại `2,65%` ngoại lệ lương) trong Câu 3.
- **Phạm vi tác động:** Chỉ bổ sung mục nhật ký này; không sửa notebook, slide, code phân tích, tài liệu câu hỏi hoặc dữ liệu.


