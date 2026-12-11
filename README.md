# Rảnh Tay — bộ cài

Trang tải bộ cài Rảnh Tay, trợ lý marketing chạy ngay trên máy tính của doanh nghiệp.

## Tải về

Vào mục **[Releases](../../releases/latest)**, tải file `RanhTay-CaiDat-<phiên bản>.exe`.

## Cài đặt

1. Bấm đúp vào file vừa tải.
2. Windows có thể báo "Windows đã bảo vệ máy tính của bạn" (bộ cài chưa có chữ ký số): bấm **Thông tin thêm** → **Vẫn chạy**.
3. Mở Rảnh Tay, màn **Kích hoạt** hiện mã máy dạng `RT-XXXX-XXXX-XXXX`. Gửi mã đó cho người bán để nhận mã kích hoạt, dán vào và bấm **Kích hoạt**.

Cần Windows 10 hoặc 11, và một gói Claude của chính anh/chị. Dữ liệu doanh nghiệp nằm trên máy anh/chị, ở thư mục `Tài liệu\RanhTay`.

## Cập nhật

Tải bộ cài bản mới và bấm đúp. Dữ liệu và mã kích hoạt được giữ nguyên.

## Kiểm tra file

Mỗi bản có kèm file `.sha256.txt`. Trong PowerShell:

```powershell
Get-FileHash .\RanhTay-CaiDat-0.6.0.exe -Algorithm SHA256
```

Mã in ra phải trùng với mã trong file `.sha256.txt`.
