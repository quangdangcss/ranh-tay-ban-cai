# Rảnh Tay — trợ lý marketing cho doanh nghiệp nhỏ

Rảnh Tay chạy ngay trên máy tính của doanh nghiệp: lập hồ sơ từ fanpage, tìm ý tưởng có căn cứ, viết bài, tạo poster và video, hẹn giờ đăng lên Facebook và các kênh khác. **Không có gì được đăng khi anh/chị chưa duyệt.**

**Miễn phí** (từ bản 0.10.0). Dữ liệu nằm trên máy anh/chị, Rảnh Tay dùng gói Claude của chính anh/chị.

![Bàn làm việc của Rảnh Tay](anh/ban-lam-viec.jpg)

## Ai phát hành

Rảnh Tay do **Lê Quang Đăng** làm và phát hành, cá nhân tại Việt Nam. Chưa có công ty, fanpage hay website riêng: **kho GitHub này là nơi phát hành chính thức duy nhất**. Mọi bộ cài thật đều nằm ở mục [Releases](../../releases) của kho `quangdangcss/ranh-tay-ban-cai`, kèm mã SHA-256.

- Chỉ tải từ đúng kho này. File `.exe` ai đó gửi qua Zalo, email hay link rút gọn thì đừng cài; tải lại từ đây.
- Liên hệ người phát hành: mở một mục ở [Issues](../../issues/new/choose).
- Bộ cài cài vào thư mục riêng của người dùng (`%LOCALAPPDATA%\Programs\RanhTay`), dữ liệu để ở `Tài liệu\RanhTay` trên máy anh/chị. Rảnh Tay không gửi dữ liệu về cho người phát hành (xem [Chính sách dữ liệu](CHINH-SACH-DU-LIEU.md)).
- Bộ cài chưa có chữ ký số nên Windows SmartScreen sẽ cảnh báo. Kiểm mã SHA-256 như mục "Kiểm tra file" bên dưới trước khi bấm "Vẫn chạy".

## Tải về

**[Tải bộ cài bản mới nhất](../../releases/latest)**: ở phần **Assets**, bấm vào:

- máy **Windows**: file `RanhTay-CaiDat-<phiên bản>.exe`;
- máy **Mac chip Apple** (M1 trở lên, macOS 12 trở lên): file `RanhTay-<phiên bản>-mac-arm64.dmg` (có từ bản 0.14.0). Máy Mac chip Intel chưa cài được.

Cần có:

- Windows 10 hoặc 11, hoặc máy Mac chip Apple;
- một gói Claude (Pro trở lên) của chính anh/chị;
- Google Chrome (để Rảnh Tay đọc trang và đăng bài bằng tài khoản anh/chị đã đăng nhập).

## Cài đặt

1. Bấm đúp vào file vừa tải.
2. Windows có thể báo "Windows đã bảo vệ máy tính của bạn" (bộ cài chưa có chữ ký số): bấm **Thông tin thêm** → **Vẫn chạy**.
3. Rảnh Tay mở ra: làm theo màn **Chuẩn bị máy**, rồi bấm **Bắt đầu ngay** để Rảnh Tay hướng dẫn thiết lập (7 bước, khoảng 40 phút).

![Hướng dẫn thiết lập: nút Bắt đầu ngay](anh/thiet-lap-bat-dau-ngay.jpg)

Bảy bước thiết lập: kiểm tra máy · hồ sơ doanh nghiệp · logo, màu và quy tắc poster · khóa Gemini và GPT (không bắt buộc) · trang học ý tưởng · kết nối Facebook và TikTok · ba bài mẫu.

![Thanh tiến độ 7 bước thiết lập](anh/thiet-lap-7-chang.jpg)

### Cài trên máy Mac

1. Bấm đúp file `.dmg`, kéo biểu tượng **RanhTay** vào thư mục **Ứng dụng (Applications)**. Đừng mở thẳng từ trong file `.dmg`.
2. Mở **RanhTay** trong Ứng dụng. Bản Mac chưa có chữ ký của Apple nên lần đầu macOS chặn: bấm **Xong**, rồi vào quả táo → **Cài đặt hệ thống** → **Quyền riêng tư và bảo mật**, kéo xuống phần **Bảo mật**, bấm **Vẫn mở** ở dòng "RanhTay đã bị chặn", nhập mật khẩu máy, bấm **Mở**. Chỉ làm một lần.
3. macOS hỏi cho Rảnh Tay dùng thư mục **Tài liệu**: bấm **Cho phép** (dữ liệu nằm ở `Tài liệu/RanhTay`).
4. Làm tiếp như máy Windows từ màn **Chuẩn bị máy**.

Khác với Windows: không có biểu tượng ở thanh menu (đóng cửa sổ thì Rảnh Tay vẫn chạy ngầm; muốn tắt vào **Cài đặt → Thoát Rảnh Tay**); chưa hẹn được giờ đánh thức máy đang ngủ, nên vào giờ có lịch để máy cắm sạc và không gập máy.

## Cập nhật

Tải bộ cài bản mới và bấm đúp (máy Mac: kéo RanhTay bản mới vào Ứng dụng, chọn **Thay thế**). Dữ liệu được giữ nguyên. Xem có gì mới ở [Nhật ký thay đổi](NHAT-KY-THAY-DOI.md).

## Kiểm tra file

Mỗi bản có kèm file `.sha256.txt`. Trong PowerShell:

```powershell
Get-FileHash .\RanhTay-CaiDat-0.17.0.exe -Algorithm SHA256
```

Trên máy Mac, trong Terminal:

```bash
shasum -a 256 ~/Downloads/RanhTay-0.17.0-mac-arm64.dmg
```

Mã in ra phải trùng với mã trong file `.sha256.txt`. Mã của từng bản cũng ghi ở phần mô tả bản trong [Releases](../../releases) và trong [Nhật ký thay đổi](NHAT-KY-THAY-DOI.md); ba chỗ phải giống nhau.

## Báo lỗi, góp ý

Mở mục **[Issues](../../issues/new/choose)**, chọn **Báo lỗi** hoặc **Góp ý**. Issues là công khai: đừng dán khóa API, mật khẩu hay dữ liệu của khách hàng.

## Điều khoản và dữ liệu

Khi cài và dùng Rảnh Tay, anh/chị đồng ý với các văn bản dưới đây. Xin đọc kỹ, nhất là phần về tài khoản mạng xã hội.

- **[Điều khoản sử dụng](DIEU-KHOAN-SU-DUNG.md):** phần mềm miễn phí, cung cấp nguyên trạng, không bảo hành. Anh/chị tự chịu trách nhiệm về tài khoản và nội dung đăng; tác giả **không chịu trách nhiệm** khi tài khoản Facebook, TikTok hay bất kỳ nền tảng nào bị khóa, hạn chế hay mất dữ liệu.
- **[Chính sách dữ liệu](CHINH-SACH-DU-LIEU.md):** dữ liệu ở đâu, đi tới những dịch vụ nào.
- **[Giấy phép phần mềm bên thứ ba](GIAY-PHEP-BEN-THU-BA.md):** FFmpeg (GPL v3) và Node.js (MIT) đi kèm bộ cài.

Rảnh Tay không phải phần mềm mã nguồn mở. Kho này chỉ chứa bộ cài và tài liệu.
