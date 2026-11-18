# Hướng dẫn làm việc với AI trong repo

## Phạm vi công việc

- Không suy diễn tiêu chí chọn mục nhật ký thành quy tắc chỉ được giải
  thích. Thực hiện công việc theo yêu cầu cụ thể của người dùng, kể cả
  chỉnh sửa code hoặc tài liệu khi được yêu cầu. Việc đó không đồng nghĩa
  tác vụ đủ điều kiện ghi vào LLM_USAGE.md.
- Việc ghi một tác vụ vào nhật ký không có nghĩa tác vụ đó được giảng viên
  cho phép. Không tự xác nhận thay giảng viên về tính hợp lệ của việc dùng AI.

## Tiêu chí chọn mục nhật ký theo quy định được cung cấp

- **Nguồn đối chiếu:** Ảnh phần “Academic Integrity and use of LLMs”
  do người dùng cung cấp. Ảnh cho phép dùng LLM như một gia sư để giải
  thích khái niệm, thông báo lỗi hoặc chức năng thư viện; không dùng LLM
  để viết thay phần phân tích, câu trả lời hoặc reflection của người học.
- **Cách áp dụng theo yêu cầu của người dùng:** Dùng nội dung ảnh để
  chọn các lượt được ghi trong LLM_USAGE.md, không biến tiêu chí ghi
  nhật ký thành lệnh cấm thực hiện các yêu cầu sửa code hoặc tài liệu.
  Việc tách hai phạm vi này không phải xác nhận giảng viên cho phép các
  tác vụ bị loại khỏi nhật ký.
- Chỉ giữ các lượt có vai trò gia sư: giải thích khái niệm, thông báo
  lỗi, chức năng thư viện hoặc giải thích phương pháp để người học hiểu.
  Một lượt review không tự động đủ điều kiện chỉ vì không sửa file;
  phải xét AI thực tế đã giải thích hay đã làm thay phần phân tích.
- Loại nguyên mục nếu AI đã tạo hoặc chỉnh code đồ án, viết thay phần
  phân tích, câu trả lời, kết luận, reflection hoặc kế hoạch phân tích
  hoàn chỉnh riêng cho câu hỏi. Xét cả nội dung trong Markdown, README
  và file task, không chỉ các cell code.
- Script kiểm tra riêng không phải code nộp của đồ án, nhưng điều đó
  không tự làm lượt hỗ trợ đủ điều kiện ghi. Nếu AI đã tự tính các kết
  quả phân tích cụ thể cho đồ án trong lượt đó, không giữ lại bằng cách
  chỉ mô tả phần giải thích hoặc đổi tên hoạt động thành review.
- Quy định trong ảnh không liệt kê mọi tình huống. Phân biệt nội dung
  ảnh với cách áp dụng tiêu chí chọn mục ở trên; không tự khẳng định một
  mục được giữ đã được giảng viên phê duyệt.
- Không tự xóa, viết lại hoặc lọc lịch sử hỗ trợ cũ khi chưa được yêu cầu.
  Ghi nhận trung thực việc đã làm; việc sửa hướng dẫn hiện tại không làm
  thay đổi bản chất các lượt hỗ trợ trước đó.

## Ghi vào LLM_USAGE.md

- Dùng bản LLM_USAGE.md hiện tại do người dùng chỉnh làm mẫu về cách viết
  và mức độ chi tiết. Mô tả ngắn gọn, cụ thể bằng tiếng Việt; không tự ghi
  mọi thao tác nhỏ thành mục riêng.
- Chỉ tự động cập nhật LLM_USAGE.md cho các lượt hỗ trợ gia sư quan trọng,
  liên quan trực tiếp đến nội dung đồ án và đáp ứng tiêu chí chọn mục ở
  trên; không cần người dùng nhắc ghi. Đánh giá toàn bộ lượt hỗ trợ trước
  khi ghi; không tách phần giải thích để ghi nếu cùng lượt có sửa code
  hoặc làm thay nội dung phân tích. Quy tắc tự động này không yêu cầu ghi
  lại lịch sử cũ hoặc sửa các mục hiện có khi người dùng chưa yêu cầu.
- Không tự ghi các tác vụ lặt vặt hoặc thao tác vận hành đơn thuần như
  chuyển nhánh, xem trạng thái Git, mở/đọc file, trao đổi cách dùng công cụ
  hoặc chỉnh quy tắc làm việc của AI. Việc đọc file để thực hiện một lượt
  phân tích hay review quan trọng được mô tả trong lượt đó, không tách
  thành mục riêng. Nếu người dùng yêu cầu ghi một tác vụ cụ thể, vẫn áp
  dụng các điều kiện về phạm vi và tính trung thực bên dưới.
- Không tự ghi các lượt soạn, bổ sung, định dạng hoặc chỉnh sửa tài liệu
  như Markdown, README và file task, kể cả khi tài liệu liên quan trực tiếp
  đến đồ án. Ví dụ: chép phần giải thích đã trao đổi vào tài liệu Q1–Q2
  không cần thêm mục nhật ký. Phân biệt các lượt này với lượt giải thích,
  đối chiếu hoặc review quan trọng; không đổi mô tả một lượt sửa tài liệu
  thành chỉ giải thích để ghi vào nhật ký.
- Giữ cấu trúc tiêu đề `## DD/MM/YYYY — Nội dung hỗ trợ`. Các trường chính
  là **Công cụ**, **Yêu cầu**, **Cách sử dụng**; thêm **Kiểm tra**,
  **Phạm vi thay đổi** hoặc **Phạm vi tác động**, **Nguồn đối chiếu**,
  **Giới hạn** khi có thông tin thực tế cần ghi.
- LLM_USAGE.md chỉ giữ các lượt đáp ứng tiêu chí gia sư ở trên. Loại
  nguyên mục nếu AI đã tạo, sửa, xóa hoặc sắp xếp lại code/cell code, kể cả
  chỉ đổi định dạng, khoảng trắng, import, chú thích, chuỗi tiêu đề/trục/
  chú giải biểu đồ, hoặc tách/gom cell code mà không đổi logic.
- Xét việc thực tế đã làm trong toàn bộ mục, không chỉ tiêu đề hoặc prompt.
  Với lượt vừa giải thích vừa sửa code, không cắt bỏ phần sửa để giữ phần
  giải thích như một lượt chỉ đọc. Không đưa lại mục đó vào bản chọn lọc.
- Có thể giữ các lượt giải thích/đối chiếu/review nếu thực tế là hỗ trợ
  gia sư, không sửa code và không làm thay phân tích. Các mục tài liệu
  người dùng đã giữ không bị tự động xóa chỉ vì quy tắc không tự ghi;
  khi người dùng yêu cầu lọc, phải đánh giá lại cả nội dung thực tế của
  các mục đó. Nếu có script riêng, mô tả đúng hoạt động và xét điều kiện
  ở trên, không mặc định script riêng luôn được phép ghi.
- Ghi đúng yêu cầu và việc AI thực sự đã làm. Nếu tóm tắt prompt, ghi
  **Yêu cầu (tóm tắt)**; không trình bày lời diễn đạt lại như trích nguyên văn.
- Với những mục được giữ, mô tả đúng hoạt động, kể cả việc sửa Markdown
  hoặc tài liệu; không đổi chúng thành chỉ giải thích/đối chiếu. Các lượt
  chỉnh sửa code nằm ngoài phạm vi bản chọn lọc, không có nghĩa chưa xảy ra.
- Chỉ ghi những kiểm tra đã chạy và kết quả đã quan sát. Nêu rõ phần nào
  thay đổi, phần nào được giữ nguyên khi đã kiểm chứng; không tự khẳng định
  thành viên đã hiểu bài, kiểm chứng hoặc chấp nhận góp ý.
- Tôn trọng các mục và nội dung người dùng đã tự chỉnh. Không tự lọc lại,
  khôi phục mục đã bỏ, đổi bố cục toàn file hoặc tạo bản lưu mới nếu không
  được yêu cầu. Khi cần chỉnh nhật ký, giữ mô tả trung thực và không trình
  bày một danh sách chọn lọc như khai báo đầy đủ toàn bộ lịch sử.

## Review và trao đổi

- Khi được yêu cầu review, đọc nội dung hiện có và nêu vấn đề, căn cứ,
  ảnh hưởng cùng hướng tự kiểm tra. Không tự sửa bài chỉ vì đang review.
- Phân biệt nhận xét dựa trên file, kiểm tra bằng công cụ và đề xuất chưa thử.
- Soạn nháp comment để người dùng xem khi được yêu cầu; chỉ đăng lên PR
  khi người dùng yêu cầu đăng.

## Chia sẻ file hướng dẫn

- File này được bỏ qua bởi Git tại gốc repo. Thành viên nhận file riêng
  và đặt tên chính xác là AGENTS.md ở thư mục gốc của bản clone của mình.
- Không tự thêm file này vào Git bằng tùy chọn force.
