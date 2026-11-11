# Dùng nbdime trong đồ án P4DS

**Đã cài nbdime rồi? Bắt đầu ở đây.** Tất cả lệnh dưới đây chạy trong terminal
tại thư mục gốc repo, nơi có `Final_Project.ipynb`. Trên Windows có thể dùng
Anaconda Prompt / Miniconda Prompt.

## Tra nhanh: lúc nào dùng lệnh nào?

| Bạn muốn làm gì? | Lệnh |
| --- | --- |
| Bắt đầu phiên làm việc | `conda activate min_ds-env` |
| Đã cài nhưng chưa bật cho repo này | `nbdime config-git --enable` (mỗi máy/repo một lần) |
| Xem notebook đã sửa gì trước khi commit | `nbdiff-web HEAD Final_Project.ipynb` |
| Xem phần chưa stage trong terminal | `git diff -- Final_Project.ipynb` |
| Xem phần đã stage trong terminal | `git diff --cached -- Final_Project.ipynb` |
| So sánh notebook giữa main trên remote và nhánh đang đứng | `git fetch origin`, rồi `nbdiff-web origin/main HEAD Final_Project.ipynb` |
| Đang merge và notebook báo conflict | `git mergetool --tool=nbdime -- Final_Project.ipynb` |

**Cài sẵn chưa có nghĩa Git đã dùng nbdime.** Hãy chạy lệnh bật một lần ở trên.
Sau đó `git diff` và `git merge` tự dùng driver cho notebook; bạn không phải chạy
một lệnh nbdime riêng trước mọi lần commit. `git commit` và `git push` vẫn như cũ.

## Một lần làm việc thực tế: sửa notebook rồi commit

1. Mở terminal tại repo và chạy `conda activate min_ds-env`. Kiểm tra nhánh đang
   đứng bằng `git branch --show-current`; làm phần của mình trên nhánh cá nhân.
2. Sửa các cell thuộc phần mình trong `Final_Project.ipynb`, chạy kiểm tra phần
   code liên quan và **lưu file** (`Ctrl+S`, hoặc `Cmd+S` trên macOS).
3. Chạy:

   ```bash
   nbdiff-web HEAD Final_Project.ipynb
   ```

   Trình duyệt mở giao diện so sánh **bản ở commit HEAD** với **file đã lưu trên
   máy**. Đọc cell Markdown/code đã thêm, xóa hoặc sửa; kiểm tra cả output nếu
   có thay đổi. Ví dụ bạn chỉ sửa câu hỏi 1 mà thấy nhiều cell ở câu hỏi 2, 3
   cũng đổi thì xem lại đó có phải thay đổi mình muốn commit không.
   Đây là màn hình xem diff, không phải màn hình giải quyết conflict.
4. Xem xong, quay lại terminal và nhấn `Ctrl+C` nếu server vẫn đang chạy. Stage
   notebook, đọc lại phần sắp commit rồi commit/push:

   ```bash
   git add Final_Project.ipynb
   git diff --cached -- Final_Project.ipynb
   git commit -m "analysis: add salary analysis by experience"
   git push origin HEAD
   ```

   Thay nội dung commit bằng phần việc thực tế của mình. Nếu terminal mở màn
   hình phân trang khi xem diff, nhấn `q` để thoát. Nếu phần mình làm còn có
   file khác, kiểm tra và stage thêm đúng các file đó.

`nbdiff-web HEAD ...` so sánh toàn bộ thay đổi của file trên đĩa với HEAD,
bao gồm cả phần đã stage và chưa stage. `git diff --cached ...` chỉ hiển thị
phần đã stage sẽ đi vào commit. Những thay đổi chưa lưu trong trình soạn thảo
không xuất hiện trong các lệnh này.

## 1. nbdime là gì?

File `Final_Project.ipynb` được lưu dưới dạng JSON, chứa các cell Markdown,
code, output, số thứ tự chạy và metadata. Git thông thường so sánh từng dòng
JSON nên phần thay đổi có thể khó đọc, đặc biệt khi nhiều người cùng sửa notebook.

**nbdime** là công cụ so sánh (diff) và gộp (merge) notebook theo cấu trúc cell.
Công cụ giúp xem cell nào đổi nội dung, xem cả biểu đồ/output trên trình duyệt
và xử lý xung đột khi merge. Một số xung đột ở dữ liệu tự sinh như số thứ tự
chạy có thể được xử lý tự động. Nếu hai người sửa cùng nội dung, nhóm vẫn cần
quyết định giữ hoặc kết hợp phần nào.

nbdime không thay thế Git, không đổi định dạng `.ipynb` và không thay đổi giao diện
xem commit trên GitHub. Tích hợp dưới đây áp dụng cho Git chạy trên máy đã cài đặt;
thao tác merge trên website GitHub không chạy cấu hình nbdime của máy cá nhân.

## 2. Bật một lần trên máy mỗi thành viên

Nhóm sử dụng môi trường Conda **`min_ds-env`**, có sẵn Python **3.11.5** và
**nbdime 4.0.4**. Cấu hình môi trường được lưu ở `environment.yml` tại thư mục
gốc repo. Không cần tạo thêm `.venv` hoặc cài/nâng cấp nbdime bằng pip.

Chạy từ thư mục gốc `P4DS-Final-Project`. Nếu đã có `min_ds-env`, chỉ cần:

```bash
conda activate min_ds-env
nbdime config-git --enable
```

Nếu chưa có môi trường, tạo một lần từ cấu hình chung rồi bật tích hợp:

```bash
conda env create -f environment.yml
conda activate min_ds-env
nbdime config-git --enable
```

Nếu đã tạo môi trường với nbdime 3.2.1, cập nhật bằng Conda để sửa lỗi
`login_url` khi mở giao diện web với Jupyter Server mới:

```bash
conda install -n min_ds-env -c conda-forge nbdime=4.0.4
```

Các lệnh giống nhau trên macOS, Linux và Windows. Trên Windows, có thể dùng
Anaconda Prompt / Miniconda Prompt để có sẵn lệnh `conda`.

Lệnh `config-git` không có `--global` nên chỉ bật cho repo hiện tại. File
`.gitattributes` trong repo khai báo dùng nbdime cho `*.ipynb`; cấu hình driver
trong `.git/config` là cục bộ, không được push. Vì vậy **cả ba thành viên đều phải
có môi trường và chạy lệnh cấu hình**, kể cả sau khi đã pull `.gitattributes` về.

Mỗi lần mở terminal mới, chạy `conda activate min_ds-env` trước khi dùng Git với
notebook để Git tìm được các lệnh nbdime. Với Git trong ứng dụng GUI, ứng dụng
cũng cần tìm được các lệnh này qua PATH; các ví dụ ở đây dùng terminal đã kích hoạt.

Kiểm tra cấu hình:

```bash
python -c "from importlib.metadata import version; print(version('nbdime'))"
git config --local --get diff.jupyternotebook.command
git config --local --get merge.jupyternotebook.driver
git check-attr diff merge -- Final_Project.ipynb
```

Dòng đầu phải in `4.0.4`; hai thuộc tính cuối phải có giá trị `jupyternotebook`.

## 3. Xem thay đổi trước khi commit

Lưu notebook trong trình soạn thảo trước khi chạy các lệnh sau.

```bash
# Thay đổi chưa được git add, hiển thị theo cell trong terminal
git diff -- Final_Project.ipynb

# Thay đổi đã được git add
git diff --cached -- Final_Project.ipynb

# So sánh file hiện tại với commit gần nhất bằng trình duyệt
nbdiff-web HEAD Final_Project.ipynb
```

Nếu không có thay đổi thì diff sẽ trống. Xem xong giao diện web, quay lại terminal
và nhấn `Ctrl+C` để dừng server nếu nó còn chạy.

Commit và push vẫn dùng Git như bình thường:

```bash
git add Final_Project.ipynb
git commit -m "analysis: add salary analysis by experience"
git push origin HEAD
```

Chỉ stage các file thuộc phần việc đang làm; đọc lại diff trước khi commit.

## 4. Áp dụng khi làm việc nhóm ba người

Mỗi người làm trên nhánh riêng. Với phần trả lời câu hỏi, có thể chia mỗi người
phụ trách một câu và ưu tiên sửa các cell thuộc phần mình. Cả nhóm vẫn cần đọc
và hiểu phần của nhau. Hạn chế đổi thứ tự nhiều cell hoặc chạy lại toàn bộ notebook
chỉ để commit một thay đổi nhỏ vì output và số thứ tự chạy có thể tạo thêm diff.
Giữ các output cần thiết cho báo cáo; không bắt buộc xóa toàn bộ output.

Ví dụ Dũng đang ở nhánh `dungle939`, muốn lấy bản `main` mới nhất vào nhánh mình:

1. Lưu và commit xong công việc hiện tại; `git status` cần sạch.
2. Kích hoạt môi trường Conda, rồi chạy:

   ```bash
   conda activate min_ds-env
   git switch dungle939
   git fetch origin
   git merge origin/main
   ```

3. Nếu merge thành công, mở lại notebook từ đĩa và kiểm tra nội dung. Tránh lưu
   một tab notebook cũ đang mở đè lên file vừa merge.
4. Chạy lại các phần phân tích liên quan để kiểm tra kết quả, rồi push nhánh cá nhân.

Hoàng và An thay `dungle939` bằng tên nhánh thực tế của mình. Khi nhóm gộp các nhánh
vào `main` bằng Git trên máy đã cấu hình, nbdime cũng được dùng cho notebook.

## 5. Nếu notebook bị merge conflict

Ví dụ bạn đã commit sạch phần mình, đang ở `dungle939` và chạy
`git fetch origin` rồi `git merge origin/main`. Có hai trường hợp:

- **Merge thành công:** không cần mở mergetool. Mở lại notebook, kiểm tra và
  chạy lại phần liên quan trước khi push.
- **Git báo conflict ở notebook:** dừng sửa trong tab notebook cũ và làm theo
  các bước dưới đây. Không cần bắt đầu một lần merge khác.

**Bước 1 — Kiểm tra và mở công cụ giải quyết conflict:**

```bash
git status
git mergetool --tool=nbdime -- Final_Project.ipynb
```

`git status` thường liệt kê notebook trong `Unmerged paths` (ví dụ `both modified`).
Chỉ dùng mergetool khi có conflict; nếu Git báo không có file cần merge thì
kiểm tra lại trạng thái thay vì cố mở công cụ.

**Bước 2 — Hiểu các bản đang so sánh:**

Giao diện trình duyệt sẽ hiển thị phiên bản gốc chung (**base**), phiên bản trên
nhánh đang đứng (**local**) và phiên bản được merge vào (**remote**).
Ví dụ đang ở `dungle939` và chạy `git merge origin/main` thì local là `dungle939`,
remote là `origin/main`; remote ở đây không nhất thiết là một nhánh tên `remote`.

**Bước 3 — Giải quyết từng chỗ xung đột và lưu:**

Ví dụ bản local đổi cell thành “So sánh lương theo kinh nghiệm”, còn bản remote
đổi cùng cell thành “So sánh lương theo kinh nghiệm và quốc gia”. Nhóm cần thống
nhất câu hỏi cuối cùng, rồi chọn hoặc kết hợp nội dung phù hợp trong giao diện.
Không chọn toàn bộ local/remote chỉ để hết cảnh báo vì có thể bỏ mất phần của bạn khác.

Xử lý hết các chỗ xung đột và dùng chức năng lưu kết quả của giao diện. Nếu có
câu hỏi xác nhận trong terminal, đọc và trả lời theo kết quả thực tế đã lưu.

**Bước 4 — Kiểm tra kết quả rồi hoàn tất merge:**

Chạy `git status`, mở lại notebook từ đĩa, đọc các cell đã gộp và chạy lại phần
code liên quan. Đặc biệt kiểm tra tên biến, import và thứ tự chạy vì merge được
về mặt cấu trúc chưa bảo đảm code hai người tương thích với nhau. Khi đã kiểm tra:

```bash
git add Final_Project.ipynb
git diff --cached -- Final_Project.ipynb
git commit
git push origin HEAD
```

Sau `git add`, `git status` không được còn liệt kê file chưa giải quyết trong
`Unmerged paths`. Nếu còn file khác bị conflict, phải xử lý cả các file đó trước
khi `git commit`. Các lệnh trên chỉ stage notebook, không tự stage file khác.

Nếu chưa muốn tiếp tục và cần quay về trạng thái trước lần merge đang dở,
dùng `git merge --abort`. Lệnh này chỉ dùng trong lúc merge chưa hoàn tất;
đó cũng là lý do cần commit sạch công việc trước khi bắt đầu merge.

## 6. Lỗi thường gặp

| Hiện tượng | Cách xử lý |
| --- | --- |
| `nbdime: command not found` hoặc Git không tìm thấy `git-nbdiffdriver` / `git-nbmergedriver` | Chạy `conda activate min_ds-env`, rồi kiểm tra phiên bản theo mục 2. Nếu môi trường chưa tồn tại, tạo bằng `environment.yml`. |
| Diff vẫn hiện JSON thô | Chạy lại `nbdime config-git --enable` trong repo và kiểm tra `git check-attr` như mục 2. |
| Hai người sửa cùng cell vẫn bị conflict | Dùng mergetool ở mục 5 để chọn hoặc kết hợp nội dung. nbdime không thể tự quyết định ý nghĩa phân tích. |
| Đã clone repo nhưng chưa có tích hợp | Mỗi máy cần tự cài và cấu hình; `.git/config` không được chia sẻ qua Git. |
| Mở diff nhưng không thấy thay đổi | Lưu notebook trước; kiểm tra file có thực sự khác HEAD không. Nếu chỉ xem `git diff` mà đã stage hết thì dùng `git diff --cached`. |
| Chạy lệnh web và terminal cứ chờ | Server đang phục vụ giao diện trình duyệt. Xem diff xong dùng `Ctrl+C`; với mergetool cần lưu kết quả và hoàn tất quy trình trước. |
| `git mergetool` báo không có file cần merge | Kiểm tra `git status`; xem thay đổi thông thường bằng `nbdiff-web`, chỉ dùng mergetool khi đang có conflict. |

Muốn tắt tích hợp cục bộ, khi `min_ds-env` đang kích hoạt và đang ở repo, chạy:

```bash
nbdime config-git --disable
```

Nếu lệnh làm thay đổi `.gitattributes` dùng chung, xem lại `git diff` và chỉ commit
thay đổi đó khi cả nhóm thống nhất bỏ tích hợp.

## Tài liệu chính thức

- [Giới thiệu và hướng dẫn nhanh](https://nbdime.readthedocs.io/en/stable/)
- [Tích hợp với Git](https://nbdime.readthedocs.io/en/latest/vcs.html)
- [Các lệnh và cách so sánh/merge notebook](https://nbdime.readthedocs.io/en/latest/cli.html)
