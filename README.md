# NTFlashTool — Official Releases

Kho phân phối bản build chính thức của **NTFlashTool** (công cụ flash ROM & điều khiển ADB/Fastboot đa nền tảng cho ColorOS / RealmeUI / HyperOS, giao diện COUI 16/17).

> Mã nguồn được lưu riêng tại repository private; repository public này chỉ dùng để build qua GitHub Actions và phát hành file cài đặt chính thức.

## Tải về / Downloads

Vào mục **[Releases](../../releases)** để tải bản phù hợp với thiết bị của bạn:

| Nền tảng / Platform | Định dạng / Format |
|---|---|
| **Windows (x64)** | `-setup.exe`, `.msi`, `NTFlashTool-windows-x64-portable.exe` |
| **Linux (x64)** | `.AppImage`, `.deb`, `.rpm`, `NTFlashTool-linux-x64-portable.tar.gz` |
| **macOS (Apple Silicon / Intel)** | `.dmg`, `.app.zip` |
| **Android (ARM64 — Non-Root USB-OTG & Root `su`)** | `NTFlashTool-android-arm64.apk` |
| **Checksum** | `SHA256SUMS.txt` |

## Thiết lập Workflow Release (Dành cho maintainer)

1. Tạo Fine-grained Personal Access Token chỉ có quyền **Read-only `Contents`** cho repo private `ncd03-nb/NTFlashTool`.
2. Thêm token đó vào repo này tại **Settings → Secrets and variables → Actions** với tên **`PRIVATE_REPO_TOKEN`**.
3. Chạy workflow **Release NTFlashTool** ở tab **Actions** (hoặc push tag `v*`).
