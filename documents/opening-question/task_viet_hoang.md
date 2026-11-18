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

**Định hướng tiêu chí** theo gợi ý nhóm là D2 + D3. Q3–1 và Q3–3 bổ sung D5. Q3–2 bổ sung D5 và D6.

- **D2:** Phân tích sự thay đổi giữa các năm hoặc đổi dạng bảng để so sánh có mục đích; không chỉ đếm số dòng theo năm.
- **D3:** Tạo biến mới có ý nghĩa với câu hỏi, giải thích công thức và cách dùng; không chỉ đổi mã thành nhãn.

### Q3–1. Chênh lệch lương giữa Senior và Mid theo chức danh

- **Câu hỏi và quyết định.** Trong nhóm làm toàn thời gian tại công ty quy mô vừa ở Mỹ, trung vị lương Senior cao hơn hoặc thấp hơn Mid bao nhiêu phần trăm ở từng chức danh? Chênh lệch thu hẹp hay nới rộng từ 2023 đến 2025 và mức thay đổi bất định đến đâu? Ứng viên có thể dùng kết quả để tham khảo mức chênh lệch lương giữa hai cấp khi cân nhắc lên Senior.
- **Căn cứ EDA.** Lương thường cao hơn ở cấp kinh nghiệm cao. Mẫu tập trung ở công ty Mỹ, quy mô M và việc toàn thời gian, còn số bản ghi theo năm không đều.
- **Dữ liệu.** Lọc `employment_type = FT`, `company_size = M`, `company_location = US`, `work_year` từ 2023 đến 2025 và `experience_level` thuộc MI, SE. Dùng `salary_in_usd` cho năm chức danh trong `job_title`: Data Analyst, Data Engineer, Data Scientist, Machine Learning Engineer và Research Scientist.
- **D2.** Lập bảng chức danh × năm với trung vị lương và số bản ghi của từng cấp. So sánh qua ba năm và báo chênh lệch giữa hai mốc 2023 và 2025.
- **D3 và độ bất định.** Tính chênh lệch lương (%) = `100 × (trung vị SE / trung vị MI − 1)`. Lấy mẫu lại độc lập có hoàn lại trong từng ô chức danh × năm × cấp, giữ nguyên cỡ mẫu mỗi ô, với `B = 5.000` lượt và `random_state` cố định. Mỗi lượt tính lại chênh lệch từng năm và hiệu `chênh lệch 2025 − chênh lệch 2023` theo điểm phần trăm. Lấy phân vị 2,5% và 97,5% của từng đại lượng để lập khoảng tin cậy bootstrap 95% theo phương pháp phân vị (D5).
- **Hai biểu đồ.** Biểu đồ đường theo năm, mỗi chức danh một ô nhỏ, cho thấy chênh lệch lương từng năm và khoảng tin cậy. Biểu đồ điểm kèm khoảng tin cậy cho thay đổi 2025 so với 2023 giúp so mức thay đổi giữa các chức danh.
- **Kiểm tra và giới hạn.** Kiểm tra sơ bộ CSV cho thấy cả 30 ô chức danh × năm × cấp đều có dữ liệu, từ 39 đến 1.317 bản ghi mỗi ô. Báo cỡ mẫu cụ thể cho từng ô khi phân tích. Ô nhỏ nhất là Research Scientist, 2023, MI (`n = 39`). Diễn giải thận trọng vì phân phối bootstrap của trung vị ở ô nhỏ có thể rời rạc. Kết quả so sánh hai nhóm người trong khảo sát, nên chỉ dùng để tham khảo chênh lệch giữa cấp bậc ở từng chức danh.

### Q3–2. Thay đổi tỷ trọng chức danh trong mẫu từ 2023 đến 2025

- **Câu hỏi và quyết định.** Trong nhóm làm toàn thời gian tại công ty quy mô vừa ở Mỹ, tỷ trọng từng chức danh thay đổi thế nào từ 2023 đến 2025? Nhóm có thể dùng kết quả để chọn các chức danh cần mô tả kỹ hơn trong báo cáo.
- **Căn cứ EDA.** Cơ cấu quy mô công ty và hình thức làm việc thay đổi theo năm. Trong toàn CSV, 56,37% bản ghi thuộc `Other / Unclassified` trong `role_family`, nên phân tích dùng chức danh gốc.
- **Dữ liệu.** Dùng `job_title`, `work_year`, `employment_type`, `company_size` và `company_location`. Xét giai đoạn 2023–2025 trong mẫu lọc FT, M, US và trong toàn mẫu cùng giai đoạn.
- **D2.** Lập bảng chức danh × năm cho hai phạm vi. Đối chiếu hướng và thứ hạng thay đổi để kiểm tra độ nhạy với bộ lọc (D6). Hai phạm vi chồng lấn lớn vì mẫu FT/M/US chiếm 81,67% toàn mẫu cùng giai đoạn. Mẫu số là tổng số bản ghi theo năm trong mỗi phạm vi, kể cả các chức danh vắng trên biểu đồ.
- **D3 và độ bất định.** Tính `p_năm = số bản ghi của chức danh / tổng số bản ghi cùng năm` và `Δ = 100 × (p_2025 − p_2023)` theo điểm phần trăm. Trong mỗi phạm vi, mỗi lượt lấy mẫu lại có hoàn lại từ toàn bộ bản ghi của 2023 và 2025, riêng từng năm, giữ nguyên `N_2023` và `N_2025`. Đếm lại đồng thời tỷ trọng của mọi chức danh và tính lại `Δ`. Dùng `B = 5.000` lượt, `random_state` cố định và phân vị 2,5%–97,5% để lập khoảng tin cậy bootstrap 95% riêng cho từng chức danh, chưa hiệu chỉnh so sánh nhiều lần (D5).
- **Hai biểu đồ.** Dùng cùng danh sách 10 chức danh có tổng số bản ghi cao nhất trong mẫu lọc 2023–2025. Tách nhóm có bản ghi từ 2023 và nhóm xuất hiện trong mẫu từ 2024 trở đi. Vẽ đường tỷ trọng theo năm trong mẫu lọc và điểm ghép cặp kèm khoảng tin cậy cho `Δ` ở hai phạm vi, với mốc 0 điểm phần trăm.
- **Kiểm tra và giới hạn.** Mẫu lọc có 65, 216 và 269 chức danh lần lượt trong 2023–2025. Trong 10 chức danh phổ biến nhất năm 2025, 6 chức danh có 0 bản ghi năm 2023. Một số chức danh Data giảm tỷ trọng dù số bản ghi tăng, như Data Scientist. Mẫu số tăng và cơ cấu mẫu mở rộng có thể giải thích phần lớn mức giảm tỷ trọng quan sát được. Với chức danh vắng ở 2023 trong một phạm vi, bootstrap luôn cho `p_2023 = 0`, nên khoảng tin cậy của `Δ` chỉ phản ánh dao động khi lấy mẫu lại từ năm 2025.

### Q3–3. Chênh lệch lương Remote so với On-site theo chức danh và cấp độ

- **Câu hỏi và quyết định.** Đây là phương án dự phòng. Trong nhóm làm toàn thời gian tại công ty quy mô vừa ở Mỹ, với cùng chức danh và cấp độ, trung vị lương Remote cao hơn hay thấp hơn On-site bao nhiêu phần trăm? Mức chênh thay đổi thế nào từ 2023 đến 2025? Ứng viên cân nhắc làm từ xa hay tại chỗ có thể tham khảo mức chênh trong khảo sát.
- **Căn cứ EDA.** Trung vị lương Remote và On-site trên toàn mẫu khá gần nhau. So sánh theo chức danh, cấp độ và năm giúp xem mức chênh có khác giữa các nhóm.
- **Dữ liệu.** Dùng năm chức danh, hai cấp MI/SE và bộ lọc FT/M/US giai đoạn 2023–2025 như Q3–1. Dùng `salary_in_usd` và chỉ giữ `work_mode` là Remote hoặc On-site. Hybrid hiếm trong toàn CSV và vắng trong phạm vi này.
- **D2.** Pivot theo chức danh × cấp × năm, đặt trung vị lương USD và cỡ mẫu của Remote và On-site cạnh nhau.
- **D3 và độ bất định.** Tính `100 × (trung vị Remote / trung vị On-site − 1)`. Với các cặp đủ cỡ mẫu, bootstrap theo phương pháp phân vị như Q3–1. Lấy mẫu lại có hoàn lại độc lập trong từng ô chức danh × cấp × năm × hình thức, giữ nguyên cỡ mẫu, với `B = 5.000` lượt và `random_state` cố định. Lấy phân vị 2,5% và 97,5% cho khoảng tin cậy 95% (D5) của chênh lệch từng năm và hiệu 2025 trừ 2023 theo điểm phần trăm nếu cả hai mốc đủ dữ liệu.
- **Hai biểu đồ.** Vẽ điểm kèm khoảng tin cậy theo năm cho từng chức danh, tách theo cấp. Vẽ điểm ghép cặp trung vị USD Remote và On-site kèm cỡ mẫu để thấy mức lương tạo nên tỷ lệ.
- **Kiểm tra và giới hạn.** Có đủ 60 ô, từ 12 đến 939 bản ghi mỗi ô. Đánh dấu 5 ô dưới 30 bản ghi gồm Remote ở Machine Learning Engineer MI 2023, Research Scientist MI 2023 và 2025, Research Scientist SE 2023, cùng On-site ở Research Scientist MI 2023. Giữ số đếm trong bảng và bỏ 4 cặp so sánh có ít nhất một ô dưới ngưỡng. Khác biệt giữa hai nhóm khảo sát có thể liên quan đến công ty, bang hoặc chuyên môn cụ thể. Dữ liệu này chưa xác định được tác động nhân quả của làm từ xa. Q3–3 dùng `work_mode` để phân nhóm lương, còn Q4–1 dự đoán `work_mode`. Cách tính gần Q3–1 và chủ đề có thể trùng Q6 của Bảo An.

## Q4 - ML

Đối chiếu đích dự đoán và quyết định cần hỗ trợ với Q2 của Dũng trước khi chốt. Cách làm theo [checklist ML](README.md#câu-ml-cần-lên-kế-hoạch-đủ-các-bước).

### Thiết kế đánh giá chung

- Bỏ 2020–2021 vì chỉ có 289 bản ghi. Dùng 2022–2024 để phát triển mô hình và giữ 2025 làm tập kiểm tra cuối. CSV thiếu mã nhân viên để chia theo đối tượng. Kiểm tra sơ bộ cho thấy Q4–1 và Q4–2 đều có cả hai lớp ở từng năm 2022–2025. Báo số dòng và tỷ lệ lớp từng năm khi đánh giá. Dùng kiểm tra chéo theo thời gian trên tập phát triển (2022 → 2023, 2022–2023 → 2024), rồi huấn luyện lại đến hết 2024 với thiết lập đã chọn.
- Báo cỡ mẫu huấn luyện và xác thực sau lọc, cùng tỷ lệ dòng có chức danh mới ở từng fold và tập kiểm tra. Fold 2022–2023 → 2024 có 40,77% chức danh chưa gặp tính theo số dòng ở Q4–1 và 40,03% ở Q4–2/Q4–3. Tỷ lệ này là 5,42% trên tập 2025 cho cả ba phương án. Chọn tham số theo trung bình không trọng số của thước đo chính trên hai fold (AP cho phân loại, MAE USD cho hồi quy).
- Đưa tiền xử lý và mô hình vào `scikit-learn Pipeline`. Mã hóa biến phân loại bằng one-hot, xử lý giá trị thiếu khi cần và cho phép gặp danh mục mới. Các bước học từ dữ liệu và chọn tham số chỉ dùng phần huấn luyện trong mỗi lượt. Áp dụng cùng cách chia cho mốc đơn giản và hai mô hình của từng phương án.
- Chỉ dùng `work_year` để chia dữ liệu và loại cột này khỏi đặc trưng đầu vào. Báo số dòng sau mỗi bước lọc và cỡ mẫu khi phân tích lỗi theo nhóm. Xem một vài trường hợp sai điển hình. Với mô hình đã chọn, dùng độ quan trọng hoán vị theo cột đầu vào để xem điểm số nhạy với thông tin nào.
- Với Q4–3, `salary_in_usd` không thiếu và đều dương trong 2022–2025. Có 293/696 tổ hợp chức danh × cấp độ năm 2025 chưa gặp trong 2022–2024, chiếm 6,37% số dòng năm 2025, nên mốc trung vị nhóm cần cơ chế lùi bậc.

### Q4–1. Xếp hạng khả năng làm từ xa qua các năm

- **Câu hỏi và quyết định.** Biết chức danh, cấp độ và quy mô công ty, mô hình xếp các vị trí Remote cao đến đâu so với mốc dựa trên tỷ lệ nền? Mức cải thiện trên năm 2023–2024 có còn thấy ở 2025 không? Ứng viên có thể dùng thứ hạng để ưu tiên hỏi nhà tuyển dụng về hình thức làm việc khi tin chưa ghi rõ.
- **Căn cứ EDA và đích.** Tỷ trọng Remote thay đổi theo năm và Hybrid chiếm khoảng 0,45% toàn mẫu. Giữ Remote và On-site, lấy Remote làm lớp dương. Kiểm tra tỷ lệ Remote sau khi lọc ở mỗi năm.
- **Đầu vào và cột loại.** Dùng `job_title`, `experience_level` và `company_size` nếu tin đã cung cấp ba thông tin này. Dùng `work_mode` để tạo đích và loại khỏi đầu vào cùng `remote_ratio` vì hai cột mã hóa cùng thông tin. Loại `employee_residence` vì là thông tin của người đã làm việc và thường chưa biết khi đọc tin. Trong mẫu Q4–1, 94/99 bản ghi có nước cư trú khác nước công ty là Remote.
- **Mốc, mô hình và thước đo.** Dùng `DummyClassifier(strategy="prior")` làm mốc, so với logistic regression và random forest. Dùng Average Precision (AP) để đánh giá khả năng ưu tiên lớp Remote và báo `AP mô hình − AP mốc` theo năm. Báo thêm ROC-AUC để có thước đo xếp hạng bổ sung khi AP mốc thay đổi theo tỷ lệ Remote của tập đánh giá. Chọn ngưỡng từ tập phát triển nếu cần phân tích precision và recall tại một ngưỡng cụ thể.
- **Lỗi, biểu đồ và giới hạn.** Xem trường hợp Remote bị xếp thấp và On-site bị xếp cao theo chức danh, cấp độ hoặc quy mô. Vẽ đường precision–recall của hai mô hình trên 2025 kèm mốc tỷ lệ Remote. Vẽ thêm AP theo năm đánh giá kèm AP mốc để thấy mức cải thiện khi tỷ lệ nền thay đổi. Nếu mức cải thiện nhỏ, kết quả cho thấy ba đầu vào có giá trị xếp hạng hạn chế trên mẫu kiểm tra.

### Q4–2. Giá trị thông tin của lương khi phân biệt cấp bậc

- **Câu hỏi và quyết định.** Thêm `salary_in_usd` vào các đặc điểm việc làm cải thiện bao nhiêu khả năng phân biệt SE/EX với EN/MI? So sánh mô hình có và không có lương để đánh giá giá trị thông tin bổ sung của lương trong mẫu khảo sát.
- **Căn cứ EDA và đích.** EDA ghi nhận lương thường cao hơn ở cấp kinh nghiệm cao. Từ `experience_level`, gộp SE/EX thành lớp dương và EN/MI thành lớp còn lại. Báo tỷ lệ lớp theo năm và theo tập.
- **Đầu vào và cột loại.** Bộ cơ sở dùng các đặc điểm việc làm `job_title`, `work_mode`, `company_location` và `company_size`. Bộ mở rộng thêm `salary_in_usd`. Loại `experience_level` và `experience_level_label` vì chứa đáp án. Cả hai bộ đều bỏ `salary`, `salary_currency` và `salary_outlier_flag` để chỉ thêm đúng một biến lương. Đánh dấu chức danh chứa từ nguyên vẹn Senior, Junior, Lead, Principal, Head, Director, Staff, Executive, Associate, Manager hoặc Intern, không phân biệt hoa thường. Trong 2022–2025, nhóm khớp có 10.846 dòng (54,73% SE/EX) và nhóm còn lại có 60.778 dòng (56,76% SE/EX). Giữ nguyên tên chức danh. Báo riêng kết quả của mô hình chính trên hai nhóm và kiểm tra độ nhạy bằng cách huấn luyện, xác thực và kiểm tra lại trên tập con loại toàn bộ chức danh khớp.
- **Mốc, mô hình và thước đo.** Dùng `DummyClassifier(strategy="prior")` và chạy cả logistic regression lẫn random forest với từng bộ đầu vào. Chuẩn hóa lương trong Pipeline cho logistic regression khi dùng bộ mở rộng. Tính `AP có lương − AP không có lương` trên cùng tập 2025 cho từng mô hình. Báo thêm balanced accuracy và recall theo lớp để thấy lỗi hai phía.
- **Lỗi, biểu đồ và giới hạn.** Xem cách các lỗi phân loại thay đổi theo chức danh, nước công ty và khoảng lương. Vẽ cột ghép cặp AP có/không có lương cho từng mô hình và ma trận nhầm lẫn của hai cấu hình cùng một mô hình. Cấp bậc trong dữ liệu là cấp được khai báo, nên dự đoán chỉ phản ánh mức độ tương đồng với các nhóm trong mẫu.

### Q4–3. Sai số dự đoán lương theo đặc điểm công việc

- **Điều kiện chọn.** Chỉ dùng nếu Q2 của Dũng không dự đoán lương.
- **Câu hỏi và quyết định.** Nếu đã biết chức danh, cấp kinh nghiệm, hình thức làm việc, nước công ty và quy mô, dự đoán lương USD sai bao nhiêu so với mốc trung vị nhóm? Nhóm nào thường có sai số cao? Ứng viên có thể dùng mức lương dự đoán và sai số quan sát được để tham khảo khi cân nhắc offer.
- **Căn cứ EDA và đích.** Lương có đuôi phải dài nên huấn luyện trên log lương. Bọc Pipeline của mỗi mô hình bằng `TransformedTargetRegressor` với `func=np.log` và `inverse_func=np.exp` để trả dự đoán về USD trước khi chấm MAE trong từng fold.
- **Đầu vào và cột loại.** Dùng `job_title`, `experience_level`, `work_mode`, `company_location` và `company_size` nếu đã biết khi ứng viên tra cứu. Loại `salary_in_usd`, `salary` và `salary_outlier_flag` vì là đáp án hoặc được suy ra từ đáp án. Loại `salary_currency` vì đây là thông tin về cách ghi nhận lương trong dữ liệu.
- **Mốc, mô hình và thước đo.** Dùng trung vị lương USD theo chức danh × cấp độ từ tập huấn luyện. Nếu gặp tổ hợp mới, lùi về trung vị theo cấp độ, rồi trung vị toàn tập huấn luyện. So với Ridge và random forest regressor. Chọn cấu hình theo MAE trên thang USD. Trên tập 2025, báo MAE và trung vị sai số phần trăm tuyệt đối `100 × |dự đoán − thực tế| / thực tế` vì sai số bằng USD có thể khó so sánh giữa các dải lương.
- **Lỗi, biểu đồ và giới hạn.** Báo MAE và sai lệch có dấu (`dự đoán − thực tế`) theo chức danh, cấp độ hoặc khoảng lương kèm số bản ghi. Kiểm tra riêng dải lương cao vì phép đổi ngược bằng `exp` có thể đi kèm sai lệch có hệ thống trên thang USD. Vẽ lương dự đoán so với lương thực tế có đường 45° để thấy lệch ở hai đầu. Vẽ thanh so sánh MAE của mô hình và mốc theo nhóm để biết cải thiện tập trung ở đâu. Dữ liệu lương tự báo cáo và sai số có thể cao với chức danh hiếm. Khi huấn luyện trên 2022–2024 và kiểm tra trên 2025, thay đổi mặt bằng lương qua các năm có thể làm tăng sai số.

## Điểm cần trao đổi khi nhóm chốt

- **Q3–2.** Khi chốt cách đọc kết quả, xem cả khoảng tin cậy của mức thay đổi và mức độ kết luận phụ thuộc vào bộ lọc FT, M, US.
- **Q3–3.** Giữ làm dự phòng và đối chiếu với Q6 của Bảo An trước khi chọn, nhất là nếu Q6 cũng so sánh lương theo hình thức làm việc qua các năm.
- **Q4–1.** Báo mức cải thiện so với mốc theo từng năm. Nhóm cần chốt phạm vi đầu vào có xét `company_location` hay chỉ dùng ba đặc điểm hiện tại.
- **Q4–3.** Xác nhận đích của Q2 với Dũng trước khi chọn phương án dự đoán lương.

## Đủ điều kiện để nhóm chốt khi

- [ ] Hai câu có mục đích khác nhau và không lặp câu của thành viên khác.
- [ ] Q3 dùng ít nhất hai tiêu chí độ sâu, có cách làm cụ thể.
- [ ] Q4 đủ kế hoạch ML: đầu vào hợp lệ, cách chia dữ liệu, hai mô hình + mốc đơn giản, Pipeline, kiểm tra chéo, thước đo, xem lỗi và giải thích.
- [ ] Cả hai câu đều có người dùng kết quả, cột dữ liệu và kế hoạch ít nhất hai biểu đồ.
