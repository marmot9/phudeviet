# Udemy Live Translator (EN → VI Real-Time Audio Subtitle App)

Ứng dụng Android (Kotlin, Android 10+ / API 29+) hỗ trợ dịch âm thanh tiếng Anh sang phụ đề tiếng Việt nổi (floating overlay) theo thời gian thực khi học các khoá học trên **Udemy Business**.

## Tính năng chính
1. **Phụ đề nổi (Floating Overlay)**: Hiển thị phụ đề tiếng Việt (và tùy chọn song ngữ Anh - Việt) đè lên trên app Udemy Business, có thể kéo thả vị trí, tạm dừng hoặc đóng nhanh.
2. **2 chế độ thu âm**:
   - **Âm thanh nội bộ (`AudioPlaybackCapture`)**: Thu trực tiếp âm thanh phát ra từ app mà không lẫn tạp âm bên ngoài (Android 10+).
   - **Microphone (Dự phòng cho DRM)**: Tự động cảnh báo nếu khóa học Udemy Business bật bảo vệ DRM (`allowAudioPlaybackCapture="false"` hoặc Widevine) làm luồng nội bộ bị im lặng, cho phép chuyển sang thu qua micro (loa ngoài).
3. **2 bộ máy dịch thuật**:
   - **Gemini Audio API (`gemini-2.5-flash`)**: Gửi từng đoạn âm thanh WAV (cắt theo khoảng lặng VAD) lên Gemini để nhận diện + dịch thuật ngữ chuyên ngành IT/kinh doanh trong 1 lượt gọi duy nhất. Hoạt động với cả Âm thanh nội bộ và Micro.
   - **Offline / Miễn phí (Android SpeechRecognizer + Google ML Kit)**: Không cần API key, dịch ngoại tuyến sau khi tải gói ngôn ngữ Anh–Việt (~30MB). Hoạt động ở chế độ Micro.

## Cách tạo file `.apk` để cài lên điện thoại

### Cách 1: Build tự động trên GitHub (Không cần cài Android Studio)
1. Giải nén file `.zip` này và đẩy toàn bộ thư mục lên một repository GitHub (có thể để Private).
2. Vào tab **Actions** trên GitHub → chọn workflow **Build Android APK** → bấm **Run workflow**.
3. Sau khoảng 2–3 phút, tải file `UdemyLiveTranslator-debug-apk` ở mục **Artifacts**, giải nén lấy `app-debug.apk` và cài lên điện thoại Android.

### Cách 2: Build bằng Android Studio trên máy tính
1. Cài đặt **Android Studio** (JDK 17, Android SDK 34).
2. Giải nén file `.zip`, chọn **File → Open** và mở thư mục `UdemyLiveTranslator`.
3. Chờ Gradle Sync hoàn tất, chọn **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Lấy file APK tại `app/build/outputs/apk/debug/app-debug.apk`.

## Hướng dẫn sử dụng
1. Mở app **Udemy Live Translator** trên điện thoại.
2. Cấp các quyền cần thiết: **Hiển thị trên ứng dụng khác (Overlay)**, **Micro**, và **Thông báo** (Android 13+).
3. Chọn chế độ:
   - Nếu dùng **Gemini Audio API**: dán Gemini API Key (tạo tại Google AI Studio) → chọn **Âm thanh nội bộ** (hoặc **Micro**).
   - Nếu dùng **Offline miễn phí**: chọn **Offline (ML Kit)** (dùng với Micro).
4. Bấm **Bắt đầu dịch nổi**, đồng ý quyền ghi âm màn hình (nếu chọn Âm thanh nội bộ), sau đó mở **Udemy Business** và phát bài giảng.
