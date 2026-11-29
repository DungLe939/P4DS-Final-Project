# Đăng ký câu hỏi — Nguyễn Ngọc Bảo An

**MSSV:** 24120254  
**Phụ trách:** Q5 và Q6, cả hai đều non-ML.  
**Đọc trước:** [Yêu cầu chung và tiêu chí từ đề PDF](README.md).

**Nhóm:** 01 - The Three Bugs

Hai câu hỏi và phương pháp dưới đây được trình bày trong [notebook phân tích](../../notebooks/02a_analysis_workmode_experience.ipynb). Câu non-ML vẫn cần phân tích sâu, không chỉ đếm hoặc so sánh trung bình rồi vẽ một hình.

## Các bước thực hiện

- [x] Đọc EDA trong `notebooks/01_collection_exploration.ipynb`, ghi lại quan sát dẫn đến mỗi câu hỏi.
- [x] Điền đề xuất Q5, Q6 bên dưới, gắn từng câu với một mục đích rõ ràng.
- [ ] Đối chiếu với Q1 của Dũng và Q3 của Việt Hoàng để tránh chỉ thay nhóm so sánh mà lặp cách hỏi.
- [x] Họp nhóm chốt đề xuất trước khi triển khai phân tích.

## Q5 - Non-ML

**Tiêu chí thực hiện:** D3 + D4.

- **D3:** Tạo nhóm On-site nội địa, Remote nội địa và Remote quốc tế. Tính chênh lệch lương trung vị Remote trừ On-site theo USD.
- **D4:** So sánh trong các nhóm cùng năm, quốc gia cư trú, loại hình việc làm, chức danh và cấp kinh nghiệm.

### Nội dung đăng ký

- **Câu hỏi cụ thể:** Trong các năm ghi nhận của bộ dữ liệu, lương trung vị của người làm On-site cho công ty tại quốc gia cư trú chênh lệch bao nhiêu so với người làm Remote cho công ty trong nước và công ty ở quốc gia khác, khi được so sánh trong cùng quốc gia cư trú, chức danh, cấp độ kinh nghiệm, loại hình việc làm và năm ghi nhận?
- **Ai quan tâm, kết quả giúp quyết định gì:** Người tìm việc có thể dùng kết quả để tham khảo mức lương và chuẩn bị thương lượng khi cân nhắc vị trí Remote hoặc On-site có yêu cầu tương đương.
- **Quan sát từ EDA dẫn đến câu hỏi:** Trên toàn bộ mẫu, lương trung vị của nhóm Remote là 140.000 USD, còn nhóm On-site là 138.300 USD. Từ mức chênh lệch 1.700 USD này, nhóm muốn xem chênh lệch còn bao nhiêu khi so sánh các bản ghi có đặc điểm tương đương.
- **Cột sử dụng và bộ lọc:** `salary_in_usd`, `work_mode`, `employment_type`, `employee_residence`, `company_location`, `job_title`, `experience_level` và `work_year`. Giữ bản ghi đầy đủ thông tin, có lương dương và hữu hạn. Dùng `comparison_group` để ghi nhãn ba nhóm làm việc. Bước phân nhóm loại 9 bản ghi On-site có quốc gia cư trú khác quốc gia công ty vì chúng nằm ngoài phạm vi On-site nội địa. Ghép riêng theo từng loại hình việc làm, gồm cả các loại ngoài `FT`.
- **Phương pháp:** Tổng hợp cỡ mẫu và trung vị từng bên, ghép một–một theo năm khóa và đánh dấu cặp đủ ít nhất 30 bản ghi mỗi phía. Bảng nội địa theo năm và quốc gia cư trú dùng toàn bộ cặp đủ mẫu. Bảng độ bao phủ và cỡ mẫu quốc tế ghi cả các cặp ghép được dưới ngưỡng.
- **Biểu đồ:** Biểu đồ thanh ngang theo năm cho các cặp có đủ mẫu, ghi rõ chênh lệch USD, dấu và số nhóm hiển thị. Mỗi hình chọn tối đa 20 cặp theo cỡ mẫu phía nhỏ hơn.
- **Giới hạn:** Ngưỡng 30 dùng để sàng lọc cỡ mẫu. Phép ghép có thể gộp nhiều quốc gia công ty ở phía Remote quốc tế và chỉ kiểm soát năm đặc điểm có trong khóa. IQR mô tả độ phân tán của các chênh lệch trong nhóm.

## Q6 - Non-ML

**Tiêu chí thực hiện:** D2 + D3 + D6.

- **D2:** Tổng hợp cơ cấu theo năm, đổi dạng bảng và so sánh hai giai đoạn.
- **D3:** Tạo nhãn nhóm nghề bằng từ khóa chức danh và tính tỷ trọng của bốn cấp.
- **D6:** Tính lại khi chỉ giữ mẫu US + FT và khi thay kỳ đầu thành 2020–2022.

### Nội dung đăng ký

- **Câu hỏi cụ thể:** Trong giai đoạn 2020–2025, cơ cấu bốn cấp độ kinh nghiệm (Entry-level, Mid-level, Senior-level và Executive-level) thay đổi như thế nào giữa nhóm chức danh được nhận diện là AI/ML và nhóm chức danh còn lại? Những khác biệt đáng chú ý về tỷ trọng và xu hướng biến động giữa hai nhóm là gì?
- **Ai quan tâm, kết quả giúp quyết định gì:** Sinh viên và người mới vào nghề có thể tham khảo cơ cấu cấp kinh nghiệm của hai nhóm chức danh khi tìm hiểu định hướng nghề nghiệp.
- **Quan sát từ EDA dẫn đến câu hỏi:** Giai đoạn 2020–2022 có 1.403 bản ghi, riêng năm 2023 có 4.538 bản ghi và giai đoạn 2024–2025 có 65.972 bản ghi. Chênh lệch cỡ mẫu giữa các năm là lý do đối chiếu thêm trường hợp bỏ năm 2023 khỏi kỳ đầu.
- **Cột sử dụng và bộ lọc:** `work_year`, `job_title`, `experience_level`; thêm `employee_residence` và `employment_type` cho kiểm tra độ nhạy US + FT. Giữ các năm nguyên 2020–2025, chức danh có nội dung và cấp hợp lệ (`EN`, `MI`, `SE`, `EX`). Gán nhãn `AI/ML` cho chức danh khớp từ khóa trong notebook và `Nhóm còn lại` cho các chức danh khác.
- **Phương pháp:** Tính tỷ trọng cả bốn cấp theo nhóm–năm. Gộp số bản ghi của mỗi kỳ trước khi chia cho tổng của kỳ. Bảng `compare_q6` so sánh 2020–2023 với 2024–2025 theo điểm phần trăm. Hai kiểm tra độ nhạy đối chiếu chiều, độ lớn và cỡ mẫu khi lọc `US` và `FT` hoặc loại riêng năm 2023 trên toàn bộ mẫu.
- **Hai biểu đồ:** Hai hình đường độc lập cho AI/ML và nhóm còn lại. Mỗi hình có bốn đường kinh nghiệm, số bản ghi theo năm và vạch phân cách giữa 2023 và 2024. Bảng trình bày chênh lệch chính và kết quả độ nhạy.
- **Giới hạn:** Cỡ mẫu theo năm không đều và nhãn nhóm nghề phụ thuộc từ khóa. Tỷ trọng phản ánh cơ cấu bản ghi lương được quan sát. Phân tích độ nhạy US + FT thu hẹp đồng thời hai thuộc tính và chưa tách riêng ảnh hưởng của từng thuộc tính.

## Đủ điều kiện để nhóm chốt khi

- [ ] Hai câu trả lời hai vấn đề khác nhau và không lặp câu của thành viên khác.
- [x] Mỗi câu đạt ít nhất hai tiêu chí độ sâu; giải thích được các bước sẽ làm.
- [x] Không dùng mốc 30 bản ghi để tự khẳng định kết quả đáng tin hoặc có ý nghĩa thống kê.
- [x] Cả hai câu đều có người dùng kết quả, cột dữ liệu và ít nhất hai biểu đồ.
