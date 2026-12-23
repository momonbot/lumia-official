# Lumia

App Mac làm video dọc (TikTok, 1080 x 1920) hàng loạt: làm mịn da, chỉnh màu, tự viết label theo lời nói, phụ đề, thêm tiếng, hook mở đầu và disclaimer.

**[Tải bản mới nhất](https://github.com/momonbot/lumia-official/releases/latest/download/Lumia.zip)**

## Cần có

Mac chip Apple (M1 trở lên), macOS 15 trở lên.

## Cài

1. Tải `Lumia.zip`, giải nén, kéo **Lumia** vào thư mục Applications.
2. Mở Lumia. App chưa có chữ ký của Apple nên lần đầu macOS sẽ chặn.
3. Vào System Settings, Privacy & Security, kéo xuống, bấm **Open Anyway**.

Có bản mới thì trong app hiện nút Cập nhật, bấm là xong.

## Riêng tư

Hình của video không rời khỏi máy. Khi dùng AI viết label, chỉ lời nói dạng chữ và tên thư mục con được gửi đi. Khi chọn nghe bằng Cloudflare, tiếng của video được gửi lên Cloudflare.

## Thành phần của bên khác

FFmpeg 9.1 (LGPL 2.1, [mã nguồn](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz)), MediaPipe (Apache 2.0), Whisper (MIT), phông Be Vietnam Pro (OFL). Giấy phép nằm trong app, ở `Contents/Resources/tai-nguyen`.
