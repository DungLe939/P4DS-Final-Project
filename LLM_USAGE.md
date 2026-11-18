# Ghi nhận sử dụng công cụ LLM


## 16/11/2026 — Đối chiếu và bổ sung phần thu thập dữ liệu

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Kiểm tra Mục 1 của `Final_Project.ipynb` theo năm tiêu chí
  Data collection của đề CSC17104 năm 2026, rồi bổ sung các nội dung còn thiếu.
- **Cách sử dụng:** Codex đối chiếu metadata công khai của Kaggle, README
  nguồn lương gốc và trang giấy phép Creative Commons; trực tiếp chỉnh sửa
  phần Markdown về nguồn dữ liệu, ngày phát hành, cách thu thập, hạn chế,
  giấy phép và động lực lựa chọn. Phần động lực được diễn đạt lại từ mục tiêu
  đã có trong notebook, kèm đối tượng có thể tham khảo kết quả.
- **Điểm đã xác minh:** Phiên bản 1 của Kaggle có ghi chú `Initial release`
  và thời điểm tạo `2026-08-17T07:39:50.023Z`; nguồn gốc mô tả khảo sát
  ẩn danh, tự báo cáo. Phân biệt giai đoạn khảo sát 2021–2025 theo README
  với các năm lương 2020–2025 trong CSV và mô tả trên Kaggle.
- **Phạm vi thay đổi:** Chỉ nội dung Markdown của Mục 1; không thay đổi
  dữ liệu, code, output hoặc kết luận phân tích trong lần bổ sung này.
- **Nguồn đối chiếu:**
  [Kaggle metadata](https://www.kaggle.com/api/v1/datasets/view/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026),
  [README nguồn lương](https://github.com/foorilla/ai-jobs-net-salaries#readme),
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
  [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

## 17/11/2026 — Giải thích phạm vi biểu đồ phân phối lương

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Thêm câu trình bày phạm vi phân phối lương và hướng phân tích sâu.
- **Cách sử dụng:** Bổ sung ghi chú sau hai biểu đồ lương USD, phân biệt
  `salary_in_usd` với `salary` theo tiền tệ và dẫn sang phân tích theo quốc gia.
- **Kiểm tra:** Chỉ thay đổi một cell Markdown; code và output giữ nguyên.

## 17/11/2026 — Đối chiếu nguồn để xác minh ngưỡng lương

- **Công cụ:** ChatGPT / Codex, Kaggle API và CSV GitHub công khai.
- **Yêu cầu:** Kiểm tra tác giả có lọc/cắt lương tại 15.000 và 800.000 USD không.
- **Nguồn:** [Notebook quy trình Kaggle](https://www.kaggle.com/code/debayank2024/ai-impact-on-jobs-salaries-open-data-pipeline),
  [CSV gốc](https://github.com/foorilla/ai-jobs-net-salaries/blob/main/salaries.csv) và README của kho nguồn.
- **Cách sử dụng:** Đọc notebook tác giả phiên bản 2; đối chiếu CSV dự án
  với CSV Kaggle hiện tại và đa tập bản ghi trên 11 cột nguồn sau bỏ trùng.
- **Kết quả:** CSV GitHub có 151.445 dòng, sau bỏ trùng/thiếu lương còn
  71.913 dòng, khớp toàn bộ 11 cột nguồn với dữ liệu dự án; CSV Kaggle hiện
  tại cũng khớp CSV dự án. Hai mốc min/max cùng số lượng 4/3 có sẵn trong
  CSV GitHub. Không có bước lọc/clip theo hai ngưỡng trong notebook Kaggle.
  Chưa xác nhận quy tắc kiểm duyệt ở giai đoạn khảo sát trước khi xuất CSV.
- **Phạm vi thay đổi:** Cập nhật nhận xét tại Mục 2.2.4 và tổng kết 2.6.2;
  giữ nguyên code, output và dữ liệu của dự án.

## 17/11/2026 — Lập task đề xuất sáu câu hỏi theo đề PDF mới

- **Công cụ:** ChatGPT / Codex, pypdf và công cụ render PDF.
- **Yêu cầu:** Tạo task cho Dũng, Việt Hoàng mỗi người một câu non-ML,
  một câu ML; Bảo An hai câu non-ML, dựa trên đề PDF.
- **Cách sử dụng:** Đọc và đối chiếu trực quan trang 2–5 của
  `CSC17104_2026_Final_Project.pdf`. Tạo ba file task và một README chung
  trong `documents/opening-question/`, gồm yêu cầu đề, gợi ý chia tiêu chí
  D1–D6, checklist ML và mẫu để thành viên tự đề xuất câu hỏi.
- **Giới hạn:** Đây là tài liệu phân công và diễn giải yêu cầu; chưa viết
  thay sáu câu hỏi, phân tích, kết quả hoặc reflection của các thành viên.
- **Kiểm tra:** Đúng sáu câu và chủ sở hữu, mỗi người hai câu; phân biệt
  đề yêu cầu ít nhất một câu ML với kế hoạch hai câu ML của nhóm; liên kết
  nội bộ hợp lệ, tên và MSSV khớp thông tin nhóm. Không sửa notebook.

## 18/11/2026 — Giải thích, đối chiếu và review đề xuất Q5–Q6

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu (tóm tắt):** Review hai đề xuất của Bảo An trên nhánh
  `An/q5-q6`, giải thích giá trị phân tích và các điểm cần lưu ý;
  soạn nháp comment PR để người dùng đọc trước.
- **Cách sử dụng:** Đọc đề xuất có sẵn, đối chiếu với hướng dẫn chung và
  dữ liệu CSV. Giải thích giới hạn của so sánh lương theo nhóm, phạm vi
  quốc gia/năm sau lọc và sự khác nhau giữa tỷ trọng bản ghi lương với
  cơ hội tuyển dụng; góp ý cách diễn đạt phép kiểm tra khi bỏ năm 2023.
- **Kiểm tra thực tế:** AI viết và chạy script riêng qua terminal để
  kiểm tra trung vị lương, số bản ghi theo năm, cỡ mẫu các nhóm Remote/
  On-site và các chức danh. Script không được đưa vào code nộp của đồ án.
- **Phạm vi tác động:** Không sửa notebook, dữ liệu hoặc đề xuất của An
  trong lượt review. Có tạo bản nháp comment trong hội thoại; chưa đăng
  comment lên GitHub. Thành viên cần tự kiểm chứng trước khi sử dụng.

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

## 18/11/2026 — Bổ sung hạn chế và hướng xử lý vào tài liệu Q1–Q2

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu (tóm tắt):** Ghi phần phân tích hạn chế, ảnh hưởng và biện pháp
  hoặc giới hạn cần chấp nhận vào `documents/opening-question/task_dung.md`.
- **Cách sử dụng:** Bổ sung bảng hạn chế cho từng câu; chỉnh kế hoạch D6
  thành so sánh cùng cặp nghề dưới bộ lọc công ty quy mô M, phân biệt với
  so sánh bổ sung dùng Data Scientist làm tham chiếu. Làm rõ giới hạn suy
  luận về AI, phạm vi mẫu và đánh giá mô hình trên dữ liệu năm 2025.
- **Phạm vi thay đổi:** Chỉnh tài liệu Markdown và bổ sung mục nhật ký
  này; không sửa notebook, code hoặc dữ liệu đồ án.
- **Giới hạn:** Các biện pháp vẫn là kế hoạch chưa chạy; lượt này không
  tính thêm chênh lệch lương, bootstrap hoặc huấn luyện mô hình.
