# SMS Pro — Android app project

Ứng dụng Android giao diện tối, gồm:
- Soạn SMS và chuyển sang ứng dụng SMS mặc định để người dùng kiểm tra/xác nhận gửi.
- Phân loại số di động Việt Nam theo đầu số: Viettel, VinaPhone, MobiFone, Vietnamobile, Gmobile; số không khớp được ghi là Không xác định.
- Nhập nhiều số, mỗi số một dòng; quét và nhóm danh bạ khi người dùng cấp quyền.
- Mở Zalo, Facebook và trình soạn email trên điện thoại.

## Tạo APK trên đám mây (không cần cài Android Studio trên điện thoại)

Dự án đã kèm GitHub Actions workflow tại `.github/workflows/build-apk.yml`. Khi mã nguồn được đưa lên một repository GitHub, workflow sẽ tự biên dịch APK và lưu thành artifact tên `SMS-Pro-APK`.

Các bước thực hiện bằng điện thoại:
1. Đăng nhập GitHub trên trình duyệt và tạo repository mới, ví dụ `sms-pro`.
2. Đưa toàn bộ nội dung bên trong thư mục `SmsPro` lên repository, giữ nguyên cấu trúc thư mục (bao gồm thư mục ẩn `.github`).
3. Mở tab **Actions** của repository và chọn workflow **Build SMS Pro APK**.
4. Chọn **Run workflow**. Chờ trạng thái chuyển sang màu xanh.
5. Mở lần chạy vừa hoàn tất, kéo xuống **Artifacts**, tải `SMS-Pro-APK` về điện thoại và giải nén.
6. Mở `app-debug.apk` để cài. Android có thể yêu cầu cho phép cài ứng dụng từ nguồn này.

Nếu GitHub không hiện workflow, kiểm tra đã tải cả thư mục ẩn `.github/workflows` lên repository chưa.

## Build local

Yêu cầu JDK 17, Gradle 8.7 và Android SDK Platform 35. Chạy `gradle assembleDebug` tại thư mục dự án.

## Giới hạn cần biết

- Phân loại nhà mạng dựa trên đầu số gốc, chỉ là ước lượng. Chuyển mạng giữ số (MNP) có thể khiến nhà mạng hiện tại khác với kết quả.
- Ứng dụng không đọc dữ liệu tài khoản Zalo/Facebook và không tự động gửi hàng loạt. SMS được chuyển sang ứng dụng nhắn tin mặc định để người dùng duyệt và xác nhận.
