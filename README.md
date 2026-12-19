# ReLink

**ReLink** là phần mềm điều khiển máy tính từ xa hai chiều, gọn nhẹ và sắc nét dành cho **Windows** và **Linux (Zorin OS / Ubuntu)**. Ứng dụng được xây dựng trên nền tảng **Rust + Tauri + kết nối ngang hàng (P2P)**, tối ưu cho nhu cầu hỗ trợ kỹ thuật, làm việc từ xa và thao tác văn bản tiếng Việt ổn định giữa hai hệ điều hành.
---
## Tính năng nổi bật

- **Hiển thị sắc nét, mượt mà:** Truyền hình ảnh thời gian thực bằng H.264 cho chuyển động mượt, kết hợp tự động gửi khung hình tĩnh **PNG lossless** khi màn hình đứng yên để đọc văn bản và chữ nhỏ rõ nét 100%. Hỗ trợ linh hoạt chế độ **Vừa khung**, **Gốc 100%** và **Toàn màn hình**.
- **Điều khiển chuột/phím ổn định & gõ tiếng Việt:**
  - Chế độ **Tiếng Việt** cho phép gõ trực tiếp bằng UniKey/EVKey từ máy điều khiển sang máy đích (tự động xử lý xung đột bộ gõ Fcitx5 trên Linux).
  - Chế độ **Phím thô** phục vụ thao tác phím tắt hệ thống hoặc dùng trực tiếp bộ gõ trên máy từ xa.
  - Tự động nhả toàn bộ phím/chuột khi mất focus, đổi chế độ hoặc ngắt kết nối để chống kẹt phím.
- **Quản lý nhiều phiên & bảo mật bằng PIN:** Hỗ trợ mở nhiều tab điều khiển cùng lúc, lưu danh bạ/lịch sử máy hay kết nối, bảo vệ truy cập bằng **mã PIN 6 số** có thể đổi ngẫu nhiên nhanh và cơ chế khóa tạm khi nhập sai nhiều lần.
- **Truyền file hai chiều an toàn:** Hỗ trợ chọn file hoặc kéo thả trực tiếp vào cửa sổ điều khiển; máy nhận luôn có hộp thoại xác nhận trước khi tải xuống.
- **Chat hai chiều trong phiên:** Trao đổi nhanh giữa hai máy ngay trong lúc hỗ trợ, hỗ trợ tin nhắn mẫu nhanh, âm báo và tách riêng khung chat theo từng máy.
- **Đồng bộ Clipboard tự động:** Sao chép/dán (`Ctrl+C` / `Ctrl+V`) văn bản hai chiều mượt mà giữa Windows và Linux (hỗ trợ cả X11 và Wayland).
- **Hỗ trợ tốt Zorin OS / Linux hiện đại:** Tương thích cả **Wayland (PipeWire + XDG Desktop Portal)** và **X11**, hỗ trợ ghi nhớ quyền chia sẻ màn hình cho các lần kết nối sau.
---
## Tải phiên bản v1.6.0

| Hệ điều hành | Liên kết tải xuống | Ghi chú |
| :--- | :--- | :--- |
| **Windows (64-bit)** | [Tải cho Windows (.exe)](https://github.com/sddy2512/relink/releases/download/v1.5.8/ReLink_1.6.0_x64-setup.exe) | Bộ cài tự động tạo icon Desktop & mở Firewall P2P |
| **Zorin OS / Ubuntu (64-bit)** | [Tải cho Zorin OS / Ubuntu (.deb)](https://github.com/sddy2512/relink/releases/download/v1.5.8/ReLink_1.6.0_amd64.deb) | Gói cài đặt tự tạo shortcut tin cậy ngoài Desktop |

### Điểm mới trên v1.6.0
- Khắc phục triệt để lỗi mất chữ có dấu khi gõ tiếng Việt và đồng bộ clipboard nền trên **Zorin OS / Ubuntu chạy Wayland mới** (chuyển sang dùng `wl-copy` / `wl-paste`).
- Truyền đầy đủ mã phím vật lý (`e.code`) để khớp chính xác trạng thái nhấn/nhả phím, loại bỏ tình trạng kẹt phím khi gõ nhanh.
- Đồng bộ tự động trạng thái bộ gõ máy đích khi chuyển đổi giữa chế độ **Tiếng Việt** và **Phím thô**.
---
## Hướng dẫn cài đặt & sử dụng nhanh

### 1. Trên Windows
1. Tải file `.exe` ở mục trên và chạy cài đặt như bình thường.
2. Mở **ReLink** từ biểu tượng ngoài màn hình nền, nhập **ID** và **mã PIN** của máy đối tác để kết nối (hoặc gửi ID và PIN của bạn cho người hỗ trợ).

### 2. Trên Zorin OS / Ubuntu
1. Cài đặt gói `.deb` bằng trình cài phần mềm hoặc chạy lệnh trong Terminal:
   ```bash
   sudo apt install ./ReLink_1.6.0_amd64.deb
   ```
2. Với máy chạy **Wayland**, nên cài sẵn gói `wl-clipboard` (nếu hệ thống chưa có) để gõ tiếng Việt và đồng bộ clipboard đạt độ ổn định cao nhất:
   ```bash
   sudo apt install -y wl-clipboard
   ```
3. Ở lần đầu chia sẻ màn hình trên **Zorin OS 18 (Wayland)**, khi hộp thoại hệ thống hiện lên: chọn màn hình cần chia sẻ, bật mục **Allow remote interaction** (cho phép điều khiển chuột/phím), tích chọn ghi nhớ rồi bấm **Share**.
---
## Lưu ý khi sử dụng

- Nên cập nhật đồng bộ cùng phiên bản **v1.6.0** trên cả máy điều khiển và máy bị điều khiển để tương thích đầy đủ giao thức bàn phím và clipboard mới.
- Nếu muốn gõ tiếng Việt bằng bộ gõ có sẵn trên máy đích, hãy chuyển nút trên thanh công cụ từ **Tiếng Việt** sang **Phím thô**.
- Khi cần đọc chữ nhỏ rõ nét hơn ở độ phân giải gốc, hãy chuyển chế độ hiển thị sang **Gốc 100%** trên thanh công cụ.

---

Xem lịch sử thay đổi và tất cả các bản phát hành tại mục [Releases](https://github.com/sddy2512/relink/releases).
