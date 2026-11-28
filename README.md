# English for IT · BCN

Website luyện tiếng Anh qua bài tập và tình huống CNTT dành cho sinh viên IUH và BCN.

Dự án dùng **HTML, CSS và JavaScript thuần**. Không cần cài thư viện, API key, tài khoản ChatGPT hoặc chạy bước build. Có thể đăng lên GitHub Pages ngay sau khi đưa các tệp lên repository.

## Đưa lên GitHub

1. Giải nén `English_for_IT_BCN_GitHub.zip`.
2. Mở thư mục `english-for-it-bcn` vừa giải nén.
3. Tạo repository trên GitHub, ví dụ `english-for-it-bcn`. Nếu dùng GitHub Free và muốn chạy GitHub Pages, chọn repository **Public**.
4. Trong repo, chọn **Add file → Upload files**. Với repo mới còn trống, chọn liên kết **uploading an existing file**.
5. Tải **các tệp bên trong thư mục** lên repo, rồi chọn **Commit changes**. `index.html` phải nằm ngay tại thư mục gốc của repo. Không tải nguyên file ZIP lên để chạy website.
6. Nếu repo đã có README, dùng README đi kèm này để thay nội dung hướng dẫn.

## Bật GitHub Pages

1. Mở **Settings → Pages** trong repo.
2. Ở **Build and deployment → Source**, chọn **Deploy from a branch**.
3. Chọn nhánh **main** (hoặc nhánh thực tế chứa mã nguồn) và thư mục **/(root)**.
4. Bấm **Save**.
5. Chờ GitHub triển khai rồi bấm **Visit site** trên trang Pages để lấy đường dẫn chính xác.

Website hoạt động ở cả tên miền gốc và đường dẫn con của repo vì các tài nguyên dùng đường dẫn tương đối. File `.nojekyll` đi kèm giúp GitHub phục vụ trực tiếp website tĩnh. Nếu trình chọn tệp không hiện file này, có thể tạo tệp `.nojekyll` trống trong repo bằng **Add file → Create new file**.

Bản này đã được chuẩn bị để tải lên GitHub. Chưa tạo repo hoặc triển khai GitHub Pages trong tài khoản của bạn.

## Nội dung thư mục

| Tệp | Vai trò |
| --- | --- |
| `index.html` | Trang chính, thanh điều hướng và vùng nội dung |
| `style.css` | Giao diện máy tính và điện thoại |
| `app.js` | Bốn bài luyện, checklist, nghe mẫu, ghi âm và tiến độ |
| `Bo_cong_cu_nghien_cuu_BCN.docx` | Bộ khảo sát và kịch bản demo, tải từ website |
| `README.md` | Hướng dẫn sử dụng, chỉnh sửa và triển khai |
| `.nojekyll` | Phục vụ trực tiếp các tệp tĩnh trên GitHub Pages |
| `.gitignore` | Bỏ qua tệp tạm của máy tính và trình soạn thảo |

## Chạy trên máy tính

Mở terminal tại thư mục có `index.html`. Nếu máy có Python, chạy:

```sh
python -m http.server 8000
```

Trên máy dùng lệnh Python 3 riêng:

```sh
python3 -m http.server 8000
```

Sau đó mở `http://localhost:8000`. Chỉ cần chọn một lệnh phù hợp với máy. Website không cần Python khi chạy trên GitHub Pages.

## Chức năng hiện có

- Bốn tình huống: giới thiệu dự án, báo lỗi, cập nhật tiến độ và đọc tài liệu.
- Mẫu câu và bài tham khảo.
- Checklist theo từ khóa để gợi ý nội dung cần bổ sung.
- Nghe bài mẫu bằng giọng đọc có sẵn trên trình duyệt.
- Ghi âm và nghe lại khi trình duyệt hỗ trợ, người dùng cho phép micro.
- Lưu lịch sử luyện tập trên trình duyệt bằng `localStorage`.
- Tải bài làm dạng văn bản và tải bộ công cụ nghiên cứu.
- Trang nghiên cứu có nguồn và hướng dẫn demo 3 phút.

## Chỉnh template

- **Tên, mô tả và menu:** sửa `index.html`; tìm thêm chuỗi tên sản phẩm trong `app.js` nếu muốn đổi toàn bộ.
- **Màu và font:** sửa các biến trong `:root` ở đầu `style.css`.
- **Bài luyện:** sửa mảng `tasks` ở đầu `app.js`. Mỗi bài có `id`, `title`, `desc`, `goal`, `sample`, `phrases`, `placeholder` và `rules`.
- **Quy tắc góp ý:** sửa `rules`, gồm tên tiêu chí, biểu thức tìm từ khóa và gợi ý. Regex trong chuỗi JavaScript cần escape đúng.
- **Nguồn nghiên cứu:** sửa hàm `renderResearch()`.
- **Hướng dẫn demo:** sửa hàm `renderGuide()`.
- **Tài liệu tải xuống:** thay DOCX cùng tên. Nếu đổi tên tệp, sửa đường dẫn trong `renderGuide()`.

Khi cập nhật nội dung, giữ rõ phần dữ liệu nghiên cứu có nguồn, giả thuyết và nội dung minh họa.

## Kịch bản demo nhanh

1. Mở bài **Giới thiệu dự án đầu tiên**.
2. Nhập: `My project is a website for students. I built it with HTML and CSS.`
3. Bấm **Xem checklist**. Bản hiện tại nhận diện 2/4 dấu hiệu nội dung.
4. Bổ sung: `It helps students organize assignments. Next, I want to add reminders.`
5. Kiểm tra lại, bấm **Lưu bài luyện**, rồi mở **Tiến độ của bạn**.

## Phạm vi prototype

Checklist dùng quy tắc và từ khóa, chưa chấm chính xác ngữ pháp, phát âm hoặc trình độ CEFR. Kết quả 4/4 thể hiện dấu hiệu nội dung, không phải điểm năng lực tiếng Anh.

Bài làm chỉ lưu trong trình duyệt hiện tại. Xóa dữ liệu trình duyệt sẽ làm mất lịch sử. Bản ghi âm chỉ dùng trong phiên hiện tại và không gửi tới máy chủ của dự án. Nghe mẫu và ghi âm phụ thuộc hỗ trợ, quyền truy cập của trình duyệt. Ghi âm cần ngữ cảnh an toàn như HTTPS của GitHub Pages hoặc localhost.

Các số liệu trong tab Nghiên cứu là dữ liệu thứ cấp đã dẫn nguồn. Chưa có khảo sát mới tại BCN, thử nghiệm trực tiếp đối thủ hoặc bằng chứng về hiệu quả học tập của prototype. Bộ DOCX đi kèm giúp nhóm triển khai các bước đó.

## Nếu website chưa hiện đúng

- **Hiện README hoặc lỗi 404:** kiểm tra `index.html` nằm ở gốc repo và Pages chọn đúng nhánh, `/(root)`.
- **Mất giao diện hoặc nút không hoạt động:** kiểm tra `style.css`, `app.js` cùng thư mục với `index.html`, giữ nguyên tên tệp.
- **Tải DOCX không được:** kiểm tra đã đưa `Bo_cong_cu_nghien_cuu_BCN.docx` lên repo.
- **Chưa thấy bản cập nhật:** xem trạng thái trong tab Actions và tải lại trang sau khi triển khai xong.
- **Không ghi âm được:** kiểm tra quyền micro, kết nối HTTPS và hỗ trợ của trình duyệt.

## Tài liệu GitHub chính thức

Hướng dẫn đối chiếu ngày 28/11/2026:

- [Cấu hình nguồn xuất bản GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Tạo website GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
