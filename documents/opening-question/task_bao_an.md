# Task đề xuất câu hỏi - Nguyễn Ngọc Bảo An

**MSSV:** 24120254  
**Phụ trách:** Q5 và Q6, cả hai đều non-ML.  
**Đọc trước:** [Yêu cầu chung và tiêu chí từ đề PDF](README.md).

Mục tiêu đợt này là chốt hai câu hỏi và cách làm dự kiến. Câu non-ML vẫn cần phân tích sâu, không chỉ đếm hoặc so sánh trung bình rồi vẽ một hình.

## Các bước thực hiện

- [x] Đọc EDA trong `Final_Project.ipynb`, ghi lại quan sát dẫn đến mỗi câu hỏi.
- [x] Điền đề xuất Q5, Q6 bên dưới, gắn từng câu với một mục đích rõ ràng.
- [ ] Đối chiếu với Q1 của Dũng và Q3 của Việt Hoàng để tránh chỉ thay nhóm so sánh mà lặp cách hỏi.
- [x] Họp nhóm chốt đề xuất trước khi triển khai phân tích.

## Q5 - Non-ML

**Định hướng tiêu chí:** D4 + D5, có thể đổi sau khi nhóm thống nhất.

- **D4:** Xét thêm yếu tố có thể làm lệch so sánh, chẳng hạn kiểm tra trong cùng cấp kinh nghiệm hoặc quốc gia.
- **D5:** Đánh giá mức độ chắc chắn hoặc độ lớn của chênh lệch bằng khoảng tin cậy, kiểm định hoặc thước đo phù hợp.

### Điền đề xuất

- **Câu hỏi cụ thể:** Trong giai đoạn 2020–2025, lương trung vị của người làm Remote chênh bao nhiêu so với người làm On-site khi cả hai nhóm đều làm toàn thời gian cho công ty trong nước và được so sánh trong cùng quốc gia cư trú, chức danh, cấp độ kinh nghiệm và năm ghi nhận?
- **Ai quan tâm, kết quả giúp quyết định gì:** Người tìm việc có thể dùng kết quả để tham khảo mức lương và chuẩn bị thương lượng khi cân nhắc vị trí Remote hoặc On-site có yêu cầu tương đương.
- **Quan sát từ EDA dẫn đến câu hỏi:** Trên toàn bộ mẫu, lương trung vị của nhóm Remote là 140.000 USD, còn nhóm On-site là 138.300 USD. Từ mức chênh lệch 1.700 USD này, nhóm muốn xem chênh lệch còn bao nhiêu khi so sánh các bản ghi có cùng quốc gia cư trú, chức danh, cấp độ kinh nghiệm và năm ghi nhận.
- **Cột sử dụng, giai đoạn và nhóm cần lọc:**  Dùng salary_in_usd, work_mode, employment_type, employee_residence, company_location, job_title, experience_level và work_year. Giữ các bản ghi 2020–2025 có employment_type = FT, work_mode là Remote hoặc On-site, và employee_residence trùng company_location.
- **Tiêu chí đã chọn và cách thực hiện từng tiêu chí:** D4 – So sánh riêng trong từng nhóm có cùng quốc gia cư trú, chức danh, cấp kinh nghiệm và năm. D5 – Tính chênh lệch trung vị lương Remote trừ On-site. Trong mỗi nhóm đạt ngưỡng, lấy mẫu lại có hoàn lại riêng cho Remote và On-site, giữ nguyên cỡ mẫu mỗi phía. Tính lại chênh lệch trong 5.000 lần lặp và lấy phân vị 2,5% và 97,5% để lập khoảng tin cậy 95%.
- **Các bước xử lý, phân tích dự kiến:** Báo số bản ghi sau mỗi bước lọc. Lập bảng số nhóm và số bản ghi trước và sau khi áp dụng ngưỡng ít nhất 30 bản ghi mỗi phía, theo quốc gia, năm và cấp kinh nghiệm. Kết quả chính là bảng của toàn bộ nhóm đạt ngưỡng, gồm cỡ mẫu hai phía, trung vị lương, chênh lệch theo USD và khoảng tin cậy 95%.
- **Hai biểu đồ dự kiến và mỗi hình giúp trả lời điều gì:** (1) Boxplot mô tả phân phối lương theo hình thức làm việc và cấp kinh nghiệm trong mẫu sau bộ lọc ban đầu. (2) Biểu đồ điểm có khoảng tin cậy 95% và đường mốc 0 USD thể hiện chênh lệch trong từng nhóm tương đương. Nếu cần giới hạn số nhóm trên hình, chọn tối đa 15 nhóm có cỡ mẫu ở phía ít bản ghi hơn lớn nhất. Bảng kết quả vẫn trình bày đầy đủ các nhóm đạt ngưỡng.
- **Giới hạn có thể gặp:** Theo kiểm tra sơ bộ trong review, sau bộ lọc ban đầu còn 70.744 bản ghi. Ngưỡng ít nhất 30 bản ghi mỗi phía giữ lại 39.789 bản ghi, tương đương 56,24%, trong 97 nhóm. Các nhóm này gồm 89 nhóm ở Mỹ và 8 nhóm ở Canada, đều thuộc giai đoạn 2022–2025. Mốc 30 dùng để sàng lọc cỡ mẫu. Kết quả phản ánh chênh lệch quan sát được trong các nhóm giữ lại và vẫn có thể chịu ảnh hưởng của những yếu tố như quy mô công ty hoặc địa phương.

## Q6 - Non-ML

**Định hướng tiêu chí:** D2 + D6, có thể đổi sau khi nhóm thống nhất.

- **D2:** Phân tích thay đổi giữa các giai đoạn hoặc đổi dạng bảng để so sánh có mục đích.
- **D6:** Thử lại với một khoảng năm, cách lọc hoặc ngưỡng ngoại lệ khác hợp lý để xem kết luận có đổi không.

### Điền đề xuất

- **Câu hỏi cụ thể, khác Q5 ở điểm nào:** Tỷ trọng bản ghi Entry-level trong từng chức danh Data Analyst, Data Engineer, Data Scientist và Machine Learning Engineer thay đổi bao nhiêu điểm phần trăm từ giai đoạn 2020–2023 sang 2024–2025? Chiều và độ lớn của thay đổi có nhất quán khi loại năm 2023 khỏi giai đoạn đầu không? Q6 xem cơ cấu cấp độ kinh nghiệm theo thời gian. Q5 xem chênh lệch lương theo hình thức làm việc.
- **Ai quan tâm, kết quả giúp quyết định gì:** Sinh viên và người mới vào nghề có thể dùng kết quả để chọn chức danh nào nên tìm hiểu thêm khi định hướng công việc đầu tiên.
- **Quan sát từ EDA dẫn đến câu hỏi:** Giai đoạn 2020–2022 có 1.403 bản ghi, riêng năm 2023 có 4.538 bản ghi và giai đoạn 2024–2025 có 65.972 bản ghi. Vì riêng năm 2023 có nhiều bản ghi hơn cả ba năm trước cộng lại, nhóm sẽ tính lại tỷ trọng khi loại năm 2023 khỏi giai đoạn đầu để xem kết quả nhạy với cách chia kỳ đến mức nào.
- **Cột sử dụng, giai đoạn và nhóm cần lọc:** Dùng `work_year`, `job_title` và `experience_level`. Giữ bốn chức danh đã nêu trong giai đoạn 2020–2025. Dùng mã `EN` để nhận diện bản ghi Entry-level.
- **Tiêu chí đã chọn và cách thực hiện từng tiêu chí:** D2 – Tính tỷ trọng Entry-level theo từng chức danh và so sánh giai đoạn 2020–2023 với 2024–2025. D6 – Đổi giai đoạn đầu thành 2020–2022, giữ giai đoạn sau là 2024–2025, rồi đối chiếu chiều và độ lớn của thay đổi.
- **Các bước xử lý, phân tích dự kiến:** Báo số dòng sau khi lọc bốn chức danh. Với mỗi chức danh, tính tỷ trọng EN bằng số bản ghi EN chia cho tổng số bản ghi của chức danh trong từng năm hoặc từng giai đoạn. Tỷ trọng giai đoạn được tính trên toàn bộ bản ghi của kỳ nên năm có nhiều bản ghi đóng góp nhiều hơn. Lấy tỷ trọng giai đoạn sau trừ giai đoạn trước trong cả hai cách chia kỳ. Nếu kết quả trái dấu, báo cả hai mức thay đổi và ghi nhận rằng chiều thay đổi nhạy với việc đưa năm 2023 vào giai đoạn đầu.
- **Hai biểu đồ dự kiến và mỗi hình giúp trả lời điều gì:** (1) Biểu đồ đường thể hiện tỷ trọng Entry-level theo năm, gồm cả năm 2023. Kèm bảng số bản ghi EN trên tổng số bản ghi của từng chức danh theo năm và đánh dấu các điểm có ít bản ghi. (2) Biểu đồ thanh nhóm thể hiện mức thay đổi theo điểm phần trăm của mỗi chức danh dưới hai cách chia kỳ để thấy trường hợp kết quả đổi chiều.
- **Giới hạn có thể gặp:** Một số chức danh có ít bản ghi ở các năm đầu. Tỷ trọng phản ánh cơ cấu bản ghi lương trong mẫu và có thể thay đổi theo cơ cấu quốc gia hoặc loại hình việc làm. Việc suy ra tác động của AI hoặc số cơ hội tuyển dụng Entry-level trên thị trường cần thêm dữ liệu.
## Đủ điều kiện để nhóm chốt khi

- [ ] Hai câu trả lời hai vấn đề khác nhau và không lặp câu của thành viên khác.
- [x] Mỗi câu đạt ít nhất hai tiêu chí độ sâu; giải thích được các bước sẽ làm.
- [x] Không dùng mốc 30 bản ghi để tự khẳng định kết quả đáng tin hoặc có ý nghĩa thống kê.
- [x] Cả hai câu đều có người dùng kết quả, cột dữ liệu và kế hoạch ít nhất hai biểu đồ.
