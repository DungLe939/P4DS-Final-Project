# Ghi nhận sử dụng công cụ LLM

## 16/11/2026 — Đối chiếu và bổ sung phần thu thập dữ liệu

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Kiểm tra Mục 1 của `Final_Project.ipynb` theo năm tiêu chí
  Data collection của đề CSC17104 năm 2026, rồi bổ sung các nội dung còn thiếu.
- **Cách sử dụng:** Codex đối chiếu metadata công khai của Kaggle, README
  nguồn lương gốc và trang giấy phép Creative Commons; trực tiếp chỉnh sửa
  phần Markdown về nguồn dữ liệu, ngày phát hành, cách thu thập, hạn chế,
  giấy phép và động lực lựa chọn. Phần động lực được diễn đạt lại từ mục tiêu
  đã có trong notebook, kèm đối tượng có thể tham khảo kết quả.
- **Điểm đã xác minh:** Phiên bản 1 của Kaggle có ghi chú `Initial release`
  và thời điểm tạo `2026-08-17T07:39:50.023Z`; nguồn gốc mô tả khảo sát
  ẩn danh, tự báo cáo. Phân biệt giai đoạn khảo sát 2021–2025 theo README
  với các năm lương 2020–2025 trong CSV và mô tả trên Kaggle.
- **Phạm vi thay đổi:** Chỉ nội dung Markdown của Mục 1; không thay đổi
  dữ liệu, code, output hoặc kết luận phân tích trong lần bổ sung này.
- **Nguồn đối chiếu:**
  [Kaggle metadata](https://www.kaggle.com/api/v1/datasets/view/debayank2024/ai-impact-on-jobs-and-salaries-2020-2026),
  [README nguồn lương](https://github.com/foorilla/ai-jobs-net-salaries#readme),
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
  [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

## 17/11/2026 — Sắp xếp bố cục khám phá dữ liệu theo đề bài

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Tổ chức phần khám phá dữ liệu theo năm khía cạnh trong đề,
  tách từng nội dung kiểm tra thành heading để người đọc dễ theo dõi.
- **Cách sử dụng:** Codex tổ chức Mục 2 thành Tổng quan, Cột số,
  Cột phân loại, Dữ liệu thiếu, Quan hệ giữa các biến và Tổng kết;
  thêm mục lục nội bộ, đánh số lại heading và cập nhật tham chiếu.
  Tách kiểm tra dòng trùng/dòng trống, gom thống kê thiếu của toàn bộ
  cột vào một bảng và thêm bảng chéo xác nhận quy luật thiếu ISCO.
- **Phạm vi thay đổi:** Bố cục và lời dẫn của Mục 2, cùng code thống kê
  được tách/gom cho phù hợp; giữ nguyên dữ liệu gốc và các phép phân tích
  lương, ngoại lệ, tương quan đã có. Phần tổng kết được tách thành các cell
  theo heading, giữ nội dung hiện có.
- **Kiểm tra:** Chạy tuần tự toàn bộ 41 cell code có nội dung trong phiên
  IPython mới bằng `min_ds-env`, không có lỗi; xác nhận thứ tự và số heading,
  40.540 dòng thiếu ISCO trùng hoàn toàn với nhóm nghề chưa phân loại.

## 17/11/2026 — Dùng tiếng Anh và tên cột trên biểu đồ

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Dùng tiếng Anh hoặc tên cột gốc cho tên hiển thị trên đồ thị.
- **Cách sử dụng:** Codex đổi tiêu đề, tên trục và chú giải trong tám cell
  vẽ biểu đồ, ưu tiên tên cột như `salary_in_usd`, `work_year`,
  `remote_ratio` và `work_mode`. Giữ chú thích code bằng tiếng Việt.
- **Phạm vi thay đổi:** Chuỗi hiển thị và output của các cell biểu đồ,
  giữ nguyên phép tính và nội dung Markdown.
- **Kiểm tra:** Chạy lại toàn bộ 40 cell code trong `min_ds-env`, không có
  lỗi, cập nhật 17 hình trong notebook. Đối chiếu kết quả số và kiểm tra
  trực quan biểu đồ trung vị theo nhóm cùng ma trận tương quan.

## 17/11/2026 — Chuẩn hóa định dạng code theo PEP 8

- **Công cụ:** ChatGPT / Codex, Black 26.10.0.
- **Yêu cầu:** Code trong notebook tuân theo phong cách PEP 8.
- **Cách sử dụng:** Codex định dạng 38 cell code với giới hạn dòng 79
  ký tự, xuống dòng chú thích dài ở mức 72 ký tự, chuẩn hóa khoảng trắng
  và dòng trống, gom các lệnh import ở đầu notebook theo nhóm thư viện
  chuẩn và thư viện bên thứ ba. Giữ comment tiếng Việt và nhãn đồ thị
  tiếng Anh hoặc tên cột gốc.
- **Phạm vi thay đổi:** Định dạng code và vị trí import, giữ nguyên phép
  tính, nội dung Markdown, số thứ tự thực thi và output.
- **Kiểm tra:** Kiểm tra định dạng Black ổn định khi chạy lại, mọi dòng
  code không vượt 79 ký tự, tập import không đổi và cây cú pháp của các
  phép xử lý trước/sau tương đương. Không chạy lại phân tích vì không
  thay đổi logic hoặc dữ liệu.

## 17/11/2026 — Viết chú thích cụ thể theo từng bước xử lý

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Chú thích code cụ thể hơn theo mẫu người dùng cung cấp.
- **Cách sử dụng:** Codex rà soát cả 40 cell code có nội dung, viết lại
  thành 160 khối chú thích tiếng Việt gắn với các bước xử lý. Chú thích
  giải thích điều kiện lọc, mẫu số khi tính tỷ lệ, cách đếm Boolean,
  tham số quan trọng và vai trò của kết quả trung gian, bao gồm cả
  các bước tìm và tải tệp trong ZIP.
- **Phạm vi thay đổi:** Chú thích và khoảng trắng, giữ nguyên logic,
  tên biến, nhãn biểu đồ, Markdown, số thứ tự thực thi và output.
- **Kiểm tra:** Đối chiếu cây cú pháp trước/sau của toàn bộ cell code,
  kiểm tra định dạng Black ổn định với giới hạn dòng 79 ký tự.
  Không chạy lại phân tích vì các lệnh xử lý không thay đổi.

## 17/11/2026 — Điều chỉnh cách xuống dòng chú thích

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Giữ chú thích ngắn trên một dòng, tránh dòng cuối chỉ có vài từ.
- **Cách sử dụng:** Codex gộp và phân bố lại 141 khối chú thích trong 39 cell,
  ưu tiên độ dài dễ đọc theo yêu cầu người dùng thay vì ép comment ở 72 ký tự.
  Phần lệnh Python vẫn giữ định dạng trước đó.
- **Kiểm tra:** Đối chiếu cây cú pháp để xác nhận logic không đổi,
  giữ nguyên Markdown, số thứ tự thực thi và output.

## 17/11/2026 — Bổ sung chú thích để thành viên nhóm đọc tiếp

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Comment code để các thành viên khác dễ hiểu mục đích và cách xử lý.
- **Cách sử dụng:** Bổ sung chú thích tiếng Việt về mục tiêu của 40 cell code
  có nội dung và giải thích thêm các bước như tính tỷ lệ bằng mask Boolean,
  đối chiếu mã–nhãn, ngưỡng IQR, chuẩn hóa chức danh và tương quan hạng.
- **Kiểm tra:** Đối chiếu cây cú pháp Python trước/sau của toàn bộ cell code
  (bỏ dòng magic Jupyter khi phân tích cú pháp); logic không đổi. Giữ nguyên
  Markdown, metadata, số thứ tự thực thi và output; không chạy lại phân tích.

## 17/11/2026 — Giải thích phạm vi biểu đồ phân phối lương

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Thêm câu trình bày phạm vi phân phối lương và hướng phân tích sâu.
- **Cách sử dụng:** Bổ sung ghi chú sau hai biểu đồ lương USD, phân biệt
  `salary_in_usd` với `salary` theo tiền tệ và dẫn sang phân tích theo quốc gia.
- **Kiểm tra:** Chỉ thay đổi một cell Markdown; code và output giữ nguyên.

## 17/11/2026 — Đối chiếu nguồn để xác minh ngưỡng lương

- **Công cụ:** ChatGPT / Codex, Kaggle API và CSV GitHub công khai.
- **Yêu cầu:** Kiểm tra tác giả có lọc/cắt lương tại 15.000 và 800.000 USD không.
- **Nguồn:** [Notebook quy trình Kaggle](https://www.kaggle.com/code/debayank2024/ai-impact-on-jobs-salaries-open-data-pipeline),
  [CSV gốc](https://github.com/foorilla/ai-jobs-net-salaries/blob/main/salaries.csv) và README của kho nguồn.
- **Cách sử dụng:** Đọc notebook tác giả phiên bản 2; đối chiếu CSV dự án
  với CSV Kaggle hiện tại và đa tập bản ghi trên 11 cột nguồn sau bỏ trùng.
- **Kết quả:** CSV GitHub có 151.445 dòng, sau bỏ trùng/thiếu lương còn
  71.913 dòng, khớp toàn bộ 11 cột nguồn với dữ liệu dự án; CSV Kaggle hiện
  tại cũng khớp CSV dự án. Hai mốc min/max cùng số lượng 4/3 có sẵn trong
  CSV GitHub. Không có bước lọc/clip theo hai ngưỡng trong notebook Kaggle.
  Chưa xác nhận quy tắc kiểm duyệt ở giai đoạn khảo sát trước khi xuất CSV.
- **Phạm vi thay đổi:** Cập nhật nhận xét tại Mục 2.2.4 và tổng kết 2.6.2;
  giữ nguyên code, output và dữ liệu của dự án.

## 17/11/2026 — Rà soát mã thay thế dữ liệu thiếu theo mẫu

- **Công cụ:** ChatGPT / Codex, pandas.
- **Yêu cầu:** Bổ sung code tìm các giá trị có thể là mã thay thế, kể cả
  số lặp dài như 9999999, thay vì chỉ đề cập 999 hoặc -1.
- **Cách sử dụng:** Thêm cell sàng lọc mã âm thường gặp, số nguyên gồm
  ít nhất ba chữ số giống nhau (kể cả dấu âm) và một số ký hiệu thiếu
  dạng chữ. Kết quả ghi tên cột, giá trị, lý do, số bản ghi và chỉ số
  dòng mẫu; giữ nguyên df, không tự chuyển ứng viên thành NaN.
- **Kiểm tra:** Dùng dữ liệu giả để kiểm tra 999, 9999999, -9999999,
  số lặp khác, dạng float, chuỗi thiếu và bỏ qua cờ Boolean; xác nhận
  DataFrame không đổi. Chạy trên dữ liệu thật tìm được 9 cặp cột–giá trị
  khớp mẫu; chưa kết luận đây là mã thiếu. Giữ nguyên các cell khác.

## 17/11/2026 — Làm rõ mục đích kiểm tra phân nhóm nghề

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Viết lại phần giới thiệu kiểm tra chức danh và nhóm nghề
  để làm rõ mục đích.
- **Cách sử dụng:** Giải thích việc đánh giá độ bao phủ, tính nhất quán
  của `role_family` và biến thể cách ghi `job_title`, phục vụ lựa chọn
  cột phân tích; ghi rõ chưa sửa nhóm nghề hay gộp chức danh.
- **Kiểm tra:** Chỉ một cell Markdown thay đổi; code và output giữ nguyên.

## 17/11/2026 — Lập task đề xuất sáu câu hỏi theo đề PDF mới

- **Công cụ:** ChatGPT / Codex, pypdf và công cụ render PDF.
- **Yêu cầu:** Tạo task cho Dũng, Việt Hoàng mỗi người một câu non-ML,
  một câu ML; Bảo An hai câu non-ML, dựa trên đề PDF.
- **Cách sử dụng:** Đọc và đối chiếu trực quan trang 2–5 của
  `CSC17104_2026_Final_Project.pdf`. Tạo ba file task và một README chung
  trong `documents/opening-question/`, gồm yêu cầu đề, gợi ý chia tiêu chí
  D1–D6, checklist ML và mẫu để thành viên tự đề xuất câu hỏi.
- **Giới hạn:** Đây là tài liệu phân công và diễn giải yêu cầu; chưa viết
  thay sáu câu hỏi, phân tích, kết quả hoặc reflection của các thành viên.
- **Kiểm tra:** Đúng sáu câu và chủ sở hữu, mỗi người hai câu; phân biệt
  đề yêu cầu ít nhất một câu ML với kế hoạch hai câu ML của nhóm; liên kết
  nội bộ hợp lệ, tên và MSSV khớp thông tin nhóm. Không sửa notebook.

## 18/11/2026 — Giải thích, đối chiếu và review đề xuất Q5–Q6

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu (tóm tắt):** Review hai đề xuất của Bảo An trên nhánh
  `An/q5-q6`, giải thích giá trị phân tích và các điểm cần lưu ý;
  soạn nháp comment PR để người dùng đọc trước.
- **Cách sử dụng:** Đọc đề xuất có sẵn, đối chiếu với hướng dẫn chung và
  dữ liệu CSV. Giải thích giới hạn của so sánh lương theo nhóm, phạm vi
  quốc gia/năm sau lọc và sự khác nhau giữa tỷ trọng bản ghi lương với
  cơ hội tuyển dụng; góp ý cách diễn đạt phép kiểm tra khi bỏ năm 2023.
- **Kiểm tra thực tế:** AI viết và chạy script riêng qua terminal để
  kiểm tra trung vị lương, số bản ghi theo năm, cỡ mẫu các nhóm Remote/
  On-site và các chức danh. Script không được đưa vào code nộp của đồ án.
- **Phạm vi tác động:** Không sửa notebook, dữ liệu hoặc đề xuất của An
  trong lượt review. Có tạo bản nháp comment trong hội thoại; chưa đăng
  comment lên GitHub. Thành viên cần tự kiểm chứng trước khi sử dụng.