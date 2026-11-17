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

## 16/11/2026 — Rút gọn cách trình bày Mục 1

- **Yêu cầu:** Viết ngắn theo đúng năm ý Subject, Source, License,
  Collection method, Motivation; dùng cách xưng “nhóm em”.
- **Cách sử dụng:** Codex bỏ bảng thông tin và các đoạn giải thích dư,
  sắp xếp lại năm tiểu mục theo thứ tự của đề. Giữ thông tin nguồn đã
  xác minh, không thay đổi code hoặc output.

## 17/11/2026 — Hoàn thiện phần tổng quan dữ liệu

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Bổ sung kiểm tra dòng trống, làm rõ quyết định giữ/bỏ cột
  và khôi phục lệnh đọc CSV để notebook có thể chạy từ đầu.
- **Cách sử dụng:** Codex bổ sung `df = pd.read_csv(data_path)`, kiểm tra
  dòng thiếu toàn bộ giá trị bằng `df.isna().all(axis=1)`, cập nhật
  nhận xét về dòng trống/trùng lặp và quyết định chọn cột cho từng phân tích.
- **Kiểm tra:** Chạy tuần tự toàn bộ 39 cell code có nội dung trong phiên
  IPython mới bằng môi trường `min_ds-env`; không có lỗi. Xác nhận dữ liệu
  có 71.913 dòng, 17 cột, 0 dòng trống hoàn toàn và 0 dòng trùng hoàn toàn.
- **Phạm vi thay đổi:** Phần đọc dữ liệu và tổng quan trong Mục 2;
  không thay đổi tệp CSV hoặc phương pháp phân tích ở các mục sau.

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

## 17/11/2026 — Sắp xếp Mục 2.2 theo sáu nội dung kiểm tra cột số

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Sửa Mục 2.2 theo sáu heading do người dùng chỉ định.
- **Cách sử dụng:** Codex chuyển bảng, biểu đồ và nhận xét về đúng mục:
  xác định cột số, hình dạng phân phối, xu hướng trung tâm và độ phân tán,
  tính hợp lý của min/max, ngoại lệ và quyết định xử lý, giá trị không hợp lệ
  và giá trị thay thế. Viết lại lời dẫn, bổ sung diễn giải IQR và lưu ý không
  tự coi các con số như `999` hoặc `-1` là ký hiệu thiếu khi nguồn chưa quy định.
- **Phạm vi thay đổi:** Bố cục và Markdown trong Mục 2.2, giữ nguyên code
  và các kết quả phân tích, cập nhật số thứ tự thực thi sau khi chuyển cell.
- **Kiểm tra:** Chạy toàn bộ 41 cell code có nội dung trong phiên IPython mới
  bằng `min_ds-env`, không có lỗi. Xác nhận đủ sáu heading, cấu trúc notebook
  hợp lệ, số ngoại lệ và các kết quả kiểm tra phạm vi không thay đổi.

## 17/11/2026 — Bỏ thống kê trùng hồ sơ ngoài lương

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Bỏ thống kê các dòng cùng hồ sơ khi bỏ qua thông tin lương.
- **Cách sử dụng:** Codex xóa phần mô tả, code và output của thống kê này,
  xóa các nhận xét và tỷ lệ liên quan trong tổng kết, cập nhật tổng kết
  từ bốn xuống ba quan sát và bỏ tham chiếu trong kế hoạch tiền xử lý.
- **Phạm vi thay đổi:** Giữ nguyên kiểm tra trùng hoàn toàn trên 17 cột,
  kiểm tra dòng trống và các phân tích khác.

- **Kiểm tra:** Chạy toàn bộ 40 cell code có nội dung trong phiên IPython mới
  bằng `min_ds-env`, không có lỗi. Xác nhận không còn biến hoặc nhận xét
  của thống kê đã bỏ và cấu trúc notebook hợp lệ.

## 17/11/2026 — Làm rõ chú thích tiếng Việt trong code

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Dùng chú thích tiếng Việt để code trong notebook dễ đọc hơn.
- **Cách sử dụng:** Codex chỉnh chú thích trong 29 cell code, thay các cách
  viết pha tiếng Anh và thêm 37 giải thích ngắn cho các bước xử lý như
  chọn dữ liệu, tính tỷ giá ngầm, xác định ngoại lệ IQR, đối chiếu mã–nhãn,
  chuẩn hóa bảng chéo và đánh dấu nhóm ít mẫu trên biểu đồ.
- **Phạm vi thay đổi:** Chỉ chú thích code, giữ nguyên tên biến, lệnh xử lý,
  nội dung Markdown, số thứ tự thực thi và output.
- **Kiểm tra:** Đối chiếu cây cú pháp Python trước và sau chỉnh sửa để xác
  nhận logic không đổi, đồng thời xác nhận Markdown và output được giữ nguyên.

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

## 17/11/2026 — Lược bỏ chú thích cho lệnh cơ bản

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Không chú thích các lệnh cơ bản có thể hiểu ngay khi đọc code.
- **Cách sử dụng:** Codex bỏ 103 khối chú thích diễn giải lại lệnh,
  giữ 57 khối giải thích lý do xử lý, điều kiện đặc biệt, mẫu số,
  quy ước thống kê và cách đối chiếu kết quả.
- **Kiểm tra:** Cây cú pháp, Markdown, số thứ tự thực thi và output
  trước/sau không thay đổi.

## 17/11/2026 — Rút gọn chú thích

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Chú thích ngắn gọn, súc tích và dễ hiểu.
- **Cách sử dụng:** Rút gọn 57 chú thích, mỗi chú thích tập trung vào một ý
  và nằm trên một dòng không quá 79 ký tự.
- **Kiểm tra:** Logic, Markdown, số thứ tự thực thi và output không đổi.

## 17/11/2026 — Bổ sung chú thích để thành viên nhóm đọc tiếp

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Comment code để các thành viên khác dễ hiểu mục đích và cách xử lý.
- **Cách sử dụng:** Bổ sung chú thích tiếng Việt về mục tiêu của 40 cell code
  có nội dung và giải thích thêm các bước như tính tỷ lệ bằng mask Boolean,
  đối chiếu mã–nhãn, ngưỡng IQR, chuẩn hóa chức danh và tương quan hạng.
- **Kiểm tra:** Đối chiếu cây cú pháp Python trước/sau của toàn bộ cell code
  (bỏ dòng magic Jupyter khi phân tích cú pháp); logic không đổi. Giữ nguyên
  Markdown, metadata, số thứ tự thực thi và output; không chạy lại phân tích.

## 17/11/2026 — Bỏ biểu đồ phân phối lương gốc của nhóm USD

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Bỏ biểu đồ lương gốc chỉ lấy nhóm có tiền tệ USD.
- **Cách sử dụng:** Xóa cell vẽ biểu đồ cùng output và đoạn mô tả đi kèm;
  giữ hai biểu đồ lương USD toàn mẫu trên thang tuyến tính và log10.
- **Kiểm tra:** Notebook đọc lại được; mọi cell còn lại giữ nguyên.
  Không chạy lại phân tích vì chỉ xóa một biểu đồ độc lập.

## 17/11/2026 — Giải thích phạm vi biểu đồ phân phối lương

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Thêm câu trình bày phạm vi phân phối lương và hướng phân tích sâu.
- **Cách sử dụng:** Bổ sung ghi chú sau hai biểu đồ lương USD, phân biệt
  `salary_in_usd` với `salary` theo tiền tệ và dẫn sang phân tích theo quốc gia.
- **Kiểm tra:** Chỉ thay đổi một cell Markdown; code và output giữ nguyên.

## 17/11/2026 — Đổi nhãn biểu đồ hình thức làm việc

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Thay nhãn 0, 50, 100 bằng tên hình thức làm việc dễ hiểu.
- **Cách sử dụng:** Ánh xạ nhãn thành On-site, Hybrid, Remote; sửa tiêu đề
  và tên trục, chạy lại riêng biểu đồ để cập nhật output trong notebook.
- **Kiểm tra:** Nhãn đúng thứ tự, số lượng từng nhóm không đổi;
  các cell khác giữ nguyên.

## 17/11/2026 — Chuyển bảng tỷ lệ mẫu sang biểu đồ tròn

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Thay bảng phân phối năm và tỷ lệ làm từ xa bằng biểu đồ tròn.
- **Cách sử dụng:** Vẽ hai biểu đồ tròn với chú giải số lượng và tỷ lệ;
  dùng nhãn On-site, Hybrid, Remote cho hình thức làm việc, cập nhật output
  và phần mô tả tương ứng trong notebook.
- **Kiểm tra:** Tổng số lượng khớp số dòng dữ liệu, tỷ lệ mỗi biểu đồ cộng
  thành 100%; kiểm tra hình xuất ra để bảo đảm chú giải đọc được.

## 17/11/2026 — Tách bảng thống kê để thêm nhận xét Markdown

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Tách bảng thống kê lương USD để viết nhận xét ngay bên dưới.
- **Cách sử dụng:** Chia cell chứa hai bảng thành hai cell code, chuyển
  output tương ứng và chèn một cell Markdown trống giữa hai bảng.
- **Kiểm tra:** Cây cú pháp các lệnh trước/sau tương đương; giữ nguyên
  hai bảng kết quả và các cell khác, không chạy lại phân tích.

## 17/11/2026 — Rút gọn thống kê lương gốc theo tiền tệ

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Giữ bảng thống kê ngắn, bỏ bảng chi tiết trùng thông tin
  và thêm nhận xét về lương gốc theo tiền tệ.
- **Cách sử dụng:** Thay cell `raw_salary_summary` cùng output bằng cell
  Markdown nhận xét; bỏ các câu nhận xét về skew/kurtosis theo tiền tệ
  không còn tương ứng với bảng được giữ lại.
- **Kiểm tra:** Bảng `salary_by_currency` và các cell không liên quan giữ
  nguyên; không còn tham chiếu `raw_salary_summary`; notebook đọc lại được.

## 17/11/2026 — Bỏ bảng thống kê lương gốc theo tiền tệ

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Bỏ luôn bảng `salary_by_currency`.
- **Cách sử dụng:** Xóa cell code cùng output và nhận xét đi kèm;
  sửa lời dẫn để tập trung thống kê `salary_in_usd`, giải thích vì sao
  không tính thống kê chung cho `salary` có nhiều loại tiền tệ.
- **Kiểm tra:** Không còn tham chiếu `salary_by_currency`; chỉ các cell
  liên quan thay đổi; notebook đọc lại được, không chạy lại phân tích.

## 17/11/2026 — Viết rõ nhận xét về trung tâm và độ phân tán

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Sửa phần nhận xét về xu hướng trung tâm và độ phân tán.
- **Cách sử dụng:** Tách nhận xét thành hai ý, giải thích trung vị, Q1,
  Q3, IQR, độ lệch chuẩn và lý do ưu tiên trung vị/IQR với lương lệch phải.
- **Kiểm tra:** Chỉ một cell Markdown thay đổi; code và output giữ nguyên.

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

## 17/11/2026 — Thêm boxplot lương theo cấp kinh nghiệm

- **Công cụ:** ChatGPT / Codex, Matplotlib.
- **Yêu cầu:** Thêm boxplot ở phần so sánh ngưỡng ngoại lệ theo kinh nghiệm.
- **Cách sử dụng:** Chèn cell boxplot sau bảng IQR từng nhóm; giữ đủ
  bốn cấp EN/MI/SE/EX, hiển thị cỡ mẫu, điểm ngoại lệ theo nhóm và đường
  ngưỡng trên toàn mẫu; thêm Markdown giải thích cách đọc.
- **Kiểm tra:** Chạy riêng cell mới với CSV dự án, số điểm ngoài râu
  là 1.869, khớp tổng ngoại lệ theo IQR từng nhóm; tổng cỡ mẫu khớp số
  dòng CSV. Kiểm tra hình xuất ra; các cell có sẵn giữ nguyên.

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

## 17/11/2026 — Hoàn tác rà soát mã thay thế theo mẫu

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Hoàn tác phần rà soát giá trị thay thế vừa thêm.
- **Cách sử dụng:** Khôi phục đoạn mô tả ban đầu và xóa nhận xét kết quả
  sàng lọc; cell code rà soát không còn trong phiên bản người dùng hiện tại.
- **Kiểm tra:** Không còn code/tham chiếu `sentinel_summary`; giữ các thay
  đổi khác của người dùng, bao gồm cell trống, và các phần còn lại.

## 17/11/2026 — Gộp biểu đồ cột và nhận xét phân phối năm

- **Công cụ:** ChatGPT / Codex, Matplotlib.
- **Yêu cầu:** Gộp hai biểu đồ cột theo năm và hình thức làm việc thành
  layout hai phần, thêm nhận xét ngắn về phân phối năm.
- **Cách sử dụng:** Thay hai cell vẽ riêng bằng một cell vẽ layout 1×2,
  cập nhật output và thêm Markdown nhận xét về cơ cấu năm, giữ hai
  biểu đồ tròn hiện có.
- **Kiểm tra:** Chạy cell mới, số lượng từng cột khớp CSV, nhãn hình thức
  làm việc đúng; tỷ lệ 2024–2025 là 91,74%. Kiểm tra ảnh biểu đồ;
  các cell còn lại giữ nguyên.

## 17/11/2026 — Bổ sung nhận xét phân phối hình thức làm việc

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Thêm nhận xét về `work_mode` bên cạnh nhận xét phân phối năm.
- **Cách sử dụng:** Bổ sung tỷ lệ On-site, Remote, Hybrid và lưu ý sự
  mất cân bằng cỡ mẫu khi so sánh mức lương giữa các hình thức làm việc.
- **Kiểm tra:** Chỉ bổ sung Markdown; code, biểu đồ và số liệu giữ nguyên.

## 17/11/2026 — Thay bảng phân phối cột phân loại bằng biểu đồ tròn

- **Công cụ:** ChatGPT / Codex, Matplotlib.
- **Yêu cầu:** Trình bày phân phối cột phân loại bằng biểu đồ tròn.
- **Cách sử dụng:** Thay output bảng tại Mục 2.3.2 bằng 10 biểu đồ tròn
  chia thành 5 hình, mỗi hình hai biểu đồ. Chú giải có số lượng, tỷ lệ,
  tên đầy đủ cho mã kinh nghiệm/loại việc làm/quy mô công ty. Giữ top 10
  và Other, giữ nhóm thiếu; không vẽ lặp cặp mã–nhãn hoặc work_mode đã
  có ở phần trước. Cập nhật Markdown liên quan, giữ dữ liệu phân phối
  cho các biểu đồ thanh ngang phía sau.
- **Kiểm tra:** Chạy cell được sửa; tổng số lượng mỗi cột bằng số dòng
  CSV, tỷ lệ cộng thành 100%; kiểm tra hình kinh nghiệm, loại việc làm,
  chức danh, tiền tệ và nhóm nghề. Các cell ngoài phạm vi giữ nguyên.

## 17/11/2026 — Bỏ phần biểu đồ thanh ngang phân phối

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Bỏ phần “Trực quan hóa phân phối” sau các biểu đồ tròn.
- **Cách sử dụng:** Xóa cell Markdown giới thiệu và cell code vẽ thanh
  ngang cùng output; giữ nguyên biểu đồ tròn và các mục tiếp theo.
- **Kiểm tra:** Chỉ hai cell nêu trên bị xóa; không còn tham chiếu
  `skip_plot` trong notebook; notebook đọc lại được.

## 17/11/2026 — Làm rõ mục đích kiểm tra phân nhóm nghề

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Viết lại phần giới thiệu kiểm tra chức danh và nhóm nghề
  để làm rõ mục đích.
- **Cách sử dụng:** Giải thích việc đánh giá độ bao phủ, tính nhất quán
  của `role_family` và biến thể cách ghi `job_title`, phục vụ lựa chọn
  cột phân tích; ghi rõ chưa sửa nhóm nghề hay gộp chức danh.
- **Kiểm tra:** Chỉ một cell Markdown thay đổi; code và output giữ nguyên.

## 17/11/2026 — Viết lại nhận xét nhóm nghề theo lời văn sinh viên

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Viết dễ hiểu hơn nhận xét nhóm Other, chức danh và ISCO.
- **Cách sử dụng:** Tách thành ba đoạn về độ bao phủ nhóm nghề, cách ghi
  chức danh và mối liên hệ giữa nhóm Other với giá trị ISCO bị thiếu;
  giữ số liệu và giới hạn diễn giải của các kiểm tra.
- **Kiểm tra:** Chỉ một cell Markdown thay đổi; code và output giữ nguyên.

## 17/11/2026 — Sửa nhận xét mâu thuẫn và đơn giản hóa lời giải thích

- **Công cụ:** ChatGPT / Codex.
- **Yêu cầu:** Sửa các nội dung mâu thuẫn sau rà soát, viết ngắn gọn,
  dễ hiểu cho người không chuyên.
- **Cách sử dụng:** Sửa 27 cell Markdown: bỏ khẳng định ngoại lệ chắc
  chắn đúng, giới hạn nhận xét trong mẫu, giải thích ngưỡng tự chọn,
  cập nhật lời dẫn sau khi bỏ bảng lương theo tiền tệ, nói rõ phạm vi
  kiểm tra mã thiếu và rút gọn phần tương quan, tổng kết, kế hoạch xử lý.
  Giải thích n/so_khac, dùng “gợi ý ISCO” thay cho “mã” khi phù hợp.
- **Kiểm tra:** Toàn bộ cell code, output và metadata giữ nguyên;
  cấu trúc nbformat hợp lệ, code trùng bản vừa chạy lại từ đầu trong
  kernel mới không lỗi. Các mục câu hỏi/phân tích đang TODO giữ nguyên.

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

Nhật ký này ghi lại các lần hỗ trợ nêu trên, chưa tổng hợp các lần dùng LLM
trước đó. Các thành viên cần tự rà soát nội dung và bổ sung lịch sử sử dụng
của mình trước khi nộp.
