# Cô Bé Phim cho Kodi và Android TV

Add-on Kodi và APK Android TV duyệt, phát phim từ Cô Bé Phim. Cả hai hỗ trợ cấu hình tên miền từ xa qua GitHub.

## Android TV 1.3.1 — sửa player và cập nhật APK

- [Tải APK Android TV 1.3.1](https://github.com/TNB88/cobephim-kodi/releases/tag/android-v1.3.1).
- Sửa cách đọc player mới, giữ chữ ký và kích hoạt của bản 1.3.0.
- Từ 1.3.1, app có thông báo cập nhật qua [android-update.json](android-update.json).
- Bản cũ cần cài 1.3.1 một lần. Những bản sau tăng versionCode, ký cùng khóa, đưa APK vào Release rồi cập nhật JSON.
- App chỉ tải khi người dùng đồng ý, kiểm tra checksum/package/chữ ký và dùng trình cài Android.
- [Hướng dẫn phát hành và giới hạn nguồn](ANDROID_UPDATE_GUIDE.txt).

## Đổi tên miền từ xa

Chỉ cần sửa `web_origin` trong [`config.json`](config.json), ví dụ:

```json
{
  "config_version": 2,
  "web_origin": "https://ten-mien-moi.example",
  "api_base": "https://api.example/api/v1",
  "embed_base": "https://api.example/embed/"
}
```

Kodi kiểm tra file cấu hình này khi add-on chạy. APK Android TV tải lại cấu hình khi có yêu cầu mới (tối đa một lần mỗi phút). Nếu GitHub tạm thời không truy cập được, cả hai dùng cấu hình mặc định đã đóng gói.

## Cài đặt

- Android TV: tải [APK 1.3.1](https://github.com/TNB88/cobephim-kodi/releases/download/android-v1.3.1/cobetv_1.3.1_playerfix_github.apk) rồi cài đè lên bản cùng package/chữ ký cũ. Không cần gỡ app; bản này giữ dữ liệu và có kênh cập nhật GitHub.
- Kodi: tải [`plugin.video.cobephim-1.3.1.zip`](downloads/plugin.video.cobephim-1.3.1.zip), sau đó vào Kodi → Tiện ích → Cài đặt từ tập tin zip. Danh sách phim bộ được xếp từ tập 1 tăng dần.

APK giữ nguyên cơ chế kích hoạt hiện có. Khi nguồn mặc định chỉ là trang nhúng hoặc không tương thích, app thử server khác của cùng tập có luồng HLS/MP4. Một số máy chủ có thể còn lỗi DNS hoặc không có nguồn native phù hợp.
