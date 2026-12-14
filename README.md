# PDFLabs cho macOS

**PDFLabs** là bộ công cụ xử lý PDF native cho macOS (Apple Silicon): nổi bật với **Dịch thuật PDF tức thì & giữ nguyên bố cục** (bôi đen dịch ngay `⌘T`, xuất bản song ngữ 2 cột, chạy offline hoặc Cloud API), cùng **OCR Toán & Bảng 1 chạm** và **Trợ lý AI cục bộ**.

- **Trang giới thiệu & tải về:** https://hauvuvan.github.io/PDFLabs/
- **Tải bản mới nhất (`v3.3.0` — macOS Apple Silicon `.dmg`):** https://github.com/hauvuvan/PDFLabs/releases/latest/download/PDFLabs-3.3.0-macOS-arm64.dmg
- **Tất cả bản phát hành:** https://github.com/hauvuvan/PDFLabs/releases

## Điểm nhấn tính năng

- **Dịch thuật PDF thông minh:** Bôi đen từ/câu/đoạn để dịch tức thì (`⌘T` hoặc tự động) kèm Giải thích chi tiết cho 7 ngôn ngữ; dịch toàn bộ PDF giữ nguyên bố cục, ảnh, đồ thị và công thức Toán LaTeX; xuất bản Song ngữ 2 cột (`Gốc | Dịch`) hoặc Xen kẽ; hỗ trợ cả Offline (`llama-server` / Ollama với Qwen3 4B, TranslateGemma 4B, Qwen2.5 7B) lẫn Cloud API (Gemini / OpenAI).
- **OCR Toán & Bảng phức tạp 1 chạm:** Xuất Word (OMML / MathType) và Excel (`.xlsx`) giữ nguyên cấu trúc bảng và tự động cắt hình vẽ.
- **Xem PDF đa tab & Trợ lý AI cục bộ:** So sánh 2 file PDF song song, khoanh vùng hỏi đáp trực tiếp trên trang.
- **Tự động hoá tài liệu & Đề thi:** Xoá/thêm watermark hàng loạt, trộn đề thi, Pipeline 1 chạm, Watch Folder, MCP Server 32 tools và `pdflabs` CLI.

## Thông tin gói cài đặt v3.3.0 (Build 19)

- **Tệp:** `PDFLabs-3.3.0-macOS-arm64.dmg`
- **Dung lượng:** `94,5 MB` (`99.098.332` byte)
- **Xác thực:** Đã ký **Apple Developer ID Application** & **Apple Notarized** (Stapled)
- **Yêu cầu hệ thống:** macOS 14.0+ (Apple Silicon M1 / M2 / M3 / M4)
- **SHA-256:**
  ```text
  e53cb2d2db473a2e77fa8b1d42fec7f59117f1319d8411abde85e53e2bc74f39
  ```

## Hướng dẫn cài đặt 3 bước trên macOS

1. **Mở tệp `.dmg`** và kéo **PDFLabs** vào thư mục **Applications**.
2. **Mở trực tiếp:** Đã ký Apple Developer ID & Apple Notarized — tải về, kéo vào Applications và mở trực tiếp không cảnh báo.
3. **Sử dụng OCR & AI offline (tuỳ chọn):** Chạy `ollama pull qwen2.5vl:7b` để dùng OCR Toán/Bảng & Trợ lý AI 100% offline.

---

*Kho lưu trữ này chỉ phục vụ phân phối bản cài đặt chính thức và trang tải về của PDFLabs.*
