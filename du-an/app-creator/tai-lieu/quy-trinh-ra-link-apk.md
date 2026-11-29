# Quy trình chuẩn: từ mã nguồn đến link tải APK

Áp dụng cho mọi app trong dự án "App Creator" (mẫu gốc: kho `luyen-noi`, `tro-ly-qlda`).

## Điều kiện một lần (đã xong 29/11/2026)
- Ứng dụng **Claude** trên GitHub có quyền **All repositories**. Mọi kho mới tạo đều tự có quyền ghi.

## Claude tự làm cho mỗi app mới
1. Tạo kho công khai trên tài khoản `dung56xd4nuce-ship-it`.
2. Bật GitHub Pages (Source: GitHub Actions) trước lần đẩy mã đầu tiên.
3. Cấu trúc kho: `app/index.html` (app web một file), `android/` (vỏ WebView), `.github/workflows/build.yml` (dựng APK, đăng Releases), `.github/workflows/pages.yml` (bản web iPhone). Khóa ký: secret `KEYSTORE_B64`; chưa có thì ký khóa tạm.
4. Đẩy mã lên `main` → APK tại `https://github.com/dung56xd4nuce-ship-it/<tên-kho>/releases/latest/download/<TenApp>.apk`; web iPhone tại `https://dung56xd4nuce-ship-it.github.io/<tên-kho>/`.
5. Kiểm thử trên giả lập Pixel và iPhone trước khi gửi link.

## App đã phát hành
| App | Kho | APK |
|---|---|---|
| Luyện nói | luyen-noi | releases/latest/download/LuyenNoi.apk |
| Trợ lý QLDA | tro-ly-qlda | releases/latest/download/TroLyQLDA.apk |
| Giọng Vang | giong-vang | releases/latest/download/GiongVang.apk |

## Lưu ý máy Xiaomi
- Cài APK ngoài Play: cho phép "Cài đặt ứng dụng không rõ nguồn gốc".
- App có nhắc việc/chạy nền: bật "Tự khởi chạy" và bỏ giới hạn pin.
