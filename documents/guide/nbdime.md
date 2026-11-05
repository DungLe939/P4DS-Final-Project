# Dùng nbdime trong đồ án P4DS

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
**nbdime 3.2.1**. Cấu hình môi trường được lưu ở `environment.yml` tại thư mục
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

Dòng đầu phải in `3.2.1`; hai thuộc tính cuối phải có giá trị `jupyternotebook`.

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

Trong một lần merge đang báo xung đột ở `Final_Project.ipynb`, chạy:

```bash
git status
git mergetool --tool=nbdime -- Final_Project.ipynb
```

Giao diện trình duyệt sẽ hiển thị phiên bản gốc chung (**base**), phiên bản trên
nhánh đang đứng (**local**) và phiên bản được merge vào (**remote**).
Ví dụ đang ở `dungle939` và chạy `git merge origin/main` thì local là `dungle939`,
remote là `origin/main`; remote ở đây không nhất thiết là một nhánh tên `remote`.

Đọc từng chỗ xung đột, chọn hoặc kết hợp nội dung phù hợp và lưu kết quả bằng
chức năng lưu của giao diện. Sau đó kiểm tra `git status`, mở lại notebook từ đĩa,
kiểm tra các cell đã gộp và chạy lại phần code liên quan trước khi kết thúc merge:

```bash
git add Final_Project.ipynb
git diff --cached -- Final_Project.ipynb
git commit
git push origin HEAD
```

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
