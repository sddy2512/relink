# ReLink

**ReLink** là phần mềm điều khiển máy tính từ xa hai chiều dành cho **Windows** và **Linux (Zorin OS / Ubuntu)**, tối ưu cho hình ảnh sắc nét, kết nối P2P gọn nhẹ và gõ tiếng Việt ổn định.

## Tính năng chính

- **Hiển thị sắc nét:** Kết hợp truyền video H.264 mượt mà với khung tĩnh **PNG lossless** rõ chữ; hỗ trợ Vừa khung, Gốc 100% và Toàn màn hình.
- **Điều khiển & gõ tiếng Việt ổn định:** Hỗ trợ chế độ **Tiếng Việt** (gõ trực tiếp từ UniKey/EVKey) và **Phím thô**, tự nhả phím/chuột khi mất focus hoặc ngắt kết nối để chống kẹt phím.
- **Đầy đủ công cụ hỗ trợ:** Quản lý nhiều tab điều khiển, bảo mật bằng mã PIN 6 số, truyền file hai chiều (có xác nhận), chat trong phiên và tự động đồng bộ Clipboard.
- **Tương thích Linux hiện đại:** Hỗ trợ cả **Wayland (PipeWire + Portal)** và **X11** trên Zorin OS / Ubuntu.

## Tải phiên bản v1.6.0

- [Tải cho Windows (.exe)](https://github.com/sddy2512/relink/releases/download/v1.5.8/ReLink_1.6.0_x64-setup.exe)
- [Tải cho Zorin OS / Ubuntu (.deb)](https://github.com/sddy2512/relink/releases/download/v1.5.8/ReLink_1.6.0_amd64.deb)

## Lưu ý khi cài đặt

- Nên cập nhật cùng phiên bản **v1.6.0** trên cả hai máy để tương thích giao thức bàn phím và clipboard mới.
- Trên **Zorin OS / Ubuntu (Wayland)**, nên cài thêm gói `wl-clipboard` (`sudo apt install -y wl-clipboard`) nếu máy chưa có để gõ tiếng Việt và đồng bộ clipboard ổn định.
- Ở lần đầu chia sẻ màn hình trên **Zorin OS 18 (Wayland)**, hãy chọn màn hình, bật mục **Allow remote interaction**, tích chọn ghi nhớ rồi bấm **Share**.

Xem chi tiết các bản phát hành tại mục [Releases](https://github.com/sddy2512/relink/releases).
