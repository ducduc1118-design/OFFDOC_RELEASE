<!-- OFFDOC download page -->
# OFFDOC 2.0.0.10

**Bản thử nghiệm · Windows x64 · Hoạt động ngoại tuyến**

Chọn một bộ cài theo công việc của bạn. Mỗi máy chỉ cần tải tệp EXE đúng vai trò.

| Tải xuống | Dùng khi bạn cần |
| --- | --- |
| **[Máy Quản lý](https://github.com/ducduc1118-design/OFFDOC_RELEASE/releases/download/v2.0.0.10/OFFDOC-MANAGER-2-0-0-10.exe)** | Nhập tài liệu, chạy OCR, sao lưu và tạo gói dữ liệu gửi đi |
| **[Máy Tra cứu](https://github.com/ducduc1118-design/OFFDOC_RELEASE/releases/download/v2.0.0.10/OFFDOC-READER-2-0-0-10.exe)** | Nhận gói, tìm kiếm và đọc tài liệu đã phát hành |
| **[Hướng dẫn sử dụng tiếng Việt (.txt)](https://github.com/ducduc1118-design/OFFDOC_RELEASE/releases/download/v2.0.0.10/OFFDOC-2.0.txt)** | Cài đặt, nâng cấp, mở kho cũ, sao lưu và chuyển dữ liệu |
| [Mã kiểm tra SHA-256](https://github.com/ducduc1118-design/OFFDOC_RELEASE/releases/download/v2.0.0.10/SHA256SUMS.txt) | Đối chiếu các tệp đã tải |

## Cài đặt hoặc cập nhật

1. Nếu đã dùng OFFDOC, hãy sao lưu và xác minh bản sao trước khi cập nhật. Giữ nguyên tài khoản Windows và khóa đang dùng.
2. Đóng OFFDOC rồi chạy tệp EXE phù hợp. Không cần gỡ bản cũ. Các tệp GitHub ghi **Source code** chỉ chứa trang hướng dẫn.
3. Mở OFFDOC và kiểm tra một tài liệu cũ cùng bản OCR trước khi gửi dữ liệu mới.

Bộ cài chưa ký số. Nếu Windows chặn, hãy dừng và liên hệ quản trị viên.

## Gửi dữ liệu giữa hai máy

- **Lần đầu** — Trên Máy Quản lý, mở **Sao lưu & chuyển dữ liệu**. Xuất tệp xác minh nguồn và tạo gói đầy đủ. Chọn nơi lưu rồi bấm **Mở thư mục chứa**. Gửi tệp xác minh và gói cho người nhận. Báo mã đối chiếu qua kênh riêng.
- **Những lần sau** — Tạo gói cập nhật và gửi theo thứ tự kỳ. Máy Tra cứu chọn **Nhận dữ liệu** rồi mở gói tương ứng.
- **Tương thích** — Hai máy từ 2.0.0.10 có thể chuyển một tệp `.offdoc` cho mỗi kỳ. Nếu máy nhận dùng 2.0.0.9, hãy chọn **Dạng gói → Thư mục** và gửi nguyên thư mục.

Gói dữ liệu chứa tài liệu đọc được. Chỉ chuyển qua kênh được đơn vị cho phép. Giữ riêng khóa quản lý và bản sao lưu.

[Xem các phiên bản OFFDOC](https://github.com/ducduc1118-design/OFFDOC_RELEASE/releases)
