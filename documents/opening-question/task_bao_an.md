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
- **Tiêu chí đã chọn và cách thực hiện từng tiêu chí:**  D4 – So sánh trong từng nhóm có cùng quốc gia cư trú, chức danh, cấp kinh nghiệm và năm. D5 – Tính chênh lệch trung vị lương Remote trừ On-site và ước lượng khoảng tin cậy 95% bằng bootstrap cho các nhóm đủ mẫu.
- **Các bước xử lý, phân tích dự kiến:** Báo số dòng trước và sau từng bước lọc. Đếm số bản ghi Remote và On-site trong mỗi nhóm tương đương. Tính trung vị mỗi phía, chênh lệch theo USD và khoảng tin cậy. Ghi kèm cỡ mẫu khi trình bày kết quả.
- **Hai biểu đồ dự kiến và mỗi hình giúp trả lời điều gì:**  (1) Boxplot lương theo hình thức làm việc và cấp độ kinh nghiệm để xem phân phối và trung vị của mẫu đã lọc. (2) Biểu đồ điểm có khoảng tin cậy 95% và đường mốc 0 USD để xem chênh lệch giữa Remote và On-site trong các nhóm tương đương.
- **Giới hạn có thể gặp:** Một số nhóm có ít bản ghi ở một hoặc cả hai phía. Nếu dùng mốc 30 bản ghi mỗi phía để sàng lọc cỡ mẫu, các nhóm đạt mốc trong lần kiểm tra sơ bộ chỉ thuộc 2022–2025. Kết quả phản ánh các nhóm quan sát được trong mẫu. Remote cho công ty nước ngoài là phần khám phá bổ sung vì chỉ có 7 bản ghi ghép được với nhóm On-site tương ứng.

## Q6 - Non-ML

**Định hướng tiêu chí:** D2 + D6, có thể đổi sau khi nhóm thống nhất.

- **D2:** Phân tích thay đổi giữa các giai đoạn hoặc đổi dạng bảng để so sánh có mục đích.
- **D6:** Thử lại với một khoảng năm, cách lọc hoặc ngưỡng ngoại lệ khác hợp lý để xem kết luận có đổi không.

### Điền đề xuất

- **Câu hỏi cụ thể, khác Q5 ở điểm nào:**  Tỷ trọng bản ghi Entry-level trong từng chức danh Data Analyst, Data Engineer, Data Scientist và Machine Learning Engineer thay đổi bao nhiêu điểm phần trăm từ giai đoạn 2020–2023 sang 2024–2025, và mức thay đổi có nhất quán khi tách riêng năm 2023 không? Q6 xem sự thay đổi cơ cấu cấp độ kinh nghiệm theo thời gian. Q5 xem chênh lệch lương theo hình thức làm việc.
- **Ai quan tâm, kết quả giúp quyết định gì:** Sinh viên và người mới vào nghề có thể dùng kết quả để chọn chức danh nào nên tìm hiểu thêm khi định hướng công việc đầu tiên.
- **Quan sát từ EDA dẫn đến câu hỏi:** Giai đoạn 2020–2022 có 1.403 bản ghi, riêng năm 2023 có 4.538 bản ghi và giai đoạn 2024–2025 có 65.972 bản ghi. Vì cỡ mẫu chênh lệch giữa các giai đoạn, nhóm muốn so sánh tỷ trọng Entry-level trong từng chức danh. Nhóm cũng sẽ tính lại khi tách riêng năm 2023 để xem kết quả thay đổi ra sao.
- **Cột sử dụng, giai đoạn và nhóm cần lọc:** Dùng work_year, job_title và experience_level. Giữ bốn chức danh đã nêu trong giai đoạn 2020–2025. Dùng mã EN để nhận diện bản ghi Entry-level.
- **Tiêu chí đã chọn và cách thực hiện từng tiêu chí:** D2 – Lập bảng tỷ trọng Entry-level theo chức danh và năm, rồi tính mức thay đổi theo điểm phần trăm giữa 2020–2023 và 2024–2025. D6 – Lặp lại phép so sánh với 2020–2022 và 2024–2025 để xem chiều và độ lớn thay đổi có nhạy với cách xử lý năm 2023 hay không.
- **Các bước xử lý, phân tích dự kiến:** Báo số dòng trước và sau khi lọc chức danh. Trong mỗi chức danh và mỗi năm hoặc giai đoạn, lấy số bản ghi EN chia cho tổng số bản ghi của chức danh đó. Lấy tỷ trọng giai đoạn sau trừ tỷ trọng giai đoạn trước, rồi đối chiếu kết quả giữa hai cách xử lý năm 2023.
- **Hai biểu đồ dự kiến và mỗi hình giúp trả lời điều gì:** (1) Biểu đồ đường tỷ trọng Entry-level theo năm để xem từng chức danh thay đổi ra sao trong cả sáu năm. (2) Biểu đồ thanh nhóm thể hiện mức thay đổi theo điểm phần trăm để xem cách xử lý năm 2023 ảnh hưởng đến kết quả của từng chức danh thế nào.
- **Giới hạn có thể gặp:** Số bản ghi ở các năm đầu ít hơn nhiều so với các năm cuối. Tỷ trọng phản ánh cơ cấu của các bản ghi lương trong mẫu. Việc quy thay đổi cho AI hoặc suy ra số cơ hội tuyển dụng Entry-level trên thị trường cần thêm dữ liệu.

## Đủ điều kiện để nhóm chốt khi

- [ ] Hai câu trả lời hai vấn đề khác nhau và không lặp câu của thành viên khác.
- [ ] Mỗi câu đạt ít nhất hai tiêu chí độ sâu; giải thích được các bước sẽ làm.
- [ ] Không dùng mốc 30 bản ghi để tự khẳng định kết quả đáng tin hoặc có ý nghĩa thống kê.
- [ ] Cả hai câu đều có người dùng kết quả, cột dữ liệu và kế hoạch ít nhất hai biểu đồ.
