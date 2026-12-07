# NTFlashTool

Công cụ flash ROM, giải nén Firmware OTA/Payload và điều khiển ADB / Fastboot đa nền tảng (ColorOS / RealmeUI / OxygenOS / HyperOS), giao diện COUI 16/17.

## Tải về / Downloads

Tải bản cài đặt mới nhất tại **[Releases](../../releases)** ([**Bản phát hành mới nhất**](../../releases/latest)).

| Nền tảng / OS | Yêu cầu thiết bị & phiên bản hỗ trợ | File tải về |
|---|---|---|
| **Windows (x64 — 64-bit)** | **Windows 10 / Windows 11 (64-bit `x86_64`)** — WebView2 sẵn có trên hệ thống; tích hợp sẵn bộ driver offline có chữ ký số (**Fastboot/ADB WinUSB**, **Google USB**, **MediaTek VCOM/MTK**, **Qualcomm EDL 9008**) | `*-setup.exe`, `.msi`, `NTFlashTool-windows-x64-portable.exe` |
| **macOS Apple Silicon (`M1 / M2 / M3 / M4`)** | **macOS 11 Big Sur trở lên (ARM64 `aarch64`)** — nhận diện trực tiếp ADB/Fastboot qua **USBDriverKit** tích hợp sẵn (không cần cài driver ngoài) | `NTFlashTool_*_aarch64.dmg`, `NTFlashTool-macos-arm64.app.zip` |
| **macOS Intel (`x86_64`)** | **macOS 10.15 / 11 trở lên (`x86_64`)** — dùng **USBDriverKit** tích hợp sẵn | `NTFlashTool_*_x64.dmg`, `NTFlashTool-macos-x64.app.zip` |
| **Linux (x64 — 64-bit)** | **Ubuntu 22.04+**, **Debian**, **Fedora**, **Arch** (`x86_64`; bản `.AppImage` / `.deb` / `.rpm` cần WebKit2GTK 4.1) — có nút cài nhanh `51-android.rules` | `.AppImage`, `.deb`, `.rpm`, `NTFlashTool-linux-x64-portable.tar.gz` |
| **Android (ARM64 — `arm64-v8a`)** | **Android 7.0 (API 24) trở lên**, CPU **64-bit ARM64 (`arm64-v8a`)** *(không hỗ trợ máy 32-bit `armeabi-v7a`)*. Cần hỗ trợ **USB-OTG** để flash/điều khiển máy khác qua cáp C-to-C / OTG (hỗ trợ cả **Non-Root USB-OTG** và **Root `su`** qua Magisk / KernelSU / APatch; tính năng giải nén OTA/payload chạy trực tiếp trên máy không cần OTG) | `NTFlashTool-android-arm64.apk` |
| **Checksum** | Kiểm tra toàn vẹn file tải về bằng SHA-256 | `SHA256SUMS.txt` |

### Thiết bị Android đích được hỗ trợ flash / thao tác

- **OPPO / OnePlus / Realme (ColorOS / OxygenOS / RealmeUI)**: Hỗ trợ ROM gói `.install` (`SystemFastbootd`), ROM OTA `.zip` / Recovery / `payload.bin`, tự chuyển Bootloader ↔ Fastbootd, flash `modem.img` 2 slot / `vbmeta` / phân vùng động.
- **Xiaomi / Redmi / POCO (HyperOS / MIUI)**: Hỗ trợ ROM gói `.install` (`SuperBootloader`), `payload.bin` / OTA `.zip`, tự flash cả 2 slot A/B ở chế độ Bootloader.
- **Mọi thiết bị Android có ADB / Fastboot / Fastbootd / Recovery**: Hỗ trợ flash/dump phân vùng `.img` (trích xuất phân vùng từ Recovery hoặc Root), xóa `efisp` (`Erase efisp`), Terminal ADB/Fastboot tương tác, và xem Logcat.

### Lưu ý khi mở trên macOS

Các bản build phát hành chưa notarized với Apple Developer ID có thể bị macOS Gatekeeper gắn cờ `com.apple.quarantine` (đặc biệt khi tải qua Telegram hoặc trình duyệt) và báo **`"NTFlashTool" bị hỏng và không thể mở được`** (*"is damaged and can't be opened"*).

Sau khi kéo `NTFlashTool.app` vào `/Applications`, mở **Terminal** và chạy:

```bash
xattr -cr /Applications/NTFlashTool.app
```

*(Nếu dùng bản cũ trước `v1.0.1`, chạy thêm `codesign --force --deep --sign - /Applications/NTFlashTool.app` trước khi mở.)*
