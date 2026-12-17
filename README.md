# Chúc thi tốt · Nguyễn Thị Thiên Thơ

Trang web lời chúc (HTML/CSS/JS thuần, một file `index.html`), hiển thị tốt trên điện thoại.

Trình tự: hồng bao → mở thư → trang chào (đếm ngược TOCFL) → 4 câu thơ, mỗi câu một khung ảnh → trọn bài thơ trên cuộn giấy → khung hình may mắn → đề tên lên bảng vàng (kim bảng đề danh).
Mặt trời đỏ mọc dần sau núi mực theo từng trang. Chạm vào màn hình sẽ có gợn sáng vàng. Nhạc nền là file `audio/nhac-nen.mp3` (phát lặp lại).

## Đưa lên GitHub Pages
1. Tạo repo mới, upload **toàn bộ nội dung bên trong thư mục này** (`index.html` phải nằm ở gốc repo, kèm các thư mục `image/`, `font/`, `audio/`).
2. Settings → Pages → Source: Deploy from a branch → nhánh `main`, thư mục `/ (root)` → Save.
3. Đợi 1–2 phút, link sẽ là `https://<tên-github>.github.io/<tên-repo>/`

## Sửa nhanh (mở `index.html`, tìm mục `CONFIG`)
- `fullName`: tên người nhận. `examDate`: ngày thi (đếm ngược tự tính theo ngày người xem mở).
- `from`: tên người gửi, hiện ở cuối thư (để trống thì ẩn). Hoặc không cần sửa file: thêm `?from=Tên` vào cuối link.
- Bốn câu thơ nằm trong mảng `POEM` (cùng file).

## Ảnh
8 ảnh nằm trong `image/` (`tho-1.jpg` … `tho-8.jpg`, đã nén còn khoảng 100KB/ảnh). Muốn đổi, thay file giữ nguyên tên.

## Nhạc nền
Đang dùng file `audio/nhac-nen.mp3` (phát lặp lại, nhỏ dần lên khi người xem chạm hồng bao). Muốn đổi bài: thay file trong `audio/` (giữ tên `nhac-nen.mp3`) hoặc sửa `musicUrl` trong `CONFIG`.
Trình duyệt (nhất là iPhone) chỉ phát nhạc sau khi người xem chạm vào trang, nên nhạc bắt đầu ở lần chạm hồng bao. Nút loa ở góc phải để tắt/bật.
