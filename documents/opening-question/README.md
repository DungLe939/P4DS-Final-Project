# Đề xuất câu hỏi cho Mục 3

> [!NOTE]
> **Ghi chú ánh xạ mã câu hỏi:** Các tài liệu trong thư mục `documents/opening-question/` ghi lại kế hoạch ban đầu theo mã cũ (`Q1–Q6`). Khi tổng hợp vào chuỗi notebook chính thức trong `notebooks/`, các câu hỏi được đánh số lại theo thứ tự trình bày **Câu 1 – Câu 6** như sau:
>
> | Mã ban đầu | Phụ trách | Mã chính thức | Notebook triển khai |
> | :---: | :--- | :---: | :--- |
> | `Q5` | Nguyễn Ngọc Bảo An | **Câu 1** | [`02a_analysis_workmode_experience.ipynb`](../../notebooks/02a_analysis_workmode_experience.ipynb#cau-hoi-1) |
> | `Q6` | Nguyễn Ngọc Bảo An | **Câu 2** | [`02a_analysis_workmode_experience.ipynb`](../../notebooks/02a_analysis_workmode_experience.ipynb#cau-hoi-2) |
> | `Q1` | Lê Tấn Dũng | **Câu 3** | [`02b_analysis_salary_gaps.ipynb`](../../notebooks/02b_analysis_salary_gaps.ipynb#cau-hoi-3) |
> | `Q3` | Võ Nguyễn Việt Hoàng | **Câu 4** | [`02b_analysis_salary_gaps.ipynb`](../../notebooks/02b_analysis_salary_gaps.ipynb#cau-hoi-4) |
> | `Q4` | Võ Nguyễn Việt Hoàng | **Câu 5** | [`03a_ml_workmode_prediction.ipynb`](../../notebooks/03a_ml_workmode_prediction.ipynb#cau-hoi-5) |
> | `Q2` | Lê Tấn Dũng | **Câu 6** | [`03b_ml_salary_prediction.ipynb`](../../notebooks/03b_ml_salary_prediction.ipynb#cau-hoi-6) |

Mỗi thành viên tự đề xuất hai câu hỏi, sau đó nhóm họp để chốt trước khi code phần phân tích.

## Phân công

| Thành viên | Câu hỏi | Loại | File task |
|---|---|---|---|
| Lê Tấn Dũng | Q1, Q2 | 1 non-ML + 1 ML | [Task Dũng](task_dung.md) |
| Võ Nguyễn Việt Hoàng | Q3, Q4 | 1 non-ML + 1 ML | [Task Việt Hoàng](task_viet_hoang.md) |
| Nguyễn Ngọc Bảo An | Q5, Q6 | 2 non-ML | [Task Bảo An](task_bao_an.md) |

**Căn cứ:** [Đề PDF](../materials/CSC17104_2026_Final_Project.pdf), Mục 3.3–3.4, trang 2–4. Đề yêu cầu **6 câu hỏi, mỗi người sở hữu 2 câu, ít nhất 1 câu ML**. Việc làm **2 câu ML** là kế hoạch riêng của nhóm.

## Mỗi câu hỏi cần có gì?

- **Câu hỏi rõ ràng:** Xét đối tượng nào, giai đoạn nào, so sánh hoặc dự đoán điều gì?
- **Lý do:** Ai quan tâm đến kết quả? Kết quả giúp họ quyết định việc gì?
- **Căn cứ từ EDA:** Nêu quan sát dẫn đến câu hỏi, không chỉ lặp lại biểu đồ đã có.
- **Dữ liệu đủ để trả lời:** Ghi các cột cần dùng, phạm vi lọc và các nhóm có ít bản ghi.
- **Cách làm dự kiến:** Nêu các bước xử lý, phương pháp và ít nhất hai biểu đồ sẽ dùng khi phân tích.
- **Giới hạn:** Điều gì dữ liệu chưa cho phép kết luận?

Một câu chỉ cần `groupby`, `value_counts` hoặc `describe` rồi vẽ một hình là chưa đủ sâu. Hai câu khác nhau cần trả lời hai vấn đề khác nhau, không chỉ đổi biểu đồ hoặc mô hình.

## Câu non-ML: chọn ít nhất hai tiêu chí

Non-ML là câu trả lời bằng xử lý dữ liệu, thống kê và biểu đồ, không dùng mô hình học máy để dự đoán.

| Mã | Cần làm | Bằng chứng khi phân tích |
|---|---|---|
| D1 | Ghép thêm bảng hoặc nguồn dữ liệu | Báo số dòng trước/sau ghép và khóa không khớp. |
| D2 | Đổi dạng bảng hoặc phân tích thời gian | Dùng pivot/melt, so sánh các kỳ, độ trễ hoặc cửa sổ thời gian có mục đích. |
| D3 | Tạo biến mới có ý nghĩa | Giải thích công thức và vì sao biến giúp trả lời câu hỏi. Chỉ đổi tên mã thành nhãn chưa đủ. |
| D4 | Xét thêm yếu tố có thể làm lệch so sánh | Kiểm tra khác biệt còn tồn tại khi so trong cùng cấp kinh nghiệm, quốc gia hoặc nhóm phù hợp. |
| D5 | Đánh giá mức độ chắc chắn hoặc độ lớn chênh lệch | Dùng khoảng tin cậy, kiểm định hoặc thước đo độ lớn khác biệt; không chỉ so hai số trung bình. |
| D6 | Thử một lựa chọn hợp lý khác | Đổi cách xử lý ngoại lệ, khoảng năm hoặc quy tắc lọc, rồi xem kết luận có đổi không. |

Đề yêu cầu các câu non-ML của nhóm bao phủ **ít nhất 4/6 tiêu chí khác nhau**, không phải mỗi người làm đủ sáu.

**Gợi ý chia tiêu chí nội bộ** để dễ kiểm tra độ bao phủ:

| Câu | Người làm | Tiêu chí gợi ý |
|---|---|---|
| Q1 | Dũng | D4 + D6 |
| Q3 | Việt Hoàng | D2 + D3 |
| Q5 | Bảo An | D4 + D5 |
| Q6 | Bảo An | D2 + D6 |

Cách chia trên bao phủ **5 tiêu chí D2–D6**. Có thể đổi tiêu chí nếu câu hỏi phù hợp hơn, nhưng phải kiểm tra lại yêu cầu toàn nhóm. Đây là cách chia việc, không phải yêu cầu riêng của giảng viên.

## Câu ML: cần lên kế hoạch đủ các bước

ML là dùng dữ liệu đã biết để học cách dự đoán một kết quả chưa biết. Mô hình phải phục vụ câu hỏi thực tế.

- [ ] Nêu người dùng, kết quả cần dự đoán và thời điểm dự đoán.
- [ ] Chỉ dùng thông tin có sẵn tại thời điểm đó. Liệt kê các cột loại bỏ để tránh dùng nhầm thông tin của đáp án.
- [ ] Chọn cách chia dữ liệu phù hợp: theo thời gian nếu dự đoán cho tương lai; theo đối tượng nếu một đối tượng xuất hiện nhiều lần. Giải thích lựa chọn.
- [ ] So sánh **ít nhất hai mô hình và một cách đoán đơn giản** làm mốc, chẳng hạn luôn đoán trung bình.
- [ ] Đặt các bước xử lý dữ liệu trong `scikit-learn Pipeline`, chỉ học cách xử lý từ phần dữ liệu huấn luyện.
- [ ] Chọn tham số bằng cross-validation trên dữ liệu huấn luyện; chỉ đánh giá tập kiểm tra cuối cùng một lần.
- [ ] Chọn thước đo và giải thích vì sao phù hợp; không chỉ báo một điểm số.
- [ ] Xem mô hình hay sai ở nhóm nào, khoảng giá trị nào và một vài dòng ví dụ.
- [ ] Giải thích mô hình dựa vào thông tin nào, rồi trả lời câu hỏi ban đầu.

Ví dụ về dùng nhầm đáp án: nếu dự đoán `salary_in_usd`, không đưa `salary` hoặc `salary_outlier_flag` vào đầu vào. Các cột khác cũng phải xét theo thời điểm dự đoán. Dataset không có mã nhân viên, nên không tự coi mọi người cùng `job_title` là một đối tượng.

## Lưu ý từ dữ liệu hiện tại

- Dùng `salary_in_usd` khi so sánh lương; `salary` có nhiều đơn vị tiền tệ.
- CSV chỉ có năm **2020–2025**; hai năm đầu ít bản ghi. Mốc 30 bản ghi chỉ là nhắc nhở, không bảo đảm kết quả đáng tin.
- Mẫu tập trung ở Mỹ, công ty quy mô M và việc toàn thời gian; cần lưu ý khi so sánh các nhóm.
- `role_family` và `isco_group_hint` do tác giả gán gần đúng; hơn một nửa mẫu thuộc nhóm chưa phân loại.
- CSV hiện tại **không có điểm đo mức ảnh hưởng của AI**. Không đặt câu đòi chứng minh AI làm tăng/giảm lương chỉ từ bảng này.

## Sau khi chốt câu hỏi

Theo Mục 3.4 của đề, mỗi câu cần: mô tả cách làm bằng Markdown trước code; báo số dòng sau mỗi bước lọc/ghép/xóa; có **ít nhất hai biểu đồ** ghi rõ tiêu đề, trục, đơn vị và chú giải khi cần; kết luận bằng số cụ thể, ý nghĩa và giới hạn.

Nhóm cập nhật đủ **6 câu** và chủ sở hữu trong Mục 3 của notebook và README chính. Khung notebook hiện còn ba chỗ trống nên cần mở rộng khi chốt, không dùng yêu cầu cũ “ít nhất ba câu”.

Theo Mục 5–6, mỗi người trình bày hai câu của mình, hiểu cả phần của bạn khác và ghi việc dùng LLM vào `LLM_USAGE.md`. Thành viên tự xây dựng câu hỏi, phân tích, câu trả lời và reflection; LLM chỉ hỗ trợ giải thích theo quy định của đề.
