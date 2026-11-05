# Final Project

**Khoa Công nghệ Thông tin – Trường Đại học Khoa học Tự nhiên (HCMUS)**  
*Chương trình CDIO*

---

## 1. Overview (Tổng quan)

- **Find public data**: Tìm kiếm một bộ dữ liệu công khai (ví dụ: trên Kaggle,...) về chủ đề mà nhóm quan tâm.
- **Explore data**: Khám phá dữ liệu (thường xen kẽ với bước tiền xử lý dữ liệu).
- **Identify meaningful questions**: Đặt ra các câu hỏi ý nghĩa có thể trả lời bằng bộ dữ liệu này.
- **Preprocess & analyze data**: Tiền xử lý và phân tích dữ liệu để trả lời từng câu hỏi đã đặt ra.

---

## 2. Things Needed to be Presented in Your Jupyter Notebook

### 2.1. Collecting Data (Thu thập dữ liệu)
- Dữ liệu nói về chủ đề gì? Nguồn dữ liệu từ đâu?
- Tác giả của dữ liệu có cho phép sử dụng như thế này không? *(Kiểm tra data license)*.
- Tác giả đã thu thập dữ liệu bằng cách nào?

### 2.2. Exploring Data (Khám phá dữ liệu)
*(Thường xen kẽ với tiền xử lý dữ liệu)*
- Dữ liệu có bao nhiêu dòng và bao nhiêu cột?
- Ý nghĩa của mỗi dòng là gì?
- Có các dòng bị trùng lặp (duplicate) không?
- Ý nghĩa của từng cột là gì?
- Kiểu dữ liệu hiện tại của từng cột là gì? Có cột nào có kiểu dữ liệu chưa phù hợp không?
- **Đối với mỗi cột dạng số (numerical column):**
  - Phân phối các giá trị ra sao?
  - Tỉ lệ giá trị bị thiếu (missing values) là bao nhiêu?
  - Giá trị nhỏ nhất (min)? Lớn nhất (max)? Có giá trị bất thường (outliers/abnormal) không?
- **Đối với mỗi cột dạng phân loại (categorical column):**
  - Phân phối các giá trị ra sao?
  - Tỉ lệ giá trị bị thiếu là bao nhiêu?
  - Có bao nhiêu giá trị khác nhau? Liệt kê một số giá trị mẫu.
  - Có giá trị bất thường không?

### 2.3. Asking Meaningful Questions (Đặt câu hỏi ý nghĩa)
- Nhóm cần đưa ra số lượng câu hỏi $\ge$ số lượng thành viên trong nhóm có thể trả lời bằng dữ liệu.
- Mỗi câu hỏi cần có ý nghĩa (lợi ích/giá trị mang lại khi tìm ra câu trả lời là gì?) và không quá đơn giản (ví dụ: quá đơn giản nếu chỉ cần 1 dòng code là ra kết quả).
- Tập trung vào **chất lượng** của câu hỏi hơn là số lượng.
- Trong file Notebook, với mỗi câu hỏi cần trình bày rõ:
  - Câu hỏi là gì?
  - Lợi ích của việc tìm ra câu trả lời là gì?

### 2.4. Preprocessing + Analyzing Data to Answer Each Question
Với mỗi câu hỏi:
- **Tiền xử lý (Preprocessing):**
  - Câu hỏi này có cần bước tiền xử lý riêng không? Nếu có, nhóm tiền xử lý như thế nào?
  - *Text:* Phác thảo các bước thực hiện rõ ràng để người đọc có thể hiểu được quy trình ngay cả khi không xem code.
  - *Code:* Hiện thực các bước đã phác thảo (chọn tên biến rõ ràng, comment ở nơi cần thiết, không để dòng code quá dài).
- **Phân tích (Analyzing):**
  - Nhóm phân tích dữ liệu như thế nào để trả lời câu hỏi?
  - *Text:* Mô tả phương pháp/ý tưởng phân tích tương tự như trên.
  - *Code:* Hiện thực code phân tích và trực quan hóa tương tự như trên.

### 2.5. Reflection (Nhìn lại quá trình làm việc)
- **Mỗi thành viên:** Đã gặp những khó khăn gì?
- **Mỗi thành viên:** Đã học được những gì?
- **Cả nhóm:** Nếu có thêm thời gian, nhóm sẽ làm thêm những gì?

### 2.6. References (Tài liệu tham khảo)
- Liệt kê các tài liệu, nguồn tham khảo đã sử dụng để hoàn thành đồ án.

---

## 3. Lưu ý chung về Notebook (General Points)

- **Tổ chức nội dung và code rõ ràng:**
  - Sử dụng các tiêu đề Markdown (`#`, `##`, `###`,...) để phân chia các phần hợp lý.
  - Sử dụng Table of Contents (TOC) của Jupyter Notebook/Lab để điều hướng nhanh.
  - Giữ tâm thế bình tĩnh khi viết code/trình bày, luôn đặt bản thân vào vị trí của người đọc.
- **Phần tốn thời gian nhất:** Thường nằm ở giai đoạn đầu (từ lúc tìm dữ liệu cho đến khi định hình được các câu hỏi có ý nghĩa).

---

## 4. Teamwork & Quy định làm việc nhóm

### 4.1. Quản lý phiên bản với Git & GitHub
- Sử dụng Git và GitHub để kiểm soát phiên bản cũng như cộng tác giữa các thành viên.
- Khối lượng công việc cần cân bằng giữa các thành viên (thể hiện qua lịch sử commit trên GitHub).
- Các thành viên phải hiểu công việc và phần làm của nhau.

### 4.2. Quy trình làm việc đề xuất
- Với mỗi bước trong quy trình Data Science:
  1. Ban đầu, một thành viên viết khung sườn (`skeleton`) của notebook và push lên GitHub repo.
  2. Mỗi thành viên thực hiện bước này một cách độc lập trên một nhánh (`branch`) riêng của mình $\rightarrow$ Thể hiện qua commit history trên từng nhánh.
  3. Họp nhóm để hiểu notebook của nhau và thống nhất tạo ra phiên bản chung của nhóm $\rightarrow$ Merge tất cả các nhánh thành viên vào nhánh `main`.
- Với phần trả lời từng câu hỏi: Các thành viên có thể phụ trách các câu hỏi khác nhau, nhưng bắt buộc các thành viên khác phải hiểu cách làm.

### 4.3. Đánh giá và chấm điểm
- Điểm đồ án sẽ tính chung cho cả nhóm và xấp xỉ bằng điểm trung bình của từng cá nhân. Nếu một thành viên làm quá ít hoặc không hiểu notebook chung, điểm của cả nhóm sẽ bị ảnh hưởng.
- Tinh thần đồng đội:
  - Thành viên "mạnh" nên hỗ trợ (*support* $\ne$ làm thay) thành viên "yếu".
  - Thành viên "yếu" cố gắng nỗ lực để không làm kéo điểm của cả nhóm xuống.

### 4.4. Kế hoạch thực hiện (Phases)
- Chia quá trình làm đồ án thành nhiều giai đoạn. Trước mỗi giai đoạn, họp nhóm và ghi rõ kế hoạch:
  - Công việc cần làm là gì?
  - Thời gian dự kiến cho từng công việc?
  - Ai phụ trách việc nào? (Sử dụng Google Sheets, Trello,...).
- Đính kèm link kế hoạch này (Google Sheets, Trello,...) vào file `README.md` trên GitHub repo.

---

## 5. Các mốc thời gian (Milestones)

*Gọi $x$ là ngày báo cáo (presentation day).*

| Thời điểm | Công việc cần thực hiện |
| :--- | :--- |
| **$x - 2$, trước 9:00 AM** | Mỗi nhóm upload dự án lên GitHub và mở một GitHub Issue để thông báo tình trạng hoàn thành, đồng thời mời các nhóm khác vào review chéo. |
| **$x - 2$, sau 9:00 AM** | Mỗi thành viên của nhóm sẽ tiến hành review dự án của nhóm khác (thông qua GitHub Issue). |
| **$x - 1$** | Các nhóm hoàn thiện/chỉnh sửa dự án dựa trên review nhận được, upload phiên bản cuối cùng lên GitHub và Moodle. |
| **$x$** *(Action! - Online)* | **Báo cáo đồ án:**<br>- Mỗi nhóm có ~15 phút trình bày (giảng viên sẽ chỉ định thành viên trình bày phần nào) và ~5 phút Q&A.<br>- Trình bày trực tiếp trên file Jupyter Notebook, không cần làm slide.<br>- Nhóm cần luyện tập trước để đảm bảo thời lượng ~15 phút. Khi thuyết trình, tập trung vào ý tưởng chính, tránh nói quá sâu vào chi tiết dòng code. |