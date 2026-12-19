# PDFLabs cho macOS

**PDFLabs** là bộ công cụ xử lý PDF native cho macOS (Apple Silicon): nổi bật với **Dịch thuật PDF tức thì & giữ nguyên bố cục** (bôi đen dịch ngay `⌘T`, xuất bản song ngữ 2 cột, chạy offline hoặc Cloud API), cùng **OCR Toán & Bảng 1 chạm** và **Trợ lý AI cục bộ**.

- **Trang giới thiệu & tải về:** https://hauvuvan.github.io/PDFLabs/
- **Tải bản mới nhất (`v3.6.1` — macOS Apple Silicon `.dmg`):** https://github.com/hauvuvan/PDFLabs/releases/latest/download/PDFLabs-3.6.1-macOS-arm64.dmg
- **Tất cả bản phát hành:** https://github.com/hauvuvan/PDFLabs/releases

## Điểm nhấn tính năng

- **Sửa chữ thật bên trong PDF (kiểu Acrobat / Foxit):** Sửa trực tiếp ngay trong ô (WYSIWYG), hiển thị & chọn font hệ thống có tìm kiếm, chỉnh cỡ chữ, màu, đậm/nghiêng/gạch chân, căn lề (trái/giữa/phải/đều), giãn dòng/giãn chữ, giữ nền màu hộp tiêu đề, chế độ Theo đoạn / Theo dòng, và Tìm & Thay thế hàng loạt.
- **Ký tên điện tử (eSign) & Smart Redact:** Vẽ tay, gõ chữ hoặc tải ảnh tách nền trắng để ký & đóng dấu trực tiếp lên PDF; tự quét và che vĩnh viễn dữ liệu nhạy cảm Việt Nam (CCCD/CMND, SĐT, Email, MST, STK/Thẻ, Ngày sinh).
- **Dịch thuật PDF thông minh:** Bôi đen từ/câu/đoạn để dịch tức thì (`⌘T` hoặc tự động) kèm Giải thích chi tiết cho 7 ngôn ngữ; dịch toàn bộ PDF giữ nguyên bố cục, ảnh, đồ thị và công thức Toán LaTeX; xuất bản Song ngữ 2 cột (`Gốc | Dịch`) hoặc Xen kẽ; hỗ trợ cả Offline (`llama-server` / Ollama với Qwen3 4B, TranslateGemma 4B, Qwen2.5 7B) lẫn Cloud API (Gemini / OpenAI).
- **OCR Toán & Bảng phức tạp 1 chạm:** Xuất Word (OMML / MathType) và Excel (`.xlsx`) giữ nguyên cấu trúc bảng và tự động cắt hình vẽ.
- **Xem PDF đa tab & Trợ lý AI cục bộ:** Kéo thả PDF mở ngay, thanh công cụ 3 vùng gọn gàng, so sánh 2 file PDF song song, khoanh vùng hỏi đáp trực tiếp trên trang.
- **Tự động hoá tài liệu & Đề thi:** Xoá/thêm watermark hàng loạt, trộn đề thi, Pipeline 1 chạm, Watch Folder, MCP Server 32 tools và `pdflabs` CLI.

## Thông tin gói cài đặt v3.6.1 (Build 26)

- **Tệp:** `PDFLabs-3.6.1-macOS-arm64.dmg`
- **Dung lượng:** `92,8 MB` (`97.306.575` byte)
- **Xác thực:** Đã ký **Apple Developer ID Application** (`HGYZ84R6PB`)
- **Yêu cầu hệ thống:** macOS 14.0+ (Apple Silicon M1 / M2 / M3 / M4)
- **SHA-256:**
  ```text
  b6ac35abab9fb457b8b4e4d1ddc0779cfce0388131de458a893c3a647cbecb39
  ```

## Hướng dẫn cài đặt 3 bước trên macOS

1. **Mở tệp `.dmg`** và kéo **PDFLabs** vào thư mục **Applications**.
2. **Mở ứng dụng:** Đã ký Apple Developer ID Application — kéo vào Applications và mở dùng ngay.
3. **Sử dụng OCR & AI offline (tuỳ chọn):** Chạy `ollama pull qwen2.5vl:7b` để dùng OCR Toán/Bảng & Trợ lý AI 100% offline.

---

*Kho lưu trữ này chỉ phục vụ phân phối bản cài đặt chính thức và trang tải về của PDFLabs.*
