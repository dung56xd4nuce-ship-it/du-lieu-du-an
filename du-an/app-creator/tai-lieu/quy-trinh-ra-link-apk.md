# Quy trình chuẩn: từ mã nguồn đến link tải APK

Áp dụng cho mọi app trong dự án "App Creator" (mẫu gốc: kho `luyen-noi`, `tro-ly-qlda`).

## Điều kiện một lần (đã xong 29/11/2026)
- Ứng dụng **Claude** trên GitHub có quyền **All repositories** (GitHub → Settings → Applications → Claude → Configure → Repository access). Mọi kho mới tạo đều tự có quyền ghi, không phải cấp lại từng kho.
- Claude không được tự đổi cài đặt này (hệ thống chặn tự nâng quyền); nếu sau này bị thu hồi, người dùng phải tự bật lại.
- Để đẩy mã từ phiên làm việc, Claude phải thêm kho vào phiên bằng công cụ add_repo (access: push) trước khi `git push`; nếu không proxy trả lỗi 403.

## Claude tự làm cho mỗi app mới, không hỏi xác nhận
1. Tạo kho công khai trên tài khoản `dung56xd4nuce-ship-it` qua Chrome (github.com/new), tên kho viết thường có gạch ngang.
2. **Trước lần đẩy mã đầu tiên**: bật GitHub Pages (Settings → Pages → Source: **GitHub Actions**). Nếu đẩy trước, workflow web chạy lỗi và phải bấm "Run workflow" thủ công trên trang Actions.
3. Cấu trúc kho:
   - `app/index.html`: toàn bộ app web (một file), kèm `manifest.webmanifest`, icon 180/192/512/maskable-512.
   - `android/`: `AndroidManifest.xml`, `res/`, `src/` (vỏ WebView + AndroidBridge).
   - `app/keystore.b64`: khóa ký riêng cho từng app (tạo bằng keytool, mật khẩu `android`). **Từ app Giọng Vang (29/11/2026): hệ thống chặn Claude đẩy khóa ký lên kho công khai.** Cách thay thế: workflow đọc khóa từ secret `KEYSTORE_B64` của kho; chưa có secret thì ký bằng khóa tạm mỗi lần dựng (cập nhật APK phải gỡ bản cũ, mất dữ liệu trong app). Người dùng tự thêm secret nếu muốn cập nhật đè.
   - `.github/workflows/build.yml`: dựng APK bằng aapt2/javac/d8/apksigner có sẵn trên máy GitHub, không dùng Gradle (~20-30 giây); đăng lên Releases với `make_latest: true`.
   - `.github/workflows/pages.yml`: đăng bản web iPhone (chỉ chép file web, không chép khóa ký).
4. Đẩy mã lên `main` bằng git từ phiên làm việc → APK tự có tại link cố định:
   `https://github.com/dung56xd4nuce-ship-it/<tên-kho>/releases/latest/download/<TenApp>.apk`
   Bản web iPhone: `https://dung56xd4nuce-ship-it.github.io/<tên-kho>/`
5. Kiểm thử trước khi gửi link: chạy luồng người dùng trên trình duyệt giả lập Pixel (Android) và iPhone, chụp màn hình.
6. Kiểm tra trang Actions báo "completed successfully", rồi gửi người dùng link APK + link web iPhone. Không giải trình dài.

## App đã phát hành
| App | Kho | APK |
|---|---|---|
| Luyện nói | luyen-noi | releases/latest/download/LuyenNoi.apk |
| Trợ lý QLDA | tro-ly-qlda | releases/latest/download/TroLyQLDA.apk |
| Giọng Vang | giong-vang | releases/latest/download/GiongVang.apk |
| Lộ Trình Ảo | lo-trinh-ao | releases/latest/download/LoTrinhAo.apk |

## Ghi chú kỹ thuật dùng lại được
- Giọng Vang: vỏ Android có cầu nối đọc tiếng Việt (`AndroidBridge.speak/ttsReady/stopSpeak`, dùng TextToSpeech của máy, cần khối `<queries>` TTS_SERVICE trong manifest). Mã nguồn tách `src/head.html`, `src/ui.js`, `dsp.js`, ghép bằng `./build.sh`.
- Giọng đọc mẫu tiếng Việt (Giọng Vang, 30/11/2026): giọng máy trên điện thoại đọc sai dấu nên app dùng file thu sẵn. CI chạy `tools/gen-audio.sh`: edge-tts giọng `vi-VN-HoaiMyNeural` (phải dùng bản edge-tts mới nhất, bản cũ bị Microsoft trả 403), dự phòng Piper `vi_VN-vais1000-medium`; sau đó `tools/fix_tone.py` (Praat) nắn các tiếng dấu hỏi bị đọc thành đi xuống, `tools/check_tone.js` in tỉ lệ đúng dấu vào log. Danh sách câu sinh từ `src/lessons.js`, tên file = mã băm của câu.
- Kiểm thử micro tự động: Chrome với `--use-fake-device-for-media-stream --use-file-for-fake-audio-capture=<file.wav>%noloop`.
- Lộ Trình Ảo (30/11/2026): app giả vị trí — KHÔNG làm thuần web được (web chỉ đọc GPS, không bơm được). Vỏ WebView + giao diện web Leaflet/OpenStreetMap; service gốc `MockLocationService` gọi `LocationManager.setTestProviderLocation` bơm vào GPS/Network/fused mỗi giây (foreground service, chạy nền). Người dùng phải tự bật Tùy chọn nhà phát triển và chọn app làm "Ứng dụng vị trí mô phỏng". Build không dùng androidx (chỉ android.jar): dùng `Activity.requestPermissions/checkSelfPermission` trực tiếp, không `ActivityCompat`. Chế độ: đứng yên + lang thang ngẫu nhiên trong bán kính theo thời gian. iPhone không chạy được chức năng này.

## Lưu ý máy Xiaomi
- Cài APK ngoài Play: cho phép "Cài đặt ứng dụng không rõ nguồn gốc" cho trình duyệt.
- App có nhắc việc/chạy nền: bật "Tự khởi chạy" và bỏ giới hạn pin.
- App giả vị trí: bật Tùy chọn nhà phát triển → "Chọn ứng dụng vị trí mô phỏng" → chọn app.
