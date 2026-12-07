# Đưa Trang ôn tập chung lên GitHub Pages — từng bước

Gói này là bản mới nhất của Trang ôn tập chung (đã có carousel lướt ngang, thẻ bài hình chữ nhật ngang, nút "Admin" mờ ở góc dưới, form thêm bài, thống kê theo học kì).

## Gói gồm những gì

```
index.html                              ← Trang ôn tập chung (trang chính)
assets/
  hero-library.webp                     ← Hình minh họa phần giới thiệu
  bai-10-thumb.jpg                      ← Hình bìa thẻ Bài 10 (bản chính)
  bai-10-thumb.webp                     ← Hình bìa thẻ Bài 10 (dự phòng)
  danh-sach-bai.js                      ← DANH SÁCH BÀI — trang tự vẽ thẻ từ file này
bai-on-tap/
  bai-10-bao-ve-thong-tin.html          ← Trang ôn tập Bài 10
  assets/
    hero.webp                           ← Hình minh họa của trang Bài 10 (đừng quên file này)
HUONG-DAN-GITHUB.md                     ← File hướng dẫn này
```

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
- [ ] Hình minh họa phần giới thiệu hiện đầy đủ, 3 nhãn Tin học / Công nghệ / 1 bài đang sẵn sàng nằm gọn trên hình.
- [ ] Thống kê hiện: Tổng số bài 1, Học kì I 0, Học kì II 1.
- [ ] Thẻ Bài 10 hiện hình bìa, 4 nhãn Tin học / Lớp 3 / Chủ đề 4 / Học kì II, nút **"Vào ôn tập Bài 10"** bấm được và mở ra trang ôn tập Bài 10 (thẻ nhớ, trắc nghiệm, trò chơi).
- [ ] Bấm mũi tên trái/phải để lướt thẻ, trên điện thoại vuốt ngang được.
- [ ] Cuối trang chỉ có chữ **"Admin"** mờ, không có khung Admin hiện ra.

Nếu nút "Vào ôn tập Bài 10" không mở được: kiểm tra lại file `bai-on-tap/bai-10-bao-ve-thong-tin.html` và `bai-on-tap/assets/hero.webp` đã được tải lên đúng chỗ chưa.

## Bước 5 — Thêm bài mới sau này (không cần sửa code)

1. Tạo trang ôn tập của bài mới (file HTML), tải file đó vào thư mục `bai-on-tap/` trên GitHub (Add file → Upload files, chọn đúng thư mục `bai-on-tap/`).
2. Mở trang thư viện, bấm chữ **"Admin"** mờ ở góc dưới cùng → nhập mật khẩu → giao diện Admin hiện ra.
3. Điền biểu mẫu: môn, lớp, chủ đề, học kì chỉ cần chọn trong danh sách; tên bài, số bài, nội dung gồm những gì; tên file thì chọn đúng file vừa tải lên ở bước 1 — link tự gắn theo tên file.
4. Bấm **"Thêm bài vào thư viện"** — thẻ bài mới tự hiện trong thư viện, thống kê và bộ lọc tự cập nhật.
5. Bấm **"Tải file danh-sach-bai.js đã cập nhật"** trong giao diện Admin, rồi lên GitHub: mở thư mục `assets/` → **Add file → Upload files** → chọn file `danh-sach-bai.js` vừa tải (GitHub sẽ ghi đè file cũ) → Commit.
6. Chỉ thay đúng 1 file này là học sinh thấy bài mới. Không phải mở hay sửa `index.html`.

Lưu ý: mật khẩu Admin chỉ là khóa giao diện đơn giản. Quyền đăng bài thật nằm ở tài khoản có quyền sửa repo GitHub — học sinh có mở được form cũng không đưa bài lên trang chung được nếu không có quyền sửa repo.
