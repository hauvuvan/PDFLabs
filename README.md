# PDFLabs cho macOS

**PDFLabs** là bộ công cụ xử lý PDF chuyên sâu, OCR Toán & Bảng 1 chạm và Trợ lý AI cục bộ thiết kế riêng cho macOS (Apple Silicon).

- **Trang giới thiệu & tải về:** https://hauvuvan.github.io/PDFLabs/
- **Tải bản mới nhất (`v3.3.0` — macOS Apple Silicon `.dmg`):** https://github.com/hauvuvan/PDFLabs/releases/latest/download/PDFLabs-3.3.0-macOS-arm64.dmg
- **Tất cả bản phát hành:** https://github.com/hauvuvan/PDFLabs/releases

## Thông tin gói cài đặt v3.3.0 (Build 18)

- **Tệp:** `PDFLabs-3.3.0-macOS-arm64.dmg`
- **Dung lượng:** `93,7 MB` (`98.197.943` byte)
- **Yêu cầu hệ thống:** macOS 14.0+ (Apple Silicon M1 / M2 / M3 / M4)
- **SHA-256:**
  ```text
  321ff0f2ba9b3f6bf5cafdf6dfea9d8b25379d3f7746e13afa2bcb4f712bcd5f
  ```

## Hướng dẫn cài đặt 3 bước trên macOS

1. **Mở tệp `.dmg`** và kéo **PDFLabs** vào thư mục **Applications**.
2. **Mở lần đầu:** Vì ứng dụng được ký cục bộ chưa qua Apple Notarization, bấm chuột phải vào `PDFLabs.app` → **Mở**, hoặc chạy lệnh sau trong Terminal:
   ```bash
   xattr -cr /Applications/PDFLabs.app
   ```
3. **Mở PDFLabs** và sử dụng (tuỳ chọn chạy `ollama pull qwen2.5vl:7b` để dùng OCR Toán/Bảng & Trợ lý AI 100% offline).

---

*Kho lưu trữ này chỉ phục vụ phân phối bản cài đặt chính thức và trang tải về của PDFLabs.*
