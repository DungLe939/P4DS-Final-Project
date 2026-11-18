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
