# Task câu hỏi — Võ Nguyễn Việt Hoàng

**MSSV:** 24120249  
**Phụ trách:** Q3 non-ML và Q4 ML.  
**Đọc trước:** [Yêu cầu chung và tiêu chí của nhóm](README.md).

## Các bước thực hiện

- [x] Đọc EDA trong [notebook khám phá dữ liệu](../../notebooks/01_collection_exploration.ipynb), ghi lại quan sát dẫn đến mỗi câu hỏi.
- [x] Lên các phương án Q3, Q4, nêu người dùng kết quả và phép kiểm tra khả thi.
- [x] Kiểm tra sơ bộ cỡ mẫu sau lọc và sự hiện diện của hai lớp theo năm.
- [x] Trao đổi với Dũng để hai câu ML trả lời hai vấn đề khác nhau, không chỉ đổi thuật toán.
- [x] Họp nhóm chốt hai câu hỏi.

## Q3 — Chênh lệch lương giữa Senior và Mid theo chức danh

Trong cùng một chức danh, lương trung vị và độ rộng của nửa giữa phân phối lương (IQR) khác nhau thế nào giữa Senior và Mid? Mức chênh thay đổi ra sao từ 2024 sang 2025? Người cân nhắc lên Senior có thể tham khảo cả mức lương điển hình lẫn độ phân tán trong mẫu.

- **Dữ liệu và phạm vi (D4).** Giữ việc toàn thời gian (`FT`) ở công ty vừa (`M`) tại Mỹ (`US`), cấp `MI` hoặc `SE`. Phân tích toàn bộ 33 chức danh có ít nhất 30 dòng ở từng ô của bốn tổ hợp năm × cấp trong 2024–2025. Tập này gồm cả Data Engineer, Machine Learning Engineer và Data Scientist. Q3 so hai cấp trong từng chức danh. Q1 của Dũng so giữa các chức danh trong cùng cấp và hình thức làm việc.
- **Đối chiếu theo năm (D2).** Lập bảng cỡ mẫu, trung vị, P25, P75 và IQR theo chức danh, năm và cấp. Báo thay đổi từ 2024 sang 2025 theo điểm phần trăm. Mốc phụ 2023 gồm 5 chức danh có đủ 30 dòng ở từng cấp, tương ứng 10 ô.
- **Đại lượng và mức bất định (D3, D5).** Tính `100 × (Senior / Mid − 1)` riêng cho trung vị và IQR, với `IQR = P75 − P25`. Lấy mẫu lại có hoàn lại 5.000 lần trong từng ô với seed cố định. Dùng phân vị 2,5% và 97,5% để lập khoảng bootstrap 95%. Bỏ lượt có mẫu số bằng 0 hoặc thiếu kết quả một trong hai năm khi tính hiệu.
- **Thử ngưỡng khác (D6).** Nâng ngưỡng lên 50 dòng mỗi ô. Đối chiếu số chức danh, số ô, số dòng và số chức danh có mức chênh tăng hoặc giảm giữa hai ngưỡng. Phép thử cho thấy ảnh hưởng của việc bỏ nhóm ít mẫu lên kết quả chung.
- **Trình bày.** Vẽ bộ 3 biểu đồ gồm: Dumbbell so chênh lệch trung vị 2024–2025 kèm cột Δ (tô đậm khi |Δ| ≥ 10 pp), Forest plot Δ trung vị kèm khoảng bootstrap 95% tách 2 tầng mẫu đủ lớn (n ≥ 150) và mẫu nhỏ (n < 150) (hình chính), và Funnel plot |Δ| theo cỡ mẫu cho cả trung vị lẫn IQR kèm đường biên kỳ vọng ~1/√n.
- **Giới hạn.** Khoảng bootstrap tính riêng theo nghề và chưa hiệu chỉnh đa so sánh. Mỗi năm có các dòng khảo sát riêng. Kết quả mô tả chênh lệch trong phạm vi đã lọc.

## Q4 — Gợi ý điền nhãn hình thức làm việc

Với bản ghi khảo sát thiếu `work_mode` nhưng đã có sáu đầu vào, mô hình gợi ý nhãn `On-site` hoặc `Remote` chính xác đến đâu? Người rà soát dữ liệu có thể dùng kết quả làm gợi ý để kiểm tra bản ghi. Q2 của Dũng dùng lương USD làm biến đích, còn Q4 dùng hình thức làm việc làm biến đích. Q5 của An dùng hình thức làm việc để chia nhóm so lương.

- **Dữ liệu và đầu vào.** Giữ các bản ghi On-site và Remote. Hybrid hiếm, đặc biệt ở năm 2025, nên nằm ngoài phạm vi thí nghiệm. Dùng `job_title`, `experience_level`, `company_size`, `salary_in_usd`, `employee_residence` và `company_location`. `work_year` phục vụ chia dữ liệu. `remote_ratio` ánh xạ trực tiếp đến nhãn và chỉ dùng để đối chiếu. Bảng trong notebook nêu vai trò của toàn bộ 17 cột.
- **Chia ngẫu nhiên.** Chia 80/20 theo dòng, phân tầng theo nhãn. Chọn siêu tham số bằng kiểm tra chéo phân tầng 5 lượt trên phần huấn luyện. Phép chia này đo kết quả trên các bản ghi giữ lại trong cùng khảo sát, có thể dùng một số dòng năm 2025 để dự đoán dòng các năm trước.
- **Chia theo năm.** Huấn luyện trên 2022–2024 và đánh giá trên 2025. Chọn siêu tham số bằng hai lượt kiểm tra theo thời gian, 2022 → 2023 và 2022–2023 → 2024. Báo số dòng, phân phối nhãn và tỷ lệ chức danh chưa gặp.
- **Tiền xử lý và mô hình.** Đặt điền khuyết, mã hóa cột phân loại và biến đổi lương trong `Pipeline` và `ColumnTransformer`, chỉ fit trên phần huấn luyện mỗi lượt. So sánh hồi quy logistic, rừng ngẫu nhiên và mốc luôn dự đoán nhãn phổ biến nhất. Cả hai cách chia dùng `TargetEncoder` cho chức danh, kèm one-hot cho bốn cột phân loại còn lại. Chọn bằng macro-F1.
- **Đánh giá và biểu đồ.** Báo macro-F1 kèm khoảng bootstrap 95% từ 2.000 lượt lấy lại cặp nhãn thật và nhãn dự đoán. Báo accuracy, F1 theo nhãn và ma trận nhầm lẫn. Xem lỗi theo cấp kinh nghiệm, quy mô công ty, chức danh đã gặp hoặc mới và ví dụ sai cụ thể. Vẽ biểu đồ so sánh điểm và tỷ lệ sai theo cấp, tính độ quan trọng bằng hoán vị từng cột.
- **Giới hạn.** Lương USD và quốc gia cư trú phải có sẵn khi gợi ý nhãn. Quốc gia cư trú khác vị trí công ty có thể gián tiếp gợi ra nhãn Remote. Khảo sát ghi nhận người đã đi làm, nên điểm hiện tại chỉ mô tả bối cảnh khảo sát đã có các đầu vào. CSV thiếu mã công ty để xác minh khả năng dự đoán trên công ty mới.

## Đủ điều kiện để nhóm chốt khi

- [x] Hai câu có mục đích khác nhau và không lặp câu của thành viên khác.
- [x] Q3 dùng ít nhất hai tiêu chí độ sâu, có cách làm cụ thể.
- [x] Q4 đủ thiết kế đánh giá ML, gồm đầu vào, cách chia, mô hình, mốc so sánh, tiền xử lý, thước đo và phân tích lỗi.
- [x] Cả hai câu đều có người dùng kết quả, cột dữ liệu và ít nhất hai biểu đồ.

[Notebook Q3](../../notebooks/02b_analysis_salary_gaps.ipynb#cau-hoi-4) · [Notebook Q4](../../notebooks/03a_ml_workmode_prediction.ipynb#cau-hoi-5)
