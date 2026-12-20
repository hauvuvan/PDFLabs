# PDFLabs cho macOS & Windows

**PDFLabs** là bộ công cụ xử lý PDF & AI đa nền tảng cho **macOS (Apple Silicon)** và **Windows 10/11 (64-bit)**: nổi bật với **Sửa chữ thật trong PDF kiểu Acrobat/Foxit**, **Ký tên điện tử (eSign) & Smart Redact PII**, **Dịch thuật PDF tức thì & giữ nguyên bố cục** (song ngữ 2 cột, chạy offline hoặc Cloud API), cùng **OCR Toán & Bảng 1 chạm** và **Trợ lý AI cục bộ**.

- **Trang giới thiệu & tải về:** https://hauvuvan.github.io/PDFLabs/
- **Tải bản cài đặt Windows 10/11 64-bit (`v3.7.0` — `.exe` Setup, giao diện Desktop đồng bộ macOS):** https://github.com/hauvuvan/PDFLabs/releases/download/v3.7.0/PDFLabs-Setup-3.7.0-Windows-x64.exe
- **Tải bản Portable Windows 64-bit (`v3.7.0` — `.zip`):** https://github.com/hauvuvan/PDFLabs/releases/download/v3.7.0/PDFLabs-3.7.0-Windows-x64-Portable.zip
- **Tải bản cài đặt macOS Apple Silicon (`v3.6.9` — `.dmg`):** https://github.com/hauvuvan/PDFLabs/releases/download/v3.6.9/PDFLabs-3.6.9-macOS-arm64.dmg
- **Tất cả bản phát hành:** https://github.com/hauvuvan/PDFLabs/releases

## Điểm nhấn tính năng

- **Sửa chữ thật bên trong PDF (kiểu Acrobat / Foxit):** Sửa trực tiếp ngay trong ô (WYSIWYG), hiển thị & chọn font hệ thống có tìm kiếm, chỉnh cỡ chữ, màu, đậm/nghiêng/gạch chân, căn lề (trái/giữa/phải/đều), giãn dòng/giãn chữ, giữ nền màu hộp tiêu đề, chế độ Theo đoạn / Theo dòng, và Tìm & Thay thế hàng loạt.
- **Ký tên điện tử (eSign) & Smart Redact:** Vẽ tay, gõ chữ hoặc tải ảnh chữ ký/con dấu trực tiếp lên PDF; tự quét và che vĩnh viễn dữ liệu nhạy cảm Việt Nam (CCCD/CMND, SĐT, Email, MST, STK/Thẻ, Ngày sinh).
- **Dịch thuật PDF thông minh:** Bôi đen từ/câu/đoạn để dịch tức thì kèm Giải thích chi tiết cho 7 ngôn ngữ; dịch toàn bộ PDF giữ nguyên bố cục, ảnh, đồ thị và công thức Toán LaTeX; xuất bản Song ngữ 2 cột (`Gốc | Dịch`) hoặc Xen kẽ; hỗ trợ cả Offline (`llama-server` / Ollama với Qwen3 4B, TranslateGemma 4B, Qwen2.5 7B) lẫn Cloud API (Gemini / OpenAI).
- **OCR Toán & Bảng phức tạp 1 chạm:** Xuất Word (OMML / MathType) và Excel (`.xlsx`) giữ nguyên cấu trúc bảng và tự động cắt hình vẽ.
- **Xem PDF đa tab & Trợ lý AI cục bộ:** Kéo thả PDF mở ngay, hoàn tác/làm lại (`Undo`/`Redo`), thanh công cụ tuỳ biến ghim nhanh, so sánh 2 file PDF song song, khoanh vùng hỏi đáp trực tiếp trên trang.
- **Tự động hoá tài liệu:** Xoá/thêm watermark hàng loạt, chuyển Word sang PDF, Pipeline 1 chạm, Watch Folder, MCP Server 32 tools và `pdflabs` CLI.

## Thông tin gói cài đặt mới nhất

### Windows 10 / 11 (64-bit) — `v3.7.0` (Giao diện Desktop đồng bộ macOS)
- **Bộ cài chuẩn (Inno Setup):** `PDFLabs-Setup-3.7.0-Windows-x64.exe` (`42,3 MB` / `44.326.184` byte)
  - SHA-256: `6897d356c7039dcc308290867eab6269216c438a3df73ada83bd6b59e976a015`
- **Bản chạy ngay (Portable):** `PDFLabs-3.7.0-Windows-x64-Portable.zip` (`45,7 MB` / `47.969.402` byte)
  - SHA-256: `662ff1df44b8044b406bcba00650f9c129498c3ab54cee9bb9fd9f0aee2e07e3`
- **Yêu cầu hệ thống:** Windows 10 / Windows 11 (64-bit / ARM64 tương thích x64, Microsoft Edge WebView2 có sẵn trên Windows 10/11). Hỗ trợ cài đặt không cần quyền Admin, tạo lối tắt Desktop/Start Menu và tích hợp menu chuột phải `Open with PDFLabs` cho tệp `.pdf`.

### macOS Apple Silicon (M1 / M2 / M3 / M4)
- **Ảnh đĩa cài đặt:** `PDFLabs-3.6.9-macOS-arm64.dmg` (`95,3 MB` / `99.883.612` byte)
  - SHA-256: `4a2a0228ec22930fd7ef398ea3d89130ae1780e689cd4c32659acf83b3b6809d`
- **Xác thực:** Đã ký **Apple Developer ID Application** (`HGYZ84R6PB`)
- **Yêu cầu hệ thống:** macOS 14.0+ (Apple Silicon `arm64`)

## Hướng dẫn cài đặt nhanh

- **Trên Windows:** Chạy `PDFLabs-Setup-3.7.0-Windows-x64.exe` (nếu Windows SmartScreen hỏi xác nhận cho ứng dụng mới phát hành, bấm **More info → Run anyway**), chọn tạo biểu tượng Desktop / tích hợp mở `.pdf` và bấm **Install**. Hoặc giải nén bản `Portable.zip` và chạy `PDFLabs.exe`.
- **Trên macOS:** Mở `PDFLabs-3.6.9-macOS-arm64.dmg` và kéo **PDFLabs** vào thư mục **Applications**.
- **OCR & AI offline (tuỳ chọn):** Cài đặt Ollama và chạy `ollama pull qwen2.5vl:7b` để dùng OCR Toán/Bảng & Trợ lý AI 100% offline.

---

*Kho lưu trữ này chỉ phục vụ phân phối bản cài đặt chính thức và trang tải về của PDFLabs.*
