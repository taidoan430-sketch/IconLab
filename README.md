# IconLab — app icon riêng cho Phong
Ứng dụng SwiftUI miễn phí dành cho iPhone chạy iOS 18 trở lên (mục tiêu: iPhone XS, iOS 18.7.1).

## Quan trọng
- Không jailbreak, không khai thác lỗ hổng, không yêu cầu MDM, VPN, chứng chỉ root hay thông tin tài khoản.
- IconLab xuất hồ sơ `.mobileconfig` với các Web Clip có thể xóa, không thay đổi icon gốc, không tự cài hồ sơ.
- Các Web Clip sử dụng URL scheme/https. Việc mở đúng ứng dụng phụ thuộc iOS và app đích; không đảm bảo mọi URL mẫu sẽ hoạt động. Thử từng liên kết trước khi xuất. Nếu liên kết không mở được, thay bằng URL scheme do nhà cung cấp app xác nhận, hoặc bỏ icon đó.
- Icon mới có thể thiếu huy hiệu thông báo/long-press của app gốc và có thể chuyển qua trình duyệt tùy phiên bản iOS. Khung icon thực tế vẫn do iOS quyết định.
- Không sử dụng profile chưa kiểm tra, đặc biệt trên máy có app ngân hàng. Chỉ xuất/cài profile do chính m tạo. Không sửa icon ngân hàng và không tạo liên kết tới trang đăng nhập ngân hàng.
- Project chưa được compile trên macOS/iPhone thực tế: môi trường tạo mã là Linux, không có Xcode. Workflow bên dưới thực hiện build thật và báo lỗi nếu không build được. Gói này **không chứa file IPA đã biên dịch**.

## Cách build IPA không cần có Mac (GitHub Actions)
1. Giải nén IconLab_Source.zip. Tạo repository GitHub mới, có thể dùng private (quota Actions phụ thuộc tài khoản; runner macOS tính thời lượng).
2. Upload nội dung **bên trong thư mục IconLab** vào root repo. Phải thấy `project.yml`, `IconLab/`, `scripts/` và thư mục ẩn `.github/workflows/`. Dùng Git/GitHub Desktop để upload cả các tệp ẩn; không chỉ upload file ZIP.
3. Vào Actions → Build IconLab IPA → Run workflow (hoặc push lên nhánh main). Nếu GitHub hỏi enable Actions thì xác nhận.
4. Chờ job xanh. Mở workflow run → Artifacts → IconLab-IPA. Giải nén artifact lấy **IconLab-unsigned.ipa**.
5. Dùng SideStore/AltStore Classic hoặc Sideloadly để ký và cài file IPA lên iPhone với tài khoản Apple của m. Nếu được yêu cầu, bật Developer Mode theo hướng dẫn iOS. Không gửi Apple ID hoặc mật khẩu cho bất kỳ dịch vụ không tin cậy.
6. Lưu ý Apple ID miễn phí có giới hạn số ứng dụng và chữ ký thường cần gia hạn 7 ngày.

## Build trên Mac
Cài full Xcode hỗ trợ iOS 18 trở lên và XcodeGen (`brew install xcodegen`).
Chạy tại root repo: `bash scripts/build_ipa.sh`. Kết quả: `build/IconLab-unsigned.ipa`.
Để cài bằng Xcode trực tiếp: chạy `xcodegen generate`, mở `IconLab.xcodeproj`, chọn Team cá nhân và bundle ID duy nhất, chọn iPhone, Run.

## Sử dụng
1. Mở IconLab, tạo bộ giao diện hoặc chọn bộ Midnight.
2. Thêm app (danh sách mẫu; có thể nhập liên kết riêng).
3. Nhấn một icon để đổi màu, hình, biểu tượng hoặc ảnh. Nhấn giữ để xóa.
4. Có thể nhập ZIP ảnh PNG/JPEG/WebP (tối đa 30 MB, 100 ảnh; app chỉ đọc ảnh trong RAM, không giải nén đường dẫn vào hệ thống). Sau đó chọn ảnh trong màn hình chỉnh icon.
5. Nhấn Tạo .mobileconfig, rồi Chia sẻ / Lưu hồ sơ. 
6. Trên iPhone, mở hồ sơ do m tự tạo từ Files hoặc tải qua Safari/Mail (nếu Files không hiện trình cài). Vào Cài đặt → Hồ sơ đã tải về, hoặc Cài đặt chung → VPN & Quản lý thiết bị, chọn đúng cấu hình IconLab, kiểm tra nội dung chỉ là Web Clip, rồi cài thủ công.
7. Ẩn app gốc bằng **Xóa khỏi màn hình chính** (không chọn xóa ứng dụng) nếu thích. Gỡ hồ sơ IconLab để bỏ toàn bộ icon của bộ đó. Icon riêng cũng có thể xóa.

## Bản web offline
File IconLab_Web.html đi kèm là công cụ tạo bộ Web Clip trực tiếp từ trình duyệt máy tính, không chứa tài nguyên mạng. Có thể mở và thử không cần build IPA. Chuyển file .mobileconfig tự tạo sang iPhone, cài thủ công như bước trên.

## Mã nguồn
- IconLab/ThemeModel.swift: dữ liệu, render icon, đóng gói profile, import ZIP và lưu bộ icon cục bộ.
- IconLab/HomeView.swift: SwiftUI UI.
- scripts/build_ipa.sh: build thiết bị arm64 và đóng gói unsigned IPA.
- .github/workflows/build-ipa.yml: CI trên macOS.
- tests/check_source.py: kiểm tra tính nhất quán file, AppIcon, profile key và workflow (không thay thế compile).
Phụ thuộc mở ZIPFoundation 0.9.19 (MIT), tải tự động lúc build.
