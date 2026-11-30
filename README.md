# Duy Nhất Pro — Trung Tâm Nhạc & Giải Trí Độc Lập

Gói mã nguồn sẵn sàng chạy trực tiếp trên **GitHub Pages** (hoặc **Cloudflare Pages**), không cần máy chủ trung gian hay cầu nối.

## Cách đưa lên GitHub Pages (3 bước)
1. Tạo một repository mới trên GitHub (chọn chế độ **Public**), ví dụ `duy-nhat-pro`.
2. Giải nén tệp `duy-nhat-pro-github.zip` và tải toàn bộ tệp bên trong (`index.html`, `manifest.json`, `.nojekyll`, `README.md`) lên nhánh `main` (chọn **Add file → Upload files → Commit changes**).
3. Vào **Settings → Pages**:
   - Mục **Source**: chọn `Deploy from a branch`.
   - Mục **Branch**: chọn `main` và thư mục `/ (root)`, rồi nhấn **Save**.
4. Chờ khoảng 1–2 phút và mở đường dẫn `https://<ten-github-cua-ban>.github.io/<ten-repo>/`.

## Tính năng chính
- **Nhạc YouTube:** Phát trực tiếp trong ứng dụng (đã cấu hình `referrerpolicy="strict-origin-when-cross-origin"` khắc phục lỗi 153 khi chạy trên HTTPS), tìm kiếm, lọc thể loại, dán link YouTube, Yêu thích và Playlist.
- **Radio VOV & FM:** Phát trực tiếp các luồng VOV1, VOV2, VOV3, VOV Giao thông, VOH FM và thêm kênh `.m3u8`/`.mp3` tùy chỉnh.
- **Xem Phim & Tivi VTV:** Xem các nội dung giải trí, VTV24 hoặc dán luồng IPTV `.m3u8` trực tiếp.
- **Nhạc & Video Máy:** Phát tệp MP3/WAV/MP4 từ thiết bị hoàn toàn ngoại tuyến, kèm âm thanh thư giãn tích hợp, Hẹn giờ tắt nhạc, Màn Hình Chờ và Chế Độ Đêm.
