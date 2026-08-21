# Hướng dẫn chạy Udemy Downloader trên Windows (ổ E:)

Tài liệu tổng hợp cách cài đặt, cấu hình và dùng tool tải khóa học Udemy trên Windows.

> **Lưu ý:** Tải khóa học có thể vi phạm Terms of Service của Udemy. Chỉ dùng với khóa học bạn có quyền truy cập. Video DRM cần có Key ID / Key hợp lệ trong `keyfile.json`.

---

## 1. Yêu cầu hệ thống

Cần cài và thêm vào **PATH**:

| Tool | File cần có | Link tải |
|------|-------------|----------|
| Python 3.10–3.12 | `python.exe` | https://www.python.org/downloads/ |
| ffmpeg | `ffmpeg.exe`, `ffprobe.exe` | https://github.com/yt-dlp/FFmpeg-Builds/releases/tag/latest → `ffmpeg-master-latest-win64-gpl.zip` |
| aria2 | `aria2c.exe` | https://github.com/aria2/aria2/releases/latest → `aria2-*-win-64bit-*.zip` |
| shaka-packager | `shaka-packager.exe` | https://github.com/shaka-project/shaka-packager/releases/latest → `packager-win-x64.exe` (đổi tên) |

---

## 2. Cài công cụ hệ thống (ổ E:)

### 2.1. Tạo thư mục

```powershell
New-Item -ItemType Directory -Force -Path E:\Tools\ffmpeg, E:\Tools\aria2, E:\Tools\shaka-packager
```

Cấu trúc đích:

```text
E:\Tools\
  ffmpeg\
    ffmpeg.exe
    ffprobe.exe
  aria2\
    aria2c.exe
  shaka-packager\
    shaka-packager.exe
```

### 2.2. ffmpeg

1. Tải `ffmpeg-master-latest-win64-gpl.zip`
2. Giải nén, lấy `ffmpeg.exe` và `ffprobe.exe` trong thư mục `bin`
3. Copy vào `E:\Tools\ffmpeg\`

### 2.3. aria2

1. Tải bản Windows 64-bit
2. Copy `aria2c.exe` vào `E:\Tools\aria2\`

### 2.4. shaka-packager

1. Tải `packager-win-x64.exe`
2. **Đổi tên** thành `shaka-packager.exe` (bắt buộc — tool gọi đúng tên này)
3. Đặt vào `E:\Tools\shaka-packager\`

### 2.5. Thêm PATH

1. `Win` → gõ **environment** → **Edit the system environment variables**
2. **Environment Variables…** → chọn **Path** → **Edit…** → **New**
3. Thêm:

```text
E:\Tools\ffmpeg
E:\Tools\aria2
E:\Tools\shaka-packager
```

4. OK hết → **đóng rồi mở lại** PowerShell

### 2.6. Kiểm tra

```powershell
ffmpeg -version
ffprobe -version
aria2c --version
shaka-packager --version

where.exe ffmpeg
where.exe aria2c
where.exe shaka-packager
```

Nếu lỗi `'shaka-packager' is not recognized`:

- Chưa đổi tên file thành `shaka-packager.exe`
- Chưa thêm đúng PATH
- Chưa mở lại PowerShell sau khi sửa PATH

---

## 3. Clone source + cài Python packages

```powershell
cd E:\
mkdir Projects -Force
cd E:\Projects

git clone https://github.com/phong0168/udemy-downloader.git
cd E:\Projects\udemy-downloader

python -m venv .venv
.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

Nếu bị chặn script PowerShell:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

---

## 4. Cấu hình

```powershell
cd E:\Projects\udemy-downloader
Copy-Item .env.sample .env
Copy-Item keyfile.example.json keyfile.json
```

### 4.1. File `.env`

```env
UDEMY_BEARER=token_cua_ban
```

- Dùng Bearer: điền token vào đây
- Dùng cookie (`--browser file` / `--browser chrome`): **comment hoặc xóa** dòng Bearer

```env
# UDEMY_BEARER=
```

> Có Bearer trong `.env` thì tool **ưu tiên Bearer** và **bỏ qua** `--browser`.

### 4.2. Lấy Bearer Token (Chrome)

1. Login đúng portal (ví dụ `https://phonguio0168.udemy.com`)
2. F12 → **Network** → reload trang khóa học
3. Chọn 1 request API → **Headers**
4. Tìm `Authorization: Bearer ...` → copy phần token
5. Dán vào `.env`

> Token Business phải lấy từ portal `xxx.udemy.com`, không lấy từ `www.udemy.com`.

### 4.3. Cookie

- **Cookie header** trong DevTools đúng là cookie, nhưng tool này thường không cần copy tay chuỗi đó
- Cách dùng cookie với tool:
  - `--browser chrome` / `edge` / `firefox`: tự đọc cookie trình duyệt
  - `--browser file`: đọc file `cookies.txt` (Netscape) đặt cạnh `main.py`

### 4.4. `keyfile.json` (chỉ cần khi có DRM)

Định dạng:

```json
{
  "key_id_o_day": "key_o_day",
  "kid_khac": "key_khac"
}
```

- Bên trái = Key ID (KID)
- Bên phải = Key tương ứng
- Khóa **không DRM** → không cần `keyfile.json`
- Thường mỗi video DRM có cặp KID/Key riêng (đôi khi vài video dùng chung)
- File `.prd` / `.wvd` **không** được project này tự dùng để lấy key

---

## 5. Lệnh chạy thường dùng

Luôn kích hoạt venv trước:

```powershell
cd E:\Projects\udemy-downloader
.\.venv\Scripts\Activate.ps1
```

### 5.1. Lệnh chuẩn (Business + cookie file + vietsub + assets)

```powershell
python main.py -c "https://phonguio0168.udemy.com/course/TEN-KHOA-HOC" --subscription-course --browser file --download-assets --download-captions -l vi -o "E:\UdemyDownloads"
```

### 5.2. Dùng Bearer (không dùng `--browser`)

```powershell
python main.py -c "https://phonguio0168.udemy.com/course/TEN-KHOA-HOC" --subscription-course --download-assets --download-captions -l vi -o "E:\UdemyDownloads"
```

### 5.3. Chỉ xem thông tin khóa học

```powershell
python main.py -c "URL" --subscription-course --browser file --info
```

### 5.4. Log chi tiết

```powershell
python main.py -c "URL" --subscription-course --browser file --download-captions -l vi -o "E:\UdemyDownloads" --log-level DEBUG
```

Log file nằm tại:

```text
E:\Projects\udemy-downloader\logs\
```

### 5.5. Tải / tải lại một chương

```powershell
python main.py -c "URL" --subscription-course --browser file --download-assets --download-captions -l vi -o "E:\UdemyDownloads" --chapter "15"
```

Nhiều chương:

```powershell
--chapter "2"
--chapter "2,3,5"
--chapter "2-10"
--chapter "2-99"
```

### 5.6. Chỉ tải tài liệu đính kèm

```powershell
python main.py -c "URL" --subscription-course --browser file --skip-lectures --download-assets -o "E:\UdemyDownloads"
```

### 5.7. Tải tiếp khi chưa xong

Chạy lại **đúng lệnh cũ**. Tool tự skip bài đã có (`already downloaded, skipping...`).

Không cần xóa toàn bộ. Chỉ xóa thư mục chương/bài khi muốn **tải lại từ đầu** phần đó.

---

## 6. Ý nghĩa một số option

| Option | Công dụng |
|--------|-----------|
| `-c URL` | URL khóa học |
| `--subscription-course` | Đánh dấu khóa Business / subscription |
| `--browser file` | Dùng `cookies.txt` |
| `--browser chrome` | Đọc cookie Chrome |
| `--download-captions` | Tải phụ đề |
| `-l vi` | Phụ đề tiếng Việt (tool tự đổi VTT → SRT) |
| `-l all` | Tải mọi ngôn ngữ phụ đề |
| `--download-assets` | Tải file đính kèm |
| `--skip-lectures` | Không tải video |
| `-q 720` | Chọn chất lượng (không ghi = cao nhất) |
| `-o "E:\UdemyDownloads"` | Thư mục output |
| `--chapter "15"` | Chỉ tải chương chỉ định |
| `--log-level DEBUG` | Log chi tiết |
| `--info` | Chỉ in thông tin, không tải |
| `-n` / `--continue-lecture-numbers` | Đánh số bài liên tục (không phải resume) |

---

## 7. Tài liệu / assets

| Loại | Kết quả với `--download-assets` |
|------|----------------------------------|
| File / Source code / PDF… có link tải trực tiếp | Tải về máy |
| External link (CodeSandbox, GitHub, Drive…) | Chỉ lưu link (`.url` / `external-links.txt`), **không** tải nội dung bên trong |

---

## 8. Xử lý lỗi thường gặp

### 8.1. `shaka-packager is not recognized`

- Đổi tên `packager-win-x64.exe` → `shaka-packager.exe`
- Thêm `E:\Tools\shaka-packager` vào PATH
- Mở lại PowerShell

### 8.2. `You do not have permission` / `Failed to find the course`

- Auth sai hoặc không có quyền khóa học
- Business: dùng cookie **hoặc** Bearer đúng portal
- Không dùng đồng thời Bearer (`.env`) + `--browser` nếu Bearer sai
- Kiểm tra đã login / đã enroll khóa học chưa

### 8.3. `Unable to get key for cookie decryption` (Chrome)

Chrome mới thường khiến `browser_cookie3` giải mã cookie thất bại.

Cách xử lý:

1. Đóng hết Chrome rồi thử lại
2. Dùng Bearer từ portal Business
3. Hoặc export `cookies.txt` rồi dùng `--browser file`

### 8.4. Treo lâu ở `Downloading data page 2/4`

Không bình thường nếu > ~5–10 phút. Nhấn `Ctrl + C`, chạy lại kèm `--log-level DEBUG`, hoặc đổi sang Bearer mới.

### 8.5. `Audio key not found for <kid>` / `Video key not found`

Video có DRM. Thêm đúng cặp vào `keyfile.json`:

```json
{
  "fd820317dd63460d8ba64c5c1a67b353": "KEY_TUONG_UNG"
}
```

Video DRM có thể cần cả KID audio và KID video.

### 8.6. `Keyfile not found!`

Chỉ cảnh báo. Khóa không DRM vẫn chạy được. Khóa DRM thì cần `keyfile.json`.

---

## 9. Checklist nhanh trước khi tải

1. `ffmpeg`, `aria2c`, `shaka-packager` chạy được trong PowerShell mới
2. Đã `Activate.ps1` venv
3. Chọn **một** cách auth:
   - Bearer trong `.env`, **không** dùng `--browser`
   - hoặc `--browser file` + `cookies.txt`, **không** để Bearer trong `.env`
4. URL đúng portal Business (nếu là Business)
5. Có DRM → đã điền `keyfile.json`
6. Output: `-o "E:\UdemyDownloads"`

---

## 10. Câu lệnh mẫu sẵn dùng

```powershell
cd E:\Projects\udemy-downloader
.\.venv\Scripts\Activate.ps1

# Tải full (cookie file)
python main.py -c "https://phonguio0168.udemy.com/course/TEN-KHOA-HOC" --subscription-course --browser file --download-assets --download-captions -l vi -o "E:\UdemyDownloads"

# Tải lại / tiếp tục chương 15
python main.py -c "https://phonguio0168.udemy.com/course/TEN-KHOA-HOC" --subscription-course --browser file --download-assets --download-captions -l vi -o "E:\UdemyDownloads" --chapter "15"

# Chỉ assets
python main.py -c "https://phonguio0168.udemy.com/course/TEN-KHOA-HOC" --subscription-course --browser file --skip-lectures --download-assets -o "E:\UdemyDownloads"

# Debug
python main.py -c "https://phonguio0168.udemy.com/course/TEN-KHOA-HOC" --subscription-course --browser file --download-captions -l vi -o "E:\UdemyDownloads" --log-level DEBUG
```

---

## 11. Import vào Notion

1. Mở Notion → trang muốn lưu
2. `Import` → **Markdown**
3. Chọn file `HUONG-DAN-CHAY-WINDOWS.md`
4. Hoặc copy toàn bộ nội dung file này rồi paste vào Notion
