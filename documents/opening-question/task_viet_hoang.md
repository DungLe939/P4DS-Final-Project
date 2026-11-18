# Task đề xuất câu hỏi - Võ Nguyễn Việt Hoàng

**MSSV:** 24120249  
**Phụ trách:** Q3 non-ML và Q4 ML.  
**Đọc trước:** [Yêu cầu chung và tiêu chí từ đề PDF](README.md).

Mục tiêu đợt này là chốt hai câu hỏi và cách làm dự kiến, chưa cần code toàn bộ phần trả lời.

## Các bước thực hiện

- [x] Đọc EDA trong `Final_Project.ipynb`, ghi lại quan sát dẫn đến mỗi câu hỏi.
- [x] Lên các phương án Q3, Q4, nêu người dùng kết quả và phép kiểm tra khả thi.
- [x] Kiểm tra sơ bộ cỡ mẫu sau lọc và sự hiện diện của hai lớp theo năm.
- [ ] Trao đổi với Dũng để hai câu ML trả lời hai vấn đề khác nhau, không chỉ đổi thuật toán.
- [ ] Họp nhóm chốt đề xuất trước khi triển khai phân tích.

## Q3 - Non-ML

**Định hướng tiêu chí** theo gợi ý nhóm là D2 + D3, bổ sung D5 (bootstrap).

- **D2:** Phân tích sự thay đổi giữa các năm hoặc đổi dạng bảng để so sánh có mục đích; không chỉ đếm số dòng theo năm.
- **D3:** Tạo biến mới có ý nghĩa với câu hỏi, giải thích công thức và cách dùng; không chỉ đổi mã thành nhãn.
- **D5:** Đánh giá độ chắc chắn hoặc độ lớn của chênh lệch, chẳng hạn bằng khoảng tin cậy.

### Q3. Chênh lệch lương giữa Senior và Mid theo chức danh

- **Câu hỏi chung.** Lương giữa Senior và Mid khác nhau thế nào theo từng chức danh, và chênh lệch đó thay đổi ra sao từ 2024 sang 2025?
- **Phân tích chi tiết.** Xét những người làm toàn thời gian tại công ty quy mô vừa ở Mỹ, trong từng chức danh được chọn.
  1. Lương trung vị của Senior cao hơn hoặc thấp hơn Mid bao nhiêu phần trăm?
  2. Độ phân tán của nửa giữa phân phối lương (IQR) khác nhau thế nào giữa hai cấp?
  3. Từ 2024 sang 2025, mỗi mức chênh thay đổi bao nhiêu và khoảng tin cậy của mức thay đổi là gì?
- **Quyết định.** Ứng viên cân nhắc lên Senior có thể tham khảo cả mức lương điển hình lẫn độ phân tán lương quan sát được.
- **Khác biệt với câu của thành viên khác.** Q3 so hai cấp kinh nghiệm trong cùng chức danh. Q1 của Dũng so trung vị lương giữa hai chức danh trong cùng cấp kinh nghiệm và hình thức làm việc. Tập Q3 bỏ Data Engineer và Machine Learning Engineer, đồng thời bỏ Data Scientist vì Q1 dùng làm đối chiếu bổ sung. Q3 xét thêm độ phân tán lương. Bootstrap dùng để lượng hóa độ bất định. Q1 cũng nêu bootstrap như một lựa chọn bổ sung.
- **Căn cứ EDA.** Lương thường cao hơn ở cấp kinh nghiệm cao. Mẫu tập trung ở công ty Mỹ, quy mô M và việc toàn thời gian, còn số bản ghi theo năm không đều.
- **Dữ liệu.** Lọc `employment_type = FT`, `company_size = M`, `company_location = US` và `experience_level` thuộc MI, SE. Dùng `salary_in_usd` và `job_title`. Sau khi loại ba chức danh dùng trong Q1, có 30 chức danh đạt ngưỡng ít nhất 30 bản ghi ở cả bốn ô năm × cấp của 2024–2025. Dùng 2023 làm mốc phụ khi cả MI và SE đều có ít nhất 30 bản ghi, áp dụng cho Data Analyst và Research Scientist.
- **Phạm vi chức danh.** Dùng danh sách cố định gồm Data Analyst, Research Scientist, Analytics Engineer, Research Engineer và Business Intelligence Analyst trước khi tính chênh lệch lương. Danh sách này bao quát các vai trò phân tích dữ liệu, nghiên cứu, kỹ thuật phục vụ phân tích, kỹ thuật phục vụ nghiên cứu và phân tích thông tin kinh doanh. Ngưỡng cỡ mẫu kiểm tra điều kiện đưa vào phân tích. Kết luận chỉ áp dụng cho năm chức danh được nêu trong phạm vi mẫu đã lọc.
- **D2.** Lập bảng chức danh × năm với số bản ghi, trung vị và các phân vị 25%, 75% của từng cấp. Đối chiếu chính giữa 2024 và 2025. Hiển thị riêng mốc phụ 2023 ở hai chức danh đủ mẫu.
- **D3 và độ bất định.** Tính chênh lệch trung vị (%) = `100 × (trung vị SE / trung vị MI − 1)` và chênh lệch độ phân tán (%) = `100 × (IQR SE / IQR MI − 1)`, với `IQR = P75 − P25`. Chênh lệch IQR dương cho thấy nửa giữa phân phối lương Senior trải rộng hơn. Lấy mẫu lại độc lập có hoàn lại trong từng ô chức danh × năm × cấp, giữ nguyên cỡ mẫu, với `B = 5.000` và `random_state` cố định. Tính lại cả hai đại lượng và hiệu 2025 trừ 2024 theo điểm phần trăm trong từng lượt. Dùng phân vị 2,5% và 97,5% để lập khoảng tin cậy bootstrap 95% (D5). Nếu IQR của MI bằng 0 trong một lượt, bỏ tỷ số của lượt đó và báo số lượt bị bỏ.
- **Hai biểu đồ.** Vẽ điểm kèm khoảng tin cậy theo năm cho chênh lệch trung vị và chênh lệch IQR, tách ô theo đại lượng và đánh dấu mốc phụ 2023. Vẽ biểu đồ điểm kèm khoảng tin cậy cho hiệu 2025 trừ 2024 của hai đại lượng theo chức danh, với mốc 0 điểm phần trăm.
- **Kiểm tra và giới hạn.** Tập chính có 20 ô, từ 40 đến 903 bản ghi mỗi ô. Ô nhỏ nhất là Business Intelligence Analyst, 2025, MI (`n = 40`). Mốc phụ có 4 ô ở hai chức danh đủ mẫu. Ngưỡng cỡ mẫu dùng để sàng lọc. Khoảng tin cậy phản ánh dao động khi lấy mẫu lại từ khảo sát. So sánh giữa hai nhóm người và qua các năm chỉ mô tả chênh lệch quan sát được.

## Q4 - ML

### Q4. Xếp hạng khả năng làm từ xa qua các năm

- **Câu hỏi chung.** Trong mẫu khảo sát Remote/On-site năm 2025, tỷ lệ Remote khi chọn 20% bản ghi được mô hình xếp hạng cao nhất khác thế nào so với khi chọn ngẫu nhiên?
- **Phân tích chi tiết.** Dùng mô hình học từ dữ liệu 2022–2024 và đánh giá trên mẫu năm 2025.
  1. Trong 20% bản ghi được mô hình xếp hạng cao nhất, bao nhiêu phần trăm có nhãn Remote?
  2. Tỷ lệ đó chênh bao nhiêu điểm phần trăm và gấp bao nhiêu lần tỷ lệ Remote nền khi chọn ngẫu nhiên trong cùng mẫu?
- **Quyết định và phạm vi áp dụng.** Việc ứng viên dùng điểm để chọn 20% tin tuyển dụng chưa ghi hình thức làm việc rồi hỏi nhà tuyển dụng là một ứng dụng giả định. Precision@top 20% chỉ đo hiệu quả xếp hạng trên mẫu khảo sát Remote/On-site. Cần kiểm chứng trên dữ liệu tin tuyển dụng trước khi dựa vào điểm để ưu tiên liên hệ, vì tỷ lệ Remote và quan hệ giữa đặc điểm công việc với Remote có thể khác. Tình huống có Hybrid nằm ngoài phạm vi đánh giá này.
- **Khác biệt với câu của thành viên khác.** Q2 của Dũng dự đoán lương USD. Q5 của An dùng `work_mode` để chia nhóm so lương. Q4 dự đoán `work_mode` và chỉ dùng đặc điểm công việc ngoài thông tin lương.
- **Căn cứ EDA và đích.** Tỷ trọng Remote thay đổi theo năm và Hybrid chiếm khoảng 0,45% toàn mẫu. Giữ Remote và On-site, lấy Remote làm lớp dương. Kiểm tra tỷ lệ Remote sau khi lọc ở mỗi năm.
- **Đầu vào và cột loại.** Cố định ba đầu vào `job_title`, `experience_level` và `company_size` theo thông tin giả định có sẵn khi đọc tin. Trong 17 cột CSV, loại `work_mode` (đích), `remote_ratio` (trùng đích), `employee_residence` (nơi ở của người đã làm việc, thường chưa biết khi đọc tin) và `salary`, `salary_in_usd`, `salary_currency`, `salary_outlier_flag` (thông tin lương ngoài phạm vi đầu vào). Bỏ `experience_level_label` và `employment_type_label` vì chỉ diễn giải mã. Bỏ `role_family` và `isco_group_hint` vì là ánh xạ gần đúng từ chức danh. `work_year` chỉ dùng để chia dữ liệu. Giữ mọi loại hình việc làm khi lọc mẫu. `employment_type` và `company_location` nằm ngoài bộ đầu vào đã định.
- **Mốc, mô hình và thước đo.** So logistic regression và random forest với `DummyClassifier(strategy="prior")`. Dùng AP, chênh lệch AP so với mốc và ROC-AUC để đánh giá xếp hạng chung. Với ngân sách cố định 20%, làm tròn lên số bản ghi được chọn và xử lý đồng điểm ở ranh giới bằng thứ tự ngẫu nhiên với seed cố định. Precision@top 20% là tỷ lệ Remote thật trong số bản ghi được chọn. Báo chênh lệch với tỷ lệ Remote nền theo điểm phần trăm và `lift = precision@top 20% / tỷ lệ Remote nền` của cùng tập đánh giá. Báo AP, precision@top 20% và lift riêng cho fold 2023, fold 2024 và tập 2025. Xem mức cải thiện là ổn định nếu lift 2025 cùng phía so với mốc ngẫu nhiên và có mức chênh so với mốc tương đương hai fold.
- **Lỗi, biểu đồ và giới hạn.** Xem các bản ghi Remote bị xếp thấp và On-site bị xếp cao theo chức danh, cấp độ hoặc quy mô. Vẽ đường precision–recall trên tập 2025 kèm mốc tỷ lệ Remote. Vẽ lift theo năm đánh giá với đường mốc ngẫu nhiên ở 1. Nếu mô hình chỉ hơn mốc một ít, đó vẫn là kết quả hợp lệ về giá trị xếp hạng của ba đầu vào trên mẫu khảo sát.

### Thiết kế đánh giá chung

- Q4 dùng 2022–2024 để phát triển mô hình và giữ 2025 làm tập kiểm tra cuối. Hai năm 2020–2021 chỉ có 289 bản ghi gồm 149 Remote, 47 On-site và 93 Hybrid. Sau khi bỏ Hybrid, cơ cấu lớp nghiêng mạnh về Remote. Kiểm tra chéo cần có cả hai lớp trong từng năm và đủ bản ghi ở mỗi phía. Kiểm tra sơ bộ xác nhận cả hai lớp có mặt ở từng năm 2022–2025. CSV thiếu mã nhân viên để chia theo đối tượng.
- Dữ liệu 2025 đã xuất hiện trong EDA và các kiểm tra mô tả sơ bộ. Chỉ dùng 2022–2024 để chọn đầu vào, mô hình và siêu tham số. Khóa danh sách đầu vào, cấu hình và ngân sách top 20% trước lần đánh giá cuối. Điểm số và phân tích lỗi trên 2025 chỉ dùng để báo cáo kết quả của cấu hình đã khóa.
- Chia theo thời gian (2022 → 2023, 2022–2023 → 2024) cho mốc và hai mô hình. Báo cỡ mẫu, tỷ lệ lớp và tỷ lệ dòng có chức danh chưa gặp trong tập huấn luyện. Tỷ lệ chức danh chưa gặp tính theo dòng là 40,77% ở tập xác thực 2024.
- Đưa tiền xử lý và mô hình vào `scikit-learn Pipeline`. Học one-hot từ phần huấn luyện của từng fold, xử lý giá trị thiếu khi cần và cho phép gặp danh mục mới. Chọn `C` cho logistic regression, `max_depth` và `min_samples_leaf` cho random forest dựa trên trung bình AP không trọng số của hai fold. Báo AP, precision@top 20% và lift riêng từng fold, kèm AP trung bình. Huấn luyện lại trên 2022–2024 với cấu hình đã khóa rồi đánh giá trên 2025.
- Chỉ dùng `work_year` để chia dữ liệu. Báo số dòng sau mỗi bước lọc và cỡ mẫu khi phân tích lỗi theo nhóm. Xem một vài trường hợp sai điển hình. Dùng độ quan trọng hoán vị theo cột đầu vào để xem điểm số nhạy với thông tin nào.

## Điểm cần trao đổi khi nhóm chốt

- **Q3.** Nhờ Dũng xác nhận danh sách chức danh Q1 không chồng với tập chức danh mới của Q3.
- **Q4.** Thống nhất cách trình bày mốc huấn luyện. Q2 dùng 2020–2024 để dự đoán lương. Q4 dùng 2022–2024 vì hai năm đầu ít bản ghi, lệch về Remote và cần đủ dữ liệu cho cả hai lớp khi kiểm tra chéo theo năm.

## Đủ điều kiện để nhóm chốt khi

- [ ] Hai câu có mục đích khác nhau và không lặp câu của thành viên khác.
- [ ] Q3 dùng ít nhất hai tiêu chí độ sâu, có cách làm cụ thể.
- [ ] Q4 đủ kế hoạch ML: đầu vào hợp lệ, cách chia dữ liệu, hai mô hình + mốc đơn giản, Pipeline, kiểm tra chéo, thước đo, xem lỗi và giải thích.
- [ ] Cả hai câu đều có người dùng kết quả, cột dữ liệu và kế hoạch ít nhất hai biểu đồ.
