# Đưa Trang ôn tập chung lên GitHub Pages — từng bước

Gói này là bản mới nhất của Trang ôn tập chung (thư viện lướt ngang, thẻ bài đứng bo tròn, nút "Admin" mờ ở cuối trang, form thêm bài, thống kê theo học kì). Thư viện hiện có **16 bài**, tất cả đều là sách lật Tin học lớp 3, đã duyệt và đã liên kết đầy đủ:

| Bài | Tên bài | Chủ đề | Học kì | Số trang |
|-----|---------|--------|--------|----------|
| 1 | Thông tin và quyết định | Chủ đề 1 | I | 34 |
| 2 | Xử lí thông tin | Chủ đề 1 | I | 19 |
| 3 | Máy tính và em | Chủ đề 1 | I | 27 |
| 4 | Làm việc với máy tính | Chủ đề 1 | I | 25 |
| 5 | Sử dụng bàn phím | Chủ đề 1 | I | 21 |
| 6 | Khám phá thông tin trên Internet | Chủ đề 2 | I | 24 |
| 7 | Sắp xếp để dễ tìm | Chủ đề 3 | I | 23 |
| 8 | Sơ đồ hình cây | Chủ đề 3 | I | 27 |
| 9 | Thực hành với tệp và thư mục trong máy tính | Chủ đề 3 | II | 18 |
| 10 | Bảo vệ thông tin khi dùng máy tính | Chủ đề 4 | II | 26 |
| 11 | Bài trình chiếu của em | Chủ đề 5 | II | 25 |
| 12 | Tìm hiểu về thế giới tự nhiên | Chủ đề 5 | II | 23 |
| 13 | Luyện tập sử dụng chuột | Chủ đề 5 | II | 28 |
| 14 | Em thực hiện công việc như thế nào? | Chủ đề 6 | II | 26 |
| 15 | Công việc được thực hiện theo điều kiện | Chủ đề 6 | II | 24 |
| 16 | Công việc của em và sự trợ giúp của máy tính | Chủ đề 6 | II | 34 |

Mỗi bài gồm sách lật (ảnh và tiếng lật trang đã nhúng sẵn trong file), 6 thẻ nhớ lật và 6 câu trắc nghiệm có chấm điểm.

## Gói gồm những gì

```
index.html                              ← Trang ôn tập chung (trang chính)
assets/
  hero-library.webp                     ← Hình minh họa phần giới thiệu
  bai-1-thumb.jpg … bai-16-thumb.jpg    ← Hình bìa 16 thẻ bài (mỗi bìa là trang 1 của bài đó)
  bai-10-thumb.webp                     ← Hình bìa Bài 10 (dự phòng)
  danh-sach-bai.js                      ← DANH SÁCH BÀI — trang tự vẽ thẻ từ file này (hiện có 16 bài)
bai-on-tap/
  bai-1-thong-tin-va-quyet-dinh.html
  bai-2-xu-li-thong-tin.html
  bai-3-may-tinh-va-em.html
  bai-4-lam-viec-voi-may-tinh.html
  bai-5-su-dung-ban-phim.html
  bai-6-kham-pha-thong-tin-tren-internet.html
  bai-7-sap-xep-de-de-tim.html
  bai-8-so-do-hinh-cay.html
  bai-9-thuc-hanh-voi-tep-va-thu-muc.html   ← Tên đúng, ngắn. KHÔNG dùng tên dài bai-9-thuc-hanh-voi-tep-va-thu-muc-trong-may-tinh.html
  bai-10-bao-ve-thong-tin-khi-dung-may-tinh.html
  bai-11-bai-trinh-chieu-cua-em.html
  bai-12-tim-hieu-ve-the-gioi-tu-nhien.html
  bai-13-luyen-tap-su-dung-chuot.html
  bai-14-em-thuc-hien-cong-viec-nhu-the-nao.html
  bai-15-cong-viec-duoc-thuc-hien-theo-dieu-kien.html
  bai-16-cong-viec-cua-em-va-su-tro-giup-cua-may-tinh.html
  bai-10-bao-ve-thong-tin.html          ← Trang ôn tập Bài 10 bản web app cũ, KHÔNG còn liên kết từ thư viện (cứ để nguyên, không ảnh hưởng)
  bai-5-assets/, bai-6-assets/, bai-7-assets/  ← Ảnh minh họa của các trang Bài 5, 6, 7
  assets/hero.webp                      ← Hình minh họa của trang Bài 10 bản cũ
HUONG-DAN-GITHUB.md                     ← File hướng dẫn này
```

⚠️ **Nếu trước đây bạn đã tải file Bài 9 tên dài (`bai-9-thuc-hanh-voi-tep-va-thu-muc-trong-may-tinh.html`) lên repo:** nhớ xóa hoặc đổi tên nó thành tên ngắn `bai-9-thuc-hanh-voi-tep-va-thu-muc.html`, không thì nút Bài 9 sẽ lỗi 404.

⚠️ **Nếu bạn đã tải các gói trước lên GitHub rồi:** cách an toàn nhất vẫn là tải nguyên gói này một lần (ghi đè các file cũ) — vì chỉ như vậy mới chắc chắn repo có đủ cả 16 file sách lật và 16 ảnh bìa khớp với danh sách trong thư viện. Chỉ tải riêng vài file khi bạn chắc chắn các file trước đã đủ trên repo.

## Bước 1 — Tạo tài khoản và repo GitHub

1. Vào https://github.com — nếu chưa có tài khoản thì bấm **Sign up** và tạo tài khoản (miễn phí).
2. Sau khi đăng nhập, bấm dấu **+** ở góc phải trên → **New repository**.
3. Điền:
   - **Repository name:** ví dụ `thu-vien-on-tap` (viết liền, không dấu, không khoảng trắng)
   - Chọn **Public** (bắt buộc để dùng GitHub Pages miễn phí)
   - Tick **Add a README file** (không bắt buộc, cứ tick cho dễ)
4. Bấm **Create repository**.

## Bước 2 — Tải gói này lên repo

1. Trong repo vừa tạo, bấm **Add file → Upload files**.
2. Mở thư mục gói `thu-vien-on-tap/` trên máy, chọn **toàn bộ nội dung bên trong** (index.html, thư mục assets, thư mục bai-on-tap, file hướng dẫn) rồi kéo thả vào khung upload của GitHub.
   - ⚠️ Quan trọng: phải giữ nguyên cấu trúc thư mục như trên. Đừng tải cả thư mục `thu-vien-on-tap` vào trong repo rồi lại có thêm một lớp thư mục nữa — file `index.html` phải nằm ngay ở gốc repo.
3. Kéo xuống dưới, bấm **Commit changes**.

## Bước 3 — Bật GitHub Pages

1. Trong repo, bấm **Settings** (tab trên cùng).
2. Ở menu trái, bấm **Pages**.
3. Mục **Build and deployment → Source**, chọn **Deploy from a branch**.
4. **Branch:** chọn `main`, thư mục chọn `/(root)`, bấm **Save**.
5. Đợi 1–2 phút, tải lại trang Settings → Pages — GitHub sẽ hiện dòng **"Your site is live at https://<tên-tài-khoản>.github.io/<tên-repo>/"**.
   - Ví dụ: tài khoản `coten`, repo `thu-vien-on-tap` → `https://coten.github.io/thu-vien-on-tap/`
6. Mở link đó — đó là link trang ôn tập chung để gửi cho học sinh.

## Bước 4 — Kiểm tra sau khi đưa lên

Mở link trang vừa bật và kiểm tra:
- [ ] Hình minh họa phần giới thiệu hiện đầy đủ, 3 nhãn Tin học / Công nghệ / 16 bài đang sẵn sàng nằm gọn trên hình.
- [ ] Thống kê hiện: Tổng số bài 16, Học kì I 8, Học kì II 8.
- [ ] Cả 16 thẻ bài hiện trong băng chuyền, mỗi thẻ có hình bìa (là trang 1 của bài đó), 4 nhãn Tin học / Lớp 3 / Chủ đề / Học kì, nút **"Vào ôn tập Bài N"** bấm được và mở ra sách lật đúng bài.
- [ ] Bộ lọc Học kì II chỉ hiện Bài 9–16; bộ lọc Học kì I chỉ hiện Bài 1–8.
- [ ] Bấm mũi tên trái/phải để lướt thẻ (2 thẻ một lúc trên máy tính, 1 thẻ trên điện thoại), trên điện thoại vuốt ngang được.
- [ ] Cuối trang chỉ có chữ **"Admin"** mờ, không có khung Admin hiện ra.

Nếu nút "Vào ôn tập" của bài nào không mở được: kiểm tra lại file `bai-on-tap/bai-N-....html` của bài đó đã được tải lên đúng chỗ, đúng tên file chưa.

## Bước 5 — Thêm bài mới sau này (không cần sửa code)

1. Tạo trang ôn tập của bài mới (file HTML), tải file đó vào thư mục `bai-on-tap/` trên GitHub (Add file → Upload files, chọn đúng thư mục `bai-on-tap/`).
2. Mở trang thư viện, bấm chữ **"Admin"** mờ ở cuối trang → nhập mật khẩu → giao diện Admin hiện ra.
3. Điền biểu mẫu: môn, lớp, chủ đề, học kì chỉ cần chọn trong danh sách; tên bài, số bài, nội dung gồm những gì; tên file thì chọn đúng file vừa tải lên ở bước 1 — link tự gắn theo tên file.
4. Bấm **"Thêm bài vào thư viện"** — thẻ bài mới tự hiện trong thư viện, thống kê và bộ lọc tự cập nhật.
5. Bấm **"Tải file danh-sach-bai.js đã cập nhật"** trong giao diện Admin, rồi lên GitHub: mở thư mục `assets/` → **Add file → Upload files** → chọn file `danh-sach-bai.js` vừa tải (GitHub sẽ ghi đè file cũ) → Commit.
6. Chỉ thay đúng 1 file này là học sinh thấy bài mới. Không phải mở hay sửa `index.html`.

Lưu ý: mật khẩu Admin chỉ là khóa giao diện đơn giản. Quyền đăng bài thật nằm ở tài khoản có quyền sửa repo GitHub — học sinh có mở được form cũng không đưa bài lên trang chung được nếu không có quyền sửa repo.
