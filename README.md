# Copy Folder Google Drive to Google Drive

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dhphuc2212/Copy-Folder-Google-Drive-to-Google-Drive/blob/main/Copy_Folder_Google_Drive_to_Google_Drive.ipynb)

Công cụ sao chép toàn bộ thư mục và tệp tin trực tiếp từ **Shared Drive / Google Drive được chia sẻ** sang **Google Drive cá nhân** thông qua **Google Drive API v3** (sao chép trực tiếp giữa máy chủ Google, không tốn băng thông máy cá nhân).

## 🚀 Cách sử dụng nhanh

1. Nhấn nút **Open In Colab** ở trên hoặc mở link trực tiếp:
   - 👉 **Google Colab:** https://colab.research.google.com/github/dhphuc2212/Copy-Folder-Google-Drive-to-Google-Drive/blob/main/Copy_Folder_Google_Drive_to_Google_Drive.ipynb
   - 🌐 **Bản Web tích hợp sẵn:** [dinhhuuphuc.com](https://dinhhuuphuc.com) → tab **Công cụ → Google Drive**
2. Chạy **Cell 1 (Input)** và dán:
   - **Shared Drive / Folder nguồn:** link hoặc ID thư mục cần copy (hỗ trợ cả link gốc Shared Drive 19 ký tự lẫn folder thường).
   - **Google Drive đích của bạn:** link hoặc ID thư mục trong Google Drive của bạn.
3. Chạy **Cell 2 (Run)**, cấp quyền đăng nhập tài khoản Google của bạn khi Colab hỏi và theo dõi tiến độ.

## ✨ Các cải tiến so với bản gốc

- ✅ Hỗ trợ đầy đủ link gốc **Shared Drive (ID 19 ký tự)**, `/drive/u/0/folders/...`, `?id=...` và dán trực tiếp ID.
- ✅ Kiểm tra trùng tệp **chính xác theo tên (`name = '...'`)** và phân biệt file/thư mục — không bỏ sót file tên gần giống (VD: `Bai_1.mp4` vs `Bai_10.mp4`).
- ✅ Bật `supportsAllDrives=True` & `includeItemsFromAllDrives=True` cho cả chiều đọc, kiểm tra tồn tại, tạo thư mục và copy (hỗ trợ đích nằm trong Shared Drive).
- ✅ Hỗ trợ tự động theo **Shortcut** trên Google Drive và chống vòng lặp vô hạn.
- ✅ Tự động thử lại (*exponential backoff*) khi gặp giới hạn tốc độ (`403 rateLimitExceeded` / `429` / `5xx`).
- ✅ Tự động bỏ qua file đã tồn tại để chạy tiếp (*resume*) khi gặp giới hạn **750 GB/ngày** của Google Drive.

## ⚠️ Lưu ý

- Hạn mức sao chép của mỗi tài khoản Google Drive là **750 GB / 24 giờ**.
- Không thể sao chép các tệp tin mà chủ sở hữu đã tắt quyền *"Tải xuống / Tạo bản sao"* (Google API sẽ trả về lỗi `cannotCopyFile` và script tự bỏ qua để tiếp tục).
