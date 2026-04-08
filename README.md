# TikTok Tool

Ứng dụng Python (GUI) để tự động hóa thao tác TikTok theo danh sách tài khoản:
- Đăng nhập
- Like video
- Comment video
- Hỗ trợ xử lý CAPTCHA (auto/manual)

## Tính năng chính

- Giao diện desktop bằng `tkinter`.
- Chạy lần lượt nhiều tài khoản từ file `accounts.txt`.
- Tùy chọn bật/tắt Like và Comment.
- Tự nhận diện URL/ID video TikTok.
- Có chế độ `--self-test` để kiểm tra input an toàn (không mở browser).

## Cấu trúc project

- `main.py`: GUI app + CLI self-test.
- `tiktok_actions.py`: logic Selenium (login/like/comment/captcha).
- `captcha_solver.py`: tích hợp API OMO CAPTCHA.
- `local_solver.py`: hàm local solver thử nghiệm bằng OpenCV.
- `TikTokTool.spec`: cấu hình build bằng PyInstaller.

## Yêu cầu môi trường

- Windows + Python 3.10+ (khuyến nghị 3.11).
- Google Chrome đã cài trên máy.
- Các package trong `requirements.txt`.

## Cài đặt

1. Tạo môi trường ảo (khuyến nghị):
```powershell
python -m venv .venv
.venv\Scripts\activate
```

2. Cài dependencies:
```powershell
pip install -r requirements.txt
```

## Chuẩn bị file tài khoản

Tạo file `accounts.txt` theo format:

```txt
username1|password1
username2|password2
```

Mỗi dòng 1 tài khoản, ngăn cách bằng ký tự `|`.

## Chạy ứng dụng GUI

```powershell
python main.py
```

Trong giao diện:
- Chọn file tài khoản
- Nhập URL/ID video
- Nhập nội dung comment (nếu bật Comment)
- Bấm `BẮT ĐẦU`

## Chạy self-test (không mở browser)

```powershell
python main.py --self-test --accounts accounts.txt --video "https://www.tiktok.com/@user/video/1234567890" --comment "test"
```

Mục đích: kiểm tra format file account và input đầu vào.

## Biến môi trường hỗ trợ

- `AUTO_START=1`: tự bấm Start khi mở app.
- `CAPTCHA_MODE=manual|auto`: chế độ xử lý captcha (`auto` mặc định).
- `CAPTCHA_MANUAL_TIMEOUT_S=180`: thời gian chờ giải captcha thủ công.
- `MAX_CAPTCHA_RETRIES=15`: số lần thử giải captcha tự động.
- `CAPTCHA_DEBUG_DIR=./captcha_debug`: thư mục lưu ảnh debug captcha.

Ví dụ:
```powershell
$env:CAPTCHA_MODE="manual"
$env:CAPTCHA_MANUAL_TIMEOUT_S="240"
python main.py
```

## Build file `.exe` (tùy chọn)

```powershell
pyinstaller TikTokTool.spec
```

Output nằm trong thư mục `dist/`.

## Lưu ý quan trọng

- `captcha_solver.py` đang chứa API key hard-code. Nên thay key riêng trước khi dùng thật.
- `tiktok_actions.py` đang cố định `version_main=144` cho Chrome driver. Nếu Chrome máy bạn khác version, cần chỉnh lại.
- Hàm `close()` hiện đang giữ browser mở để debug, nên sau mỗi lần chạy có thể còn cửa sổ Chrome.
- Tự động hóa có thể vi phạm điều khoản TikTok và có rủi ro khóa tài khoản. Bạn tự chịu trách nhiệm khi sử dụng.

