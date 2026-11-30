# CCNA Pocket: bản APK (offline)

Gói này đã chứa sẵn app giao diện v4, học hoàn toàn offline, kể cả phần Mạng 3D. Không cần cài Android Studio: để GitHub tự build APK.

## Cách 1: GitHub build giúp bạn

1. Đăng nhập github.com, tạo repository mới (Private cũng được), ví dụ `ccna-pocket`.
2. Giải nén file zip này và đưa TOÀN BỘ nội dung lên repository, gồm cả thư mục `android` và thư mục ẩn `.github`.
   - Dùng git: `git init`, `git add .`, `git commit -m "init"`, `git branch -M main`, `git remote add origin <địa chỉ repo>`, `git push -u origin main`.
   - Hoặc kéo thả trên web (Add file > Upload files). Nếu Windows không hiện `.github`, bật View > Show > Hidden items.
3. Vào tab **Actions**, workflow **Build APK** tự chạy (hoặc bấm Run workflow). Mất khoảng 5 đến 10 phút, có dấu tích xanh là xong.
4. Mở lần chạy đó, kéo xuống **Artifacts**, tải `ccna-pocket-apk`, giải nén ra `CCNA-Pocket.apk`.
5. Chép sang điện thoại, mở file, cho phép "Cài đặt từ nguồn không xác định" khi được hỏi.

Muốn có link tải cố định: gắn tag, ví dụ `git tag v1.1 && git push origin v1.1`. APK sẽ tự đính kèm vào mục Releases.

## Cách 2: build bằng Android Studio

1. Cài Node.js 20 và Android Studio (JDK 17).
2. Trong thư mục này chạy `npm install` rồi `npx cap sync android`.
3. Chạy `npx cap open android`, chọn Build > Build Bundle(s)/APK(s) > Build APK(s).

## Có gì trong app

- Giao diện v4 (kệ sách, bài học, ôn tập, sơ đồ, Mạng 3D, lab, subnet, tiến độ). Font và thư viện 3D nhúng sẵn, không gọi mạng.
- Nút Back của Android: đóng ảnh phóng to, về từ bài học hoặc lab, về trang Học, rồi mới thoát app.
- Thanh trạng thái đổi màu theo giao diện sáng/tối.
- Biểu tượng ba gáy sách, màn chờ có chế độ sáng và tối.
- Tên gói `com.ccna.pocket`, phiên bản 1.1, hỗ trợ Android 5.1 trở lên.

## Cập nhật nội dung sau này

Thay `www/index.html` bằng bản mới (đổi tên từ `ccna-pocket-offline.html`), commit và push. Actions sẽ build lại. Nếu muốn app cài đè lên bản cũ, tăng `versionCode` và `versionName` trong `android/app/build.gradle`.

## Dữ liệu học

Tiến độ, điểm, câu sai và mạng 3D tự dựng lưu trong bộ nhớ của app. Gỡ app là mất dữ liệu.

## Lưu ý

Đây là bản debug, dùng cá nhân thoải mái. Muốn đưa lên Google Play thì phải ký (sign) bản release.
