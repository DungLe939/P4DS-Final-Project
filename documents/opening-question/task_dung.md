# Task đề xuất câu hỏi - Lê Tấn Dũng

**MSSV:** 24120290  
**Phụ trách:** Q1 non-ML và Q2 ML.  
**Đọc trước:** [Yêu cầu chung và tiêu chí từ đề PDF](README.md).

Mục tiêu đợt này là chốt hai câu hỏi và cách làm dự kiến, chưa cần code toàn bộ phần trả lời. Nội dung dưới đây là đề xuất để nhóm trao đổi, chưa phải kết quả phân tích hay xác nhận đã họp nhóm.

## Các bước thực hiện

- [ ] Đọc EDA trong `Final_Project.ipynb`, ghi lại quan sát dẫn đến mỗi câu hỏi.
- [x] Điền đề xuất Q1, Q2 bên dưới; ghi rõ ai cần kết quả và dữ liệu có đủ không.
- [ ] Trao đổi với Việt Hoàng để hai câu ML trả lời hai vấn đề khác nhau, không chỉ đổi thuật toán.
- [ ] Họp nhóm chốt đề xuất trước khi triển khai phân tích.

## Q1 - Non-ML

**Định hướng tiêu chí:** D4 + D6, có thể đổi sau khi nhóm thống nhất.

- **D4:** Kiểm tra khác biệt còn tồn tại khi so trong những nhóm có cùng đặc điểm, thay vì chỉ so toàn mẫu.
- **D6:** Thử lại với cách lọc ngoại lệ hoặc khoảng năm khác hợp lý, rồi so kết luận.

### Đề xuất Q1: Chênh lệch lương của các chức danh chuyên về AI

**Câu hỏi cụ thể:** Tại Mỹ (việc toàn thời gian, 2023–2025), khi so trong cùng cấp kinh nghiệm và hình thức làm việc, lương trung vị của từng chức danh chuyên AI (`Machine Learning Engineer`, `AI Engineer`) chênh bao nhiêu so với `Data Engineer` và khoảng cách đó thay đổi thế nào theo năm? Kiểm tra độ nhạy (`D6`): chiều và mức thay đổi có giữ nguyên khi chỉ xét công ty quy mô `M` (hoặc loại bỏ các bản ghi có `salary_outlier_flag = True`) không? So sánh bổ sung: khi đổi mốc tham chiếu sang `Data Scientist`, bức tranh chênh lệch thay đổi ra sao?

**Ai quan tâm, kết quả giúp quyết định gì:** Người đang cân nhắc hướng nghề AI/ML và người tham khảo ngân sách tuyển dụng có thể xem các chức danh chuyên AI có chênh lệch lương như thế nào so với những chức danh dữ liệu được chọn. Kết quả giúp đặt kỳ vọng lương trong các nhóm quan sát được, chưa đánh giá lợi ích tài chính của việc một cá nhân học thêm AI hoặc chuyển nghề.

**Giả thuyết xuất phát:** Nếu thị trường coi trọng hơn các công việc phát triển AI, chênh lệch lương của một số chức danh chuyên AI có thể tăng theo thời gian. Phân tích sẽ kiểm tra dấu hiệu phù hợp với giả thuyết này. Chức danh chỉ là cách xác định phạm vi nghề, không phải phép đo kỹ năng AI hoặc mức áp dụng AI của doanh nghiệp. Data Engineer và Data Scientist cũng có thể sử dụng AI, nên không gọi đây là hai nhóm “có AI” và “không có AI”.

**Quan sát từ EDA dẫn đến câu hỏi:**

- Mục 2.5.4 của notebook ghi nhận tương quan giữa lương và năm gần 0 trên toàn mẫu. Một chỉ số chung có thể chưa thể hiện khác biệt theo chức danh và kinh nghiệm.
- Mục 2.5.1 cho thấy cơ cấu quy mô công ty và hình thức làm việc thay đổi theo năm. Vì vậy, so lương các chức danh trên toàn bộ mẫu có thể bị ảnh hưởng bởi thành phần mẫu.
- Mục 2.3.6 cho thấy việc phân loại `role_family` có giới hạn. Đề xuất dùng tên `job_title` cụ thể và công khai danh sách chức danh, không coi nhóm nghề do tác giả gán là thước đo phơi nhiễm AI.

**Cột sử dụng, giai đoạn và nhóm cần lọc:**

- Dùng `salary_in_usd`, `work_year`, `job_title`, `experience_level`, `work_mode`, `employment_type`, `employee_residence`, `company_location`. Dùng thêm `company_size` để mô tả thành phần mẫu và kiểm tra độ nhạy khi chỉ xét quy mô M.
- Giữ `employment_type = FT`, `employee_residence = US`, `company_location = US`, lương hợp lệ và năm 2023–2025. Phạm vi Mỹ được chọn để tránh gộp các thị trường lương khác nhau và vì mẫu tập trung tại Mỹ.
- Phân tích chính: so riêng Machine Learning Engineer với Data Engineer. Phân tích bổ sung: so riêng AI Engineer với Data Engineer ở 2024–2025. Không gộp hai chức danh chuyên AI thành một nhóm, vì tỷ lệ giữa chúng có thể thay đổi qua năm.
- Kiểm tra độ nhạy: giữ nguyên cặp chức danh, thử chỉ xét công ty quy mô M. So sánh bổ sung: thay Data Engineer bằng Data Scientist, giữ nguyên điều kiện lọc và tập nhóm so sánh của từng phân tích. Đây là hai mục đích khác nhau, không yêu cầu hai chức danh tham chiếu phải cho cùng dấu chênh lệch.

**Kiểm tra sơ bộ về tính khả thi (18/11/2026):** Script đọc CSV riêng, không sửa notebook hay dữ liệu, cho số bản ghi sau điều kiện FT và cả hai quốc gia đều là US như sau:

| Chức danh | 2023 | 2024 | 2025 |
|---|---:|---:|---:|
| Machine Learning Engineer | 425 | 1.218 | 1.113 |
| AI Engineer | 35 | 286 | 629 |
| Data Engineer | 725 | 2.274 | 2.348 |
| Data Scientist | 779 | 2.511 | 2.338 |

Các số trên chưa phải số dòng cuối cùng sau sàng lọc từng nhóm. Với quy tắc ít nhất 30 bản ghi mỗi chức danh trong từng nhóm kinh nghiệm × hình thức làm việc × năm:

- Machine Learning Engineer và Data Engineer có ba nhóm xuất hiện đủ mẫu ở cả ba năm: **MI–On-site, SE–On-site, SE–Remote**. Đây là phạm vi chính để so thay đổi theo thời gian.
- AI Engineer không có nhóm đạt quy tắc này ở năm 2023. Trong 2024–2025, có ba nhóm chung: **MI–On-site, SE–On-site, SE–Remote**. Không hạ ngưỡng chỉ để kéo dài đường biểu diễn về 2023.
- Các nhóm trên cũng đủ mẫu khi thay chức danh đối chiếu bằng Data Scientist trong giai đoạn tương ứng. Mốc 30 là quy tắc sàng lọc được công khai, không phải bằng chứng kết quả chắc chắn hoặc có ý nghĩa thống kê.

**Kiểm tra bổ sung từ review PR #11:** Cỡ mẫu trước/sau lọc M đã được đối chiếu bằng script đọc CSV riêng ở lượt review trước. Ba nhóm dự kiến của từng cặp nghề vẫn đủ mẫu trong giai đoạn tương ứng sau khi chỉ giữ công ty M. Tuy nhiên, lọc M không thay đổi dữ liệu ở một số nhóm. Ví dụ với AI Engineer–Data Engineer trong nhóm SE–Remote:

| Năm | AI Engineer trước/sau lọc M | Data Engineer trước/sau lọc M |
|---|---:|---:|
| 2024 | 43 / 43 | 342 / 342 |
| 2025 | 96 / 96 | 409 / 409 |

Các cặp số trong bảng là số bản ghi trước và sau lọc, không phải số liệu lương. Khi đầu vào giữ nguyên, kết quả không đổi không bổ sung bằng chứng về độ bền của kết luận. Ở các nhóm có bản ghi bị loại, chưa tính lại lương nên chưa biết kết quả sẽ thay đổi nhiều hay ít. Phép kiểm tra M vẫn được giữ, nhưng chỉ đánh giá độ nhạy với bộ lọc cụ thể này.

**Tiêu chí đã chọn và cách thực hiện từng tiêu chí:**

- **D4:** Cố định phạm vi quốc gia và loại hình việc làm. Trong mỗi năm, chỉ so hai chức danh trong cùng cấp kinh nghiệm và hình thức làm việc. Khi so qua năm, giữ nguyên tập nhóm chung đủ mẫu để giảm ảnh hưởng của việc nhóm xuất hiện hoặc biến mất.
- **D6:** Giữ nguyên cặp chức danh và tính lại khi chỉ xét công ty quy mô M. Đã kiểm tra cỡ mẫu trước/sau lọc nhưng chưa tính lại chênh lệch lương. Để đối chiếu, dùng cùng tập nhóm đủ mẫu ở cả bộ lọc cơ sở và bộ lọc M trong toàn giai đoạn, cùng trọng số. Báo số dòng và tỷ lệ bị loại riêng cho mỗi chức danh × nhóm × năm; đánh dấu các trường hợp đầu vào không đổi, không xem chúng là bằng chứng bổ sung về độ bền. Nếu phải thu hẹp tập nhóm khi triển khai, tính lại cả kết quả cơ sở trên tập chung đó, đồng thời giữ riêng kết quả chính ban đầu và báo phạm vi bị mất. Không gộp tác động của thay bộ lọc với tác động của thay thành phần nhóm; không hạ ngưỡng để đạt kết quả mong muốn.

**Các bước xử lý, phân tích dự kiến:**

1. Tạo bảng riêng cho Q1. Báo số dòng trước và sau từng bước lọc, số dòng thiếu hoặc lương không hợp lệ nếu có. Giữ ngoại lệ lương hợp lệ trong phân tích chính, dùng trung vị để giảm ảnh hưởng của các giá trị cực đoan.
2. Lập bảng cỡ mẫu theo chức danh × năm × kinh nghiệm × hình thức làm việc. Báo các nhóm bị loại, số dòng và tỷ lệ còn lại của từng chức danh/năm. Không coi nhóm không đủ dữ liệu là chênh lệch bằng 0.
3. Xác định tập nhóm chung của mỗi cặp chức danh trong toàn giai đoạn phân tích. Tập nhóm được chọn theo cỡ mẫu, không dựa trên chiều hoặc độ lớn chênh lệch lương.
4. Trong mỗi nhóm và năm, tính trung vị hai chức danh, chênh lệch USD và chênh lệch tương đối: **100 × (trung vị chức danh chuyên AI / trung vị chức danh tham chiếu − 1)**. Luôn ghi kèm cỡ mẫu hai phía.
5. So sánh chênh lệch của cùng một nhóm giữa năm đầu và năm cuối. Hiệu giữa hai chênh lệch tương đối được báo bằng **điểm phần trăm**, phân biệt với phần trăm tăng của mức lương. Luôn đọc cùng trung vị từng nghề và chênh lệch USD để nhận diện khoảng cách thay đổi do phía nào; không suy ra lương nghề AI tăng chỉ từ việc chênh lệch tương đối tăng.
6. Nếu cần một chỉ số tóm tắt theo năm, lấy trung bình các chênh lệch tương đối với **trọng số bằng nhau, cố định trên tập nhóm chung**. Gọi đúng là “trung bình chênh lệch tương đối giữa các nhóm”, không gọi là chênh lệch trung vị toàn mẫu hoặc mức tăng lương của thị trường. Kết quả từng nhóm vẫn là bằng chứng chính.
7. Thực hiện D6 bằng bộ lọc công ty M, giữ nguyên cặp chức danh và so trên tập nhóm chung đủ mẫu như đã mô tả. Báo thay đổi về chiều, độ lớn, phạm vi bao phủ, số dòng và tỷ lệ bị loại theo từng nhóm. Tách trường hợp dữ liệu đầu vào không đổi khỏi trường hợp có dữ liệu bị loại khi diễn giải. Sau đó so sánh bổ sung với Data Scientist làm tham chiếu; nếu khác dấu so với Data Engineer, diễn giải đó là khác biệt giữa hai đối tượng so sánh, không tự coi là hai kết quả mâu thuẫn hoặc phương pháp thiếu ổn định.
8. Kết luận bằng số cụ thể khi đã chạy phân tích: nhóm nào có chênh lệch dương/âm, chênh lệch thay đổi bao nhiêu và phần nào nhạy với lựa chọn tham chiếu. Không mặc định giả thuyết ban đầu phải đúng.

**Ví dụ về cách diễn giải, không phải kết quả CSV:** Nếu trung vị MLE giữ nguyên 180.000 USD còn Data Engineer giảm từ 150.000 xuống 120.000 USD, chênh lệch tương đối tăng từ 20% lên 50%, tức tăng 30 điểm phần trăm. Khoảng cách lớn hơn trong ví dụ này do lương phía tham chiếu giảm, không phải lương MLE tăng. Vì vậy, bảng kết quả phải giữ trung vị cả hai nghề, chênh lệch USD và chênh lệch tương đối qua từng năm.

**Hai biểu đồ dự kiến và mỗi hình giúp trả lời điều gì:**

1. **Biểu đồ đường chênh lệch lương tương đối theo năm**, tách ô theo cấp kinh nghiệm và hình thức làm việc, đường mốc 0%. Tách rõ Machine Learning Engineer và AI Engineer; AI Engineer chỉ có đường 2024–2025. Hình cho biết chênh lệch tăng/giảm trong từng nhóm tương đương, thay vì bị cơ cấu nhóm che lấp.
2. **Biểu đồ điểm hoặc thanh về thay đổi chênh lệch giữa năm đầu và năm cuối**, đối chiếu bộ lọc cơ sở với chỉ công ty M trên cùng tập nhóm đủ mẫu. Trục đo bằng điểm phần trăm, kèm cỡ mẫu trong bảng liên quan. Hình giúp đánh giá độ nhạy với bộ lọc quy mô công ty. So sánh dùng Data Scientist làm tham chiếu được trình bày ở bảng hoặc ô hình bổ sung, ghi rõ đây là một đối tượng so sánh khác.

### Q1: Hạn chế, ảnh hưởng và hướng xử lý

Các biện pháp dưới đây là kế hoạch, chưa chạy và chưa xác nhận hiệu quả. Phân biệt việc giảm một nguồn sai lệch với việc khắc phục hoàn toàn giới hạn dữ liệu.

| Hạn chế | Ảnh hưởng đến kết luận | Biện pháp hoặc giới hạn cần chấp nhận |
|---|---|---|
| **Không có dữ liệu đo việc áp dụng AI** | Chênh lệch lương tăng chưa chứng minh AI là nguyên nhân; còn nhiều cách giải thích khác. | **Chấp nhận:** trả lời về chênh lệch giữa chức danh, chỉ xem kết quả có phù hợp giả thuyết ban đầu không. Thêm biểu đồ hoặc bootstrap không khắc phục được thiếu hụt này. Không coi 2023 là mốc can thiệp hoặc gọi phép so này là ước lượng tác động của một sự kiện AI. |
| **Chức danh chưa bảo đảm công việc tương đương** | Machine Learning Engineer và Data Engineer có thể khác về kỹ năng, trách nhiệm, địa phương và loại doanh nghiệp dù cùng cấp kinh nghiệm. | **Giảm một phần:** so trong cùng kinh nghiệm, hình thức làm việc; thử riêng công ty quy mô M nếu còn đủ mẫu. **Chấp nhận phần còn lại:** chưa thể gọi chênh lệch là “giá trị của kỹ năng AI” hoặc lợi ích do một cá nhân chuyển nghề. |
| **Chỉ một số nhóm đủ mẫu xuyên suốt** | Phân tích chính hiện chỉ bao phủ MI–On-site, SE–On-site và SE–Remote. Không thể suy rộng sang Entry hoặc Executive. | Báo số dòng và tỷ lệ giữ lại theo chức danh/năm. **Chấp nhận phạm vi hẹp**, không hạ ngưỡng chỉ để có thêm kết quả. AI Engineer chỉ phân tích 2024–2025. Không xem các điểm quan sát ít năm là bằng chứng về xu hướng dài hạn. |
| **Đổi chức danh tham chiếu làm thay đổi đối tượng so sánh** | Machine Learning Engineer có thể cao hơn Data Engineer nhưng thấp hơn Data Scientist. Hai kết quả đó không mâu thuẫn. | Xem Data Scientist là **so sánh bổ sung**, không đòi hai tham chiếu cho cùng dấu. D6 giữ nguyên cặp nghề và thử bộ lọc công ty M trên cùng tập nhóm đủ mẫu. Báo rõ việc đổi tham chiếu và đổi bộ lọc trả lời hai vấn đề khác nhau. |
| **Ngưỡng 30 không bảo đảm chênh lệch chắc chắn** | Một thay đổi nhỏ có thể chỉ phản ánh dao động của mẫu. | Có thể bổ sung bootstrap cho chênh lệch và mức thay đổi, nêu rõ giả định về lấy mẫu, tính độc lập của bản ghi và cách giữ nhóm khi lấy mẫu lại. Nếu chưa làm, **chấp nhận phân tích mô tả**, không khẳng định có ý nghĩa thống kê. Bootstrap cũng không loại được sai lệch chọn mẫu. |
| **Trung bình các chênh lệch không đại diện toàn thị trường** | Trọng số bằng nhau khiến nhóm nhỏ có ảnh hưởng ngang nhóm lớn. | Giữ kết quả từng nhóm làm chính. Chỉ số tổng hợp là phụ và phải gọi đúng tên, không gọi là “mức tăng lương chung của nghề AI”. |
| **Bộ lọc M có thể giữ nguyên toàn bộ bản ghi của một nhóm** | Kết quả không đổi có thể chỉ vì dữ liệu đầu vào không đổi, chưa cho biết kết luận bền trước một thay đổi dữ liệu có ý nghĩa. | Báo số dòng và tỷ lệ bị loại theo từng chức danh, nhóm và năm. Đánh dấu các nhóm không thay đổi đầu vào; chỉ diễn giải độ nhạy với bộ lọc M, không suy rộng thành độ bền trước mọi lựa chọn phân tích. |

**Giới hạn đại diện cần chấp nhận:** Dữ liệu lương tự báo cáo, phạm vi Mỹ và các nhóm đủ mẫu không đại diện toàn thị trường. Không có cơ sở tự đặt trọng số thị trường khi chưa biết cơ cấu thị trường thật. Thiếu định danh để theo dõi cùng một người hoặc doanh nghiệp qua năm. Các mức lương USD là danh nghĩa, chưa thể dùng để kết luận về sức mua; không quan sát việc cùng một người chuyển nghề hoặc tăng lương.

## Q2 - ML

Cần làm rõ người dùng muốn dự đoán điều gì và khi dự đoán đã biết những thông tin nào. Lên kế hoạch theo [checklist ML](README.md#câu-ml-cần-lên-kế-hoạch-đủ-các-bước).

### Đề xuất Q2: Dự đoán lương từ thông tin vị trí công việc

**Câu hỏi và người dùng kết quả:** Từ chức danh, cấp kinh nghiệm, hình thức làm việc và quy mô công ty, mô hình học trên dữ liệu 2020–2024 dự đoán mức lương USD của các bản ghi công việc toàn thời gian tại Mỹ năm 2025 chính xác đến đâu so với cách luôn đoán trung vị? Sai số lớn nhất nằm ở nhóm nghề, cấp kinh nghiệm hoặc khoảng lương nào?

Người tìm việc có thể dùng mức dự đoán như một tham chiếu lương khi chưa biết lương của vị trí. Người tuyển dụng có thể tham khảo khi lập ngân sách sơ bộ. Phân tích cần chỉ ra cả mức cải thiện so với mốc đơn giản và những trường hợp dự đoán chưa hữu ích, không mặc định mô hình sẽ đủ tốt để dùng thực tế.

**Quan sát từ EDA dẫn đến câu hỏi:** Lương khác nhau theo kinh nghiệm và có phân phối lệch với các giá trị cao vượt trội. Mẫu tập trung tại Mỹ và 2024–2025. Vì vậy, chọn phạm vi Mỹ và đánh giá chuyển sang năm sau, đồng thời xem sai số theo nhóm, thay vì chỉ báo độ khớp trên dữ liệu đã học hoặc chia ngẫu nhiên toàn bộ các năm.

**Kết quả cần dự đoán, thời điểm dự đoán:**

- Đích là `salary_in_usd`, dự đoán một giá trị lương bằng USD cho một bản ghi chưa biết lương. Đây không phải dự đoán lương của một người cụ thể qua nhiều năm.
- Tình huống mô phỏng: đã biết bốn thông tin mô tả công việc nhưng chưa biết lương. Dùng dữ liệu có năm ghi nhận trước 2025 để mô phỏng dự đoán cho 2025. CSV không có ngày công bố từng bản ghi nên không khẳng định đây là triển khai thực tế tại thời điểm đầu năm 2025.
- Giữ `employment_type = FT`, `employee_residence = US`, `company_location = US`, năm 2020–2025 và lương hợp lệ. Không giới hạn vào các chức danh của Q1.

**Kiểm tra sơ bộ về tính khả thi (18/11/2026):** Sau điều kiện FT và cả hai quốc gia đều là US, có **59.558 bản ghi**: 27 ở 2020, 81 ở 2021, 817 ở 2022, 3.752 ở 2023, 23.384 ở 2024 và 31.497 ở 2025. Theo năm, phần phát triển mô hình 2020–2024 có **28.061 dòng**, phần đánh giá cuối 2025 có **31.497 dòng**. Đây là kiểm tra cỡ mẫu bằng script đọc CSV riêng, chưa có mô hình được huấn luyện hoặc điểm số được đánh giá.

**Các cột đầu vào và lý do có sẵn ở thời điểm dự đoán:**

| Cột | Lý do sử dụng |
|---|---|
| `job_title` | Chức danh của vị trí đang được cân nhắc. |
| `experience_level` | Cấp kinh nghiệm của vị trí hoặc người lao động trong tình huống mô phỏng. |
| `work_mode` | Hình thức làm việc đã biết khi cân nhắc vị trí. |
| `company_size` | Quy mô công ty, với giả định người dùng biết thông tin này. Trường hợp không biết cần được xử lý như giá trị thiếu. |

**Các cột loại bỏ để tránh dùng nhầm đáp án, kèm lý do:**

- `salary_in_usd` là đích, không đưa vào đầu vào. `salary` là mức lương ở đồng tiền gốc, mang thông tin trực tiếp về đáp án. `salary_outlier_flag` được tạo từ lương nên cũng phải loại.
- Không dùng `salary_currency`: mô hình dùng thông tin công việc trước khi biết mức lương và không cần thông tin của bản ghi trả lương.
- Không dùng đồng thời `experience_level_label` với `experience_level`, hoặc `remote_ratio` với `work_mode`, vì các cặp mang cùng thông tin.
- Không dùng `role_family` và `isco_group_hint`: là ánh xạ gần đúng từ chức danh, không bổ sung phép đo độc lập về kỹ năng hay tác động AI.
- `employment_type`, `employee_residence`, `company_location` chỉ dùng lọc vì đã cố định trong phạm vi này.
- `work_year` chỉ dùng chia thời gian và báo kết quả, không đưa vào đầu vào của thiết kế cơ sở. Mô hình ước lượng từ bốn đặc điểm công việc; sự thay đổi mặt bằng lương qua năm là một giới hạn cần đánh giá.

**Cách chia huấn luyện/kiểm tra và lý do:**

- Giữ năm **2025** làm tập kiểm tra cuối. Không dùng điểm số, lỗi hoặc phân phối lương của tập này để đổi mô hình, tham số, ngưỡng lọc hay lựa chọn cột.
- Trong phần 2020–2024, dùng hai lượt kiểm tra chéo theo năm: **học 2020–2022, kiểm tra 2023**; **học 2020–2023, kiểm tra 2024**. Tất cả bản ghi cùng năm phải nằm về cùng phía của một lượt chia. Không dùng cách chia theo vị trí dòng nếu làm một năm xuất hiện ở cả hai phía.
- Chọn mô hình và tham số bằng MAE trung bình của hai lượt, báo riêng điểm và cỡ mẫu từng lượt vì số dòng khác nhau. Sau đó huấn luyện lại cấu hình đã chọn trên toàn bộ 2020–2024 và đánh giá năm 2025 một lần.
- Notebook đã có EDA toàn bộ dữ liệu, nên đây là đánh giá giữ lại một năm trong bộ dữ liệu lịch sử, không tuyên bố tập kiểm tra hoàn toàn chưa từng được xem. Từ giai đoạn chọn mô hình trở đi, không dùng kết quả 2025 để điều chỉnh thiết kế.

**Điều kiện đánh giá khác nhau giữa các lượt:** Kiểm tra CSV bằng script riêng ở lượt review trước cho các tỷ lệ sau, dưới cùng bộ lọc FT và cả hai quốc gia đều là US:

| Lượt đánh giá | Phần huấn luyện | Bản ghi có chức danh chưa gặp / tổng bản ghi đánh giá | Tỷ lệ |
|---|---|---:|---:|
| Validation 2023 | 2020–2022 | 410 / 3.752 | 10,93% |
| Validation 2024 | 2020–2023 | 10.105 / 23.384 | 43,21% |
| Test 2025 | 2020–2024 | 1.744 / 31.497 | 5,54% |

“Chưa gặp” nghĩa là nhãn `job_title` không xuất hiện trong phần huấn luyện **của đúng lượt đánh giá đó**, không có nghĩa nghề mới xuất hiện trên thị trường. Các tỷ lệ trên tính theo số bản ghi đánh giá, không phải số chức danh khác nhau. Điều kiện đánh giá giữa các lượt khác nhau; nếu điểm test 2025 tốt hơn CV thì chưa thể quy toàn bộ cải thiện cho việc học thêm dữ liệu hoặc thay đổi mặt bằng lương. Cần báo cỡ mẫu, tỷ lệ chức danh chưa gặp và MAE riêng cho nhóm đã gặp/chưa gặp ở từng lượt. Chưa huấn luyện mô hình nên chưa biết mức ảnh hưởng thực tế của khác biệt này.

**Cách đoán đơn giản làm mốc và ít nhất hai mô hình:**

1. **Mốc đơn giản:** `DummyRegressor` luôn dự đoán trung vị lương của phần huấn luyện tương ứng. Tính lại trung vị trong từng lượt chia, không dùng trung vị toàn bộ CSV.
2. **Ridge:** Hồi quy tuyến tính có điều chuẩn, làm mốc mô hình dễ diễn giải cho quan hệ giữa các đặc điểm và mức lương.
3. **Random Forest Regressor:** Cho phép quan hệ phi tuyến và tương tác giữa chức danh, kinh nghiệm, hình thức làm việc và quy mô công ty.

So sánh cả ba trên cùng các lượt chia. Việc chọn mô hình thắng dựa vào phần kiểm tra chéo 2023–2024, trước khi đánh giá 2025. Bảng cuối có thể báo điểm 2025 của cả ba cấu hình đã cố định để so sánh, nhưng không dùng bảng đó để chọn lại mô hình.

**Cách xử lý dữ liệu trong Pipeline, chọn tham số và kiểm tra chéo:**

- Đặt bước xử lý các cột đầu vào trong `ColumnTransformer` và `Pipeline` đi cùng mô hình. Điền giá trị thiếu bằng một nhãn riêng và one-hot encoding các biến phân loại. Cho phép gặp chức danh/nhãn mới ở tập đánh giá mà không phát sinh lỗi.
- Mọi bước có học từ dữ liệu, kể cả danh sách nhãn của encoder, phải chỉ được fit trên phần huấn luyện của từng lượt. Không encode hoặc chọn chức danh phổ biến từ toàn bộ CSV trước khi chia.
- Dùng tìm kiếm tham số với hai lượt chia theo năm đã nêu. Dự kiến thử mức điều chuẩn của Ridge và độ sâu cây/số dòng tối thiểu ở lá của Random Forest. Định trước lưới nhỏ và ngân sách chạy dựa trên phần phát triển, không mở rộng theo kết quả 2025.
- Cố định seed cho phần ngẫu nhiên và lưu cấu hình, phiên bản môi trường, số dòng mỗi lượt để tái lập. Dùng `min_ds-env` theo README chính.
- Giữ các mức lương hợp lệ, kể cả mức cao, trong thiết kế cơ sở. Không lọc tập kiểm tra theo `salary_outlier_flag` hoặc chọn ngưỡng lương từ toàn bộ dữ liệu. Nếu thử thiết kế khác thì phải chọn trên phần phát triển trước khi mở kết quả cuối.

**Thước đo kết quả và lý do chọn:**

- **MAE (USD)** là thước đo chính: mức sai lệch tuyệt đối trung bình, dễ liên hệ với sai số tham khảo lương.
- **RMSE (USD)** bổ sung để thấy tác động của các dự đoán sai lớn; báo **median absolute error** để đối chiếu sai số điển hình với MAE.
- Báo mức cải thiện MAE so với mốc trung vị: **100 × (MAE mốc − MAE mô hình) / MAE mốc**. Nếu âm, mô hình đang kém hơn mốc đơn giản.
- Vượt baseline chưa đủ để kết luận dự đoán hữu ích thực tế. Đọc mức cải thiện cùng MAE bằng USD và sai số từng nhóm; không chỉ dùng phần trăm cải thiện hoặc thứ hạng mô hình để gọi đây là công cụ định giá lương cá nhân.
- Không chỉ báo một điểm tổng hợp. Nêu số dòng, phân phối sai số và độ chênh giữa kiểm tra chéo với năm 2025. Nếu hai mô hình gần nhau thì không tự khẳng định chênh lệch nhỏ là có ý nghĩa thống kê.

**Cách xem lỗi theo nhóm và giải thích mô hình:**

- Báo cỡ mẫu, MAE và trung vị sai số có dấu theo cấp kinh nghiệm, hình thức làm việc, quy mô công ty và các chức danh đủ mẫu. Quy ước sai số có dấu = dự đoán − thực tế: âm là dự đoán thấp hơn lương ghi nhận.
- Tách các chức danh từng có và chưa có trong phần huấn luyện **ở từng lượt validation và test**, dựa trên nhãn đã thấy của đúng phần huấn luyện tương ứng. Báo số dòng, tỷ lệ, MAE của mô hình và baseline cho mỗi nhóm bên cạnh điểm tổng thể. Nhóm ít dòng phải ghi rõ, không xếp hạng độ tin cậy chỉ bằng vài bản ghi. Việc encoder xử lý được nhãn mới không đồng nghĩa mô hình đã học được đặc trưng riêng của chức danh đó.
- Chia các khoảng lương thấp/vừa/cao theo ngưỡng phân vị học từ phần huấn luyện cuối 2020–2024, rồi áp ngưỡng cố định để xem sai số năm 2025. Lương thật chỉ dùng phân tích lỗi sau dự đoán, không làm đầu vào.
- Trình bày một số ví dụ sai lớn và một số ví dụ điển hình theo quy tắc lựa chọn công khai. Không suy đoán nguyên nhân cá nhân từ một dòng thiếu thông tin.
- Giải thích mô hình được chọn bằng permutation importance trên các cột đầu vào gốc, thực hiện ở tập validation của phần phát triển trước khi đánh giá cuối. Nếu dùng hệ số Ridge để minh họa, nói rõ nhãn tham chiếu/cách mã hóa. Độ quan trọng hay hệ số không chứng minh đặc điểm đó gây thay đổi lương.

**Hai biểu đồ dự kiến và mỗi hình giúp trả lời điều gì:**

1. **Biểu đồ lương dự đoán so với lương thực tế năm 2025**, có đường bằng nhau và cách thể hiện mật độ nếu nhiều điểm chồng lấp. Hình giúp thấy khoảng lương mà mô hình dự đoán quá cao hoặc quá thấp. Có thể dùng thang log cho hình, nhưng các thước đo vẫn tính trên USD gốc.
2. **Biểu đồ MAE theo cấp kinh nghiệm và nhóm chức danh**, so mô hình đã chọn với mốc trung vị, kèm cỡ mẫu. Hình giúp xác định mô hình cải thiện ở nhóm nào và còn hạn chế ở nhóm nào.

Bảng kết quả đi kèm báo MAE/RMSE/median absolute error của cả ba cấu hình đã cố định, kết quả từng lượt kiểm tra chéo và năm 2025. Mỗi lượt có thêm số dòng, tỷ lệ và MAE riêng của nhóm chức danh đã gặp/chưa gặp, tính tương ứng với phần huấn luyện của lượt đó.

### Q2: Hạn chế, ảnh hưởng và hướng xử lý

| Hạn chế | Ảnh hưởng đến kết luận | Biện pháp hoặc giới hạn cần chấp nhận |
|---|---|---|
| **Chỉ có bốn đặc điểm đầu vào** | Hai người cùng chức danh, kinh nghiệm, hình thức làm việc và quy mô công ty vẫn có thể nhận lương rất khác nhau. | **Chấp nhận giới hạn thông tin:** dự đoán mức tham khảo cho nhóm công việc, không coi là mức lương chính xác của cá nhân. Mô hình phức tạp hơn không tự bổ sung được kỹ năng, địa phương hoặc các đặc điểm đang thiếu. Dự đoán điểm cũng chưa phải khoảng lương bảo đảm. |
| **Dữ liệu và mặt bằng lương thay đổi theo năm** | Mô hình tốt ở 2024 có thể kém ở 2025. Hai lượt kiểm tra chéo cũng có quy mô huấn luyện rất khác nhau. | Giữ cách chia theo năm, báo điểm và cỡ mẫu từng lượt, đối chiếu mức cải thiện hoặc suy giảm ở 2025. Không chỉ trình bày một MAE trung bình che lấp khác biệt. Thiết kế cơ sở không có biến xu hướng năm; kết quả 2025 không bảo đảm đúng cho 2026. |
| **Năm 2025 đã xuất hiện trong EDA, đồng thời Q1 sẽ phân tích năm này** | Không thể gọi đây là tập kiểm tra hoàn toàn chưa từng được xem; có nguy cơ vô tình điều chỉnh Q2 theo điều đã biết. | Khóa đầu vào, mô hình, cách chọn tham số, bộ lọc và thước đo trước khi xem lỗi dự đoán 2025; không điều chỉnh Q2 theo kết quả Q1 về lương 2025. **Chấp nhận đây là đánh giá trên dữ liệu lịch sử**, công khai việc đã xem EDA. |
| **Không có mã người lao động hoặc công ty** | Chia theo năm chưa bảo đảm hai phía gồm những đối tượng hoàn toàn khác nhau. | **Chấp nhận:** chưa xác nhận khả năng tổng quát sang người hoặc công ty mới. Không tự ghép những dòng cùng chức danh thành một người để “khắc phục”. |
| **Điểm tổng thể có thể che sai số ở nhóm hiếm hoặc lương cao** | MAE tốt chủ yếu ở nhóm phổ biến chưa bảo đảm hữu ích cho mọi nhóm; chức danh mới cũng thiếu thông tin để học. | Báo sai số theo kinh nghiệm, chức danh đã gặp/chưa gặp và khoảng lương, luôn kèm cỡ mẫu. Giữ cả MAE và RMSE; không xóa lương cao khỏi tập kiểm tra để làm điểm đẹp hơn. Quy mô M chiếm ưu thế nên cần ghi rõ cỡ mẫu và thận trọng khi nhận xét S/L. |
| **Tỷ lệ chức danh chưa gặp khác nhau giữa các lượt** | Điều kiện validation 2023, validation 2024 và test 2025 không tương đương; thay đổi điểm tổng thể có thể gắn với thay đổi thành phần nhóm đánh giá. | Báo cỡ mẫu, tỷ lệ và MAE đã gặp/chưa gặp ở từng lượt cho cả mô hình và baseline. Không coi điểm test tốt hơn CV là bằng chứng riêng rằng mô hình học tốt hơn; không dùng tỷ lệ chức danh chưa gặp để kết luận về sự xuất hiện nghề mới trên thị trường. |

**Giới hạn đại diện cần chấp nhận:** Đây là dữ liệu lương tự báo cáo, không phải bảng lương được xác minh hoặc dữ liệu tin tuyển dụng đại diện. Phạm vi FT tại Mỹ không bảo đảm kết quả áp dụng được cho các nước hoặc loại hình việc làm khác.

**Cách diễn giải khi mô hình chưa hữu ích:** Q2 vẫn có giá trị nếu mô hình không vượt baseline. Khi đó, kết luận rằng bốn thông tin đang có và các mô hình đã thử chưa giúp dự đoán tốt hơn cách tham khảo đơn giản trong thiết kế đánh giá này. Không suy rộng thành mọi mô hình đều không dự đoán được lương, và không tiếp tục điều chỉnh theo tập kiểm tra để buộc kết quả phải tốt hơn.

Các biện pháp trên là **đề xuất chưa chạy**, chưa thể nói chúng cải thiện kết quả.

### Phân biệt với các câu còn lại

- Q1 mô tả chênh lệch lương giữa các chức danh được chọn, kiểm tra độ nhạy với bộ lọc quy mô công ty và so sánh bổ sung theo chức danh tham chiếu. Q2 dự đoán mức lương chưa biết và đánh giá sai số trên một năm giữ lại.
- Q5 của An so Remote với On-site trong các nhóm tương đương; Q6 của An so tỷ trọng Entry-level qua các giai đoạn. Q2 không dùng mô hình để kết luận Remote làm tăng lương hoặc AI làm thay đổi lương.
- File task của Việt Hoàng hiện chưa có câu Q3/Q4 cụ thể. Cần trao đổi để tránh trùng Q1 về hướng chênh lệch nghề theo thời gian hoặc trùng Q2 về mục tiêu dự đoán lương. Chưa đánh dấu hoàn thành bước này.

### Phạm vi đã kiểm tra và phần chưa thực hiện

Đã đọc EDA, README trong `opening-question`, đề xuất của An và [nhận xét trên PR #11](https://github.com/DungLe939/P4DS-Final-Project/pull/11#issuecomment-6971233243). Các lượt trước đã chạy script đọc CSV riêng để kiểm tra cỡ mẫu theo bộ lọc, năm và nhóm so sánh, số dòng trước/sau lọc M và tỷ lệ bản ghi có chức danh chưa gặp trong phần huấn luyện tương ứng. Các bảng số liệu trong tài liệu lấy từ những kiểm tra này; lượt bổ sung tài liệu không chạy lại CSV. Ví dụ lương 180.000/150.000/120.000 USD chỉ là ví dụ giả định. Chưa tính chênh lệch lương Q1 trên CSV, chưa vẽ biểu đồ, huấn luyện mô hình hoặc đánh giá sai số Q2. Tài liệu này chưa xác nhận người phụ trách đã kiểm chứng hay nhóm đã chốt toàn bộ nội dung.

## Đủ điều kiện để nhóm chốt khi

- [ ] Hai câu có mục đích khác nhau và không lặp câu của thành viên khác.
- [x] Q1 có kế hoạch thực hiện D4 + D6; kết quả cần được kiểm chứng khi phân tích.
- [x] Q2 có kế hoạch ML: đầu vào, cách chia dữ liệu, hai mô hình + mốc đơn giản, Pipeline, kiểm tra chéo, thước đo, xem lỗi và giải thích.
- [x] Cả hai câu đều có người dùng kết quả, cột dữ liệu và kế hoạch ít nhất hai biểu đồ.
