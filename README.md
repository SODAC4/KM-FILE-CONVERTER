<div align="center">

# ⚡ KM FILE CONVERTER
### Windows Explorer Radial Menu Edition

**Chuyển đổi định dạng tệp trực tiếp ngay trên Windows File Explorer & Desktop bằng giao diện Radial Menu Neon Glassmorphism.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://www.microsoft.com/windows)
[![.NET](https://img.shields.io/badge/.NET-8.0%20WPF-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![Language](https://img.shields.io/badge/C%23-12.0-239120?style=for-the-badge&logo=csharp)](https://learn.microsoft.com/dotnet/csharp/)
[![Database](https://img.shields.io/badge/History-SQLite-003B57?style=for-the-badge&logo=sqlite)](https://www.sqlite.org/)
[![Version](https://img.shields.io/badge/Version-1.0.0-00C8FF?style=for-the-badge)](#)

</div>

---

## ✨ Giới thiệu

**KM FILE CONVERTER** không hoạt động theo kiểu mở cửa sổ phần mềm rồi nhấn *Open File*. Ứng dụng chạy nền gọn nhẹ tại **Windows System Tray**, tích hợp trực tiếp với **Windows File Explorer** (hỗ trợ cả Tabbed Explorer trên Windows 11) và **Desktop**.

Chỉ cần chọn một hoặc nhiều tệp, giữ phím kích hoạt (`Alt` / `Ctrl` / `Shift` / `Middle Click`) hoặc bấm phím tắt (`Ctrl + Alt + C`), một **Radial Menu** hình tròn 4 vùng Neon sẽ xuất hiện ngay cạnh con trỏ chuột. Rê chuột vào từng vùng để bung **Fan Menu** và click chọn định dạng cần chuyển đổi — tệp kết quả được xử lý thực tế và lưu ngay trong thư mục gốc mà **không bao giờ ghi đè tệp gốc**.

---

## 🎨 Điểm nổi bật

- **Giao diện Radial Menu + Curved Fan Menu chuẩn Windows 11:**
  - 4 vùng chức năng 90° bo góc phát sáng Neon (Xanh dương / Tím / Xanh lá / Cam), hiệu ứng Glassmorphism và tâm logo **KM FILE CONVERTER**.
  - Fan Menu cánh quạt bo tròn ôm sát vòng tròn với icon định dạng vector, tooltip chi tiết và animation mượt mà.
  - Tự động căn vị trí không bị khuất cạnh màn hình, hỗ trợ **đa màn hình** và **High-DPI (Per-Monitor DPI v2)**.
  - Thẻ thông báo tiến trình chuyển đổi nổi góc màn hình với thanh tiến trình mượt, nút **Hủy tác vụ** và **Mở thư mục kết quả**.
- **Tích hợp Windows Explorer & Desktop thông minh:**
  - Kết hợp **Win32 API**, **COM `IShellWindows` / `IShellBrowser`** và **Windows UI Automation (`SelectionPattern`)**.
  - Hỗ trợ **chọn nhiều tệp cùng lúc** trên cả Explorer lẫn Desktop, tự sắp xếp thứ tự tự nhiên (`page1 → page2 → page3`).
  - Bảo toàn thao tác chọn nhiều file mặc định của Windows; cho phép đổi phím giữ (`Alt`, `Ctrl`, `Shift`, `Ctrl+Alt`, `Ctrl+Shift`), dùng `Click chuột giữa` hoặc phím tắt toàn cục.
  - Low-level hooks (`WH_MOUSE_LL` / `WH_KEYBOARD_LL`) xử lý bất đồng bộ (< 1ms), không gây treo hay chậm Explorer.
- **Chuyển đổi thực tế — hỗ trợ cả chuyển đổi chéo & gộp PDF:**
  - **Ảnh ↔ PDF:** chuyển ảnh sang PDF chuẩn 1.4, và tách mọi trang PDF sang ảnh (~200 DPI) bằng `Windows.Data.Pdf` native (không cần Ghostscript).
  - **Gộp nhiều tệp thành 1 PDF (`PDF+`):** chọn trộn lẫn Ảnh + Word + Excel + PowerPoint + PDF sẵn có → chuyển đổi và ghép nối tiếp thành **1 file PDF hoàn chỉnh** giữ nguyên khổ dọc/ngang từng trang.
  - **Excel ↔ Word:** chuyển đổi 2 chiều `XLSX/XLS/CSV ↔ DOCX/DOC/RTF` giữ cấu trúc bảng.
  - **Office → Ảnh & Video → Ảnh động GIF / khung hình.**
- **Quản lý tệp an toàn & chuyên nghiệp:**
  - Luôn giữ nguyên tệp gốc, tự động đánh số `(1)`, `(2)` khi trùng tên.
  - Hàng đợi xử lý bất đồng bộ nhiều tệp cùng lúc, hỗ trợ hủy giữa chừng.
  - Lưu **Lịch sử chuyển đổi bằng SQLite** (tên tệp, định dạng nguồn/đích, thời gian, dung lượng trước/sau, trạng thái, đường dẫn).
  - Quản lý cấu hình đầy đủ bằng **JSON**, chạy nền tại **System Tray**, hỗ trợ khởi động cùng Windows.

---

## 📂 Danh sách định dạng hỗ trợ

| Vùng chức năng | Màu Neon | Định dạng đích | Khả năng chuyển đổi thực tế |
| :--- | :---: | :--- | :--- |
| **Vùng 1 — Hình Ảnh** | 🔵 Xanh dương | `JPG`, `JPEG`, `PNG`, `WEBP`, `BMP`, `GIF`, `TIFF`, `ICO` | Chuyển đổi ảnh chất lượng cao, giữ/xóa metadata, giữ khung hình **GIF động**, tạo **ICO đa độ phân giải**, tách **PDF / Office → Ảnh**, xuất **Video → GIF / Ảnh** |
| **Vùng 2 — Tài Liệu** | 🟣 Tím | `PDF`, `PDF+ (Gộp PDF)`, `DOCX`, `DOC`, `XLSX`, `XLS`, `PPTX`, `TXT`, `HTML`, `RTF` | Chuyển đổi tài liệu Office qua LibreOffice CLI, **Ảnh → PDF**, **Excel ↔ Word**, **PDF → Word / Excel**, **Gộp nhiều tệp thành 1 PDF hoàn chỉnh** |
| **Vùng 3 — Video / Audio** | 🟢 Xanh lá | `MP4`, `AVI`, `MKV`, `MOV`, `WEBM`, `MP3`, `WAV`, `AAC`, `FLAC` | Chuyển đổi Video/Audio qua FFmpeg; tùy chỉnh độ phân giải, bitrate, FPS, codec và hiển thị tiến trình `%` thời gian thực |
| **Vùng 4 — Nén / Khác** | 🟠 Cam | `ZIP`, `7Z`, `TAR`, `GZ`, `Giải nén` | Nén đơn/nhiều tệp & thư mục giữ nguyên cấu trúc cây thư mục; giải nén `.zip`, `.7z`, `.tar`, `.tar.gz`, `.tgz`, `.gz`, `.rar` có bảo vệ chống Zip-Slip |

> Nếu gặp định dạng không hỗ trợ chuyển đổi, ứng dụng sẽ thông báo rõ ràng thay vì giả lập kết quả.

---

## 🧭 Hướng dẫn sử dụng

1. Cài đặt bằng file **`KM_FILE_CONVERTER_Setup.exe`** (biểu tượng **KM** sẽ chạy nền tại System Tray).
2. Mở **Windows File Explorer** (hoặc ngay trên **Desktop**), chọn 1 hoặc nhiều tệp cần xử lý.
3. Kích hoạt Radial Menu bằng một trong các cách:
   - Giữ **`Ctrl` + Click chuột trái** *(hoặc đổi sang **`Alt` + Click** trong Settings để không dính chọn file cũ)*.
   - Nhấn tổ hợp phím tắt **`Ctrl + Alt + C`** *(có thể tùy chỉnh trong Settings)*.
   - Hoặc **Click chuột giữa (Middle Click)** nếu bật trong Settings.
4. Rê chuột vào 1 trong 4 vùng chức năng để bung **Fan Menu**, sau đó click định dạng đích.
5. Nhấn chuột phải vào biểu tượng **KM** ở **System Tray** để:
   - Bật / Tắt Radial Menu nhanh
   - Mở thử Radial Menu (Preview)
   - Mở **Cài đặt (Settings)**
   - Xem **Lịch sử chuyển đổi (History)**
   - Mở file **Log hệ thống**
   - Bật / Tắt **Khởi động cùng Windows**

---

## 🏗️ Kiến trúc dự án (Modular Architecture)

```text
KM_FileConverter/
├── KhoaFileConverter.sln          # Visual Studio / .NET 8 Solution (16 projects)
├── Directory.Build.props          # Cấu hình chung .NET 8, Windows 10/11 SDK, metadata
├── Core/                          # Models, FormatRegistry, FileNamingService, AppLogger, ExternalToolLocator
├── ExplorerIntegration/           # Win32 API, COM IShellWindows/IShellBrowser (Win11 Tabs), UI Automation
├── InputHooks/                    # Safe WH_MOUSE_LL & WH_KEYBOARD_LL hooks, trigger & hotkey controller
├── RadialMenu/                    # WPF Neon Radial Menu, Curved Fan Wing, DPI clamping, Progress Toast
├── ConversionEngine/              # Async bounded conversion queue, batch & multi-PDF merge orchestration
├── ImageConverter/                # ImageMagick CLI + Windows WIC + Multi-size ICO + Windows.Data.Pdf renderer
├── VideoConverter/                # FFmpeg & FFprobe CLI engine with real-time stderr progress parsing
├── DocumentConverter/             # LibreOffice CLI (isolated profile) + Excel↔Word bridge + PDF 1.4 writer/merger
├── ArchiveConverter/              # System.IO.Compression (ZIP/GZ) + System.Formats.Tar + 7-Zip CLI
├── History/                       # SQLite repository (Microsoft.Data.Sqlite) + History WPF Window
├── Settings/                      # JSON settings persistence, Startup Registry manager + Settings WPF Window
├── SystemTray/                    # Native NotifyIcon background host & context menu
├── Resources/                     # Multi-resolution KM app.ico, Dark & Light Windows 11 themes
├── App/                           # WPF background entry point (KMFileConverter.exe, single-instance mutex)
├── Tests/                         # Automated xUnit integration tests (real file conversions & SQLite)
└── Installer/                     # Single-file Windows Setup & Uninstaller (KM_FILE_CONVERTER_Setup.exe)
```

---

## 🛠️ Công cụ xử lý (Dependencies)

| Thành phần | Tình trạng | Lệnh cài nhanh (WinGet) |
| :--- | :--- | :--- |
| **.NET 8 Desktop Runtime (x64)** | Bắt buộc trên Windows | `winget install Microsoft.DotNet.DesktopRuntime.8` |
| **Ảnh cơ bản (`JPG/PNG/BMP/GIF/TIFF/ICO`) & `Ảnh ↔ PDF`** | Tích hợp sẵn | Không cần cài thêm |
| **Nén / Giải nén (`ZIP/TAR/GZ`) & SQLite History** | Tích hợp sẵn | Không cần cài thêm |
| **ImageMagick CLI** *(mở rộng `WEBP/HEIC/PSD/SVG`)* | Tùy chọn | `winget install ImageMagick.ImageMagick` |
| **FFmpeg** *(chuyển đổi Video / Audio & Video → GIF)* | Tùy chọn | `winget install Gyan.FFmpeg` |
| **LibreOffice CLI** *(Word / Excel / PowerPoint / PDF)* | Tùy chọn | `winget install TheDocumentFoundation.LibreOffice` |
| **7-Zip CLI** *(nén `.7z` & giải nén `.7z/.rar`)* | Tùy chọn | `winget install 7zip.7zip` |

> Trình cài đặt **`KM_FILE_CONVERTER_Setup.exe`** và mục **Settings → Công Cụ** tự động kiểm tra trạng thái các công cụ trên máy và hỗ trợ cài nhanh 1 click qua WinGet.

---

## 💻 Build từ mã nguồn & Đóng gói

### Yêu cầu môi trường
- Windows 10 (build 19041+) hoặc Windows 11 (x64)
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

### Lệnh Build & Kiểm thử
```powershell
# 1. Khôi phục gói & biên dịch Release
dotnet build KhoaFileConverter.sln -c Release

# 2. Chạy toàn bộ kiểm thử tự động (chuyển đổi ảnh, GIF động, PDF↔Ảnh, Excel↔Word, Gộp PDF, Nén/Giải nén, SQLite)
dotnet test Tests\KhoaFileConverter.Tests.csproj -c Release --no-build
```

### Đóng gói bộ cài đặt Windows (`KM_FILE_CONVERTER_Setup.exe`)
```powershell
powershell -ExecutionPolicy Bypass -File Installer\build-installer.ps1
```
File cài đặt hoàn chỉnh sẽ được xuất tại:
```text
Installer\dist\KM_FILE_CONVERTER_Setup.exe
```

---

## 📸 Ảnh minh họa *(tùy chọn bổ sung trên GitHub)*

> Bạn có thể chụp ảnh Radial Menu, Fan Menu, Toast tiến trình và cửa sổ Cài đặt lưu vào thư mục `docs/screenshots/` rồi chèn vào đây:
>
> ```markdown
> ![KM File Converter Radial Menu](docs/screenshots/radial-menu.png)
> ![KM File Converter Progress Toast](docs/screenshots/toast.png)
> ```

---

## 👤 Tác giả & Bản quyền

- **Sản phẩm:** KM FILE CONVERTER — Windows Explorer Radial Menu Edition
- **Tác giả:** **KM**
- **Phiên bản:** `v1.0.0`
- Phát hành theo giấy phép MIT (hoặc giấy phép bạn chọn khi đẩy lên GitHub).
