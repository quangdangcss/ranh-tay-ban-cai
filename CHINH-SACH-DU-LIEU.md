# Chính sách dữ liệu Rảnh Tay

Có hiệu lực từ ngày 13/12/2026, áp dụng cho Rảnh Tay từ bản 0.10.0. Đọc cùng [Điều khoản sử dụng](DIEU-KHOAN-SU-DUNG.md).

## Tóm tắt

- Rảnh Tay chạy **trên máy của anh/chị**. Tác giả **không có máy chủ** cho Rảnh Tay và **không nhận, không lưu, không xem** dữ liệu của anh/chị.
- Rảnh Tay **không gửi thống kê sử dụng, không theo dõi, không quảng cáo**.
- Dữ liệu chỉ rời khỏi máy khi Rảnh Tay gọi tới **dịch vụ mà chính anh/chị đã chọn và đăng nhập** (Claude, GPT, Gemini, Google Drive, Telegram, các mạng xã hội). Ở đó, dữ liệu theo chính sách của nhà cung cấp dịch vụ đó.

## 1. Rảnh Tay lưu gì, ở đâu

| Dữ liệu | Nơi lưu trên máy |
|---|---|
| Hồ sơ doanh nghiệp, bài viết, ý tưởng, ảnh, video, báo cáo, lịch, lịch sử trò chuyện | `Tài liệu\RanhTay` (`%USERPROFILE%\Documents\RanhTay`) |
| Khóa API (Gemini, GPT), mã bot Telegram | `%APPDATA%\RanhTay`, mã hóa bằng DPAPI của Windows (chỉ tài khoản Windows của anh/chị mở được) |
| Sổ duyệt (bài nào anh/chị đã bấm duyệt, hẹn giờ lúc nào) | `%LOCALAPPDATA%\RanhTay` |
| Ghi nhận anh/chị đã đồng ý Điều khoản sử dụng (phiên bản điều khoản, thời điểm) | `%APPDATA%\RanhTay\dong-y-dieu-khoan.json` (từ bản 0.11.0) |
| Nhật ký token: mỗi lượt Rảnh Tay chạy dùng bao nhiêu token, chi phí ước tính, việc gì (không chứa nội dung bài hay tin nhắn) | `Tài liệu\RanhTay\_app\nhat-ky-token.jsonl` (từ bản 0.15.0) |
| Giọng đọc VieNeu (môi trường Python và mô hình giọng, chỉ có khi anh/chị bấm Cài VieNeu) | `%LOCALAPPDATA%\RanhTay\vieneu-venv` (Mac: `~/Library/Application Support/RanhTay/vieneu-venv`) (từ bản 0.15.0) |

Trên **máy Mac** (từ bản 0.14.0): dữ liệu doanh nghiệp vẫn ở `Tài liệu/RanhTay`; khóa API, mã bot Telegram, sổ duyệt và ghi nhận đồng ý điều khoản ở `~/Library/Application Support/RanhTay`. File khóa được mã hóa, chìa để mở cất trong **Keychain** của tài khoản macOS (chỉ tài khoản Mac của anh/chị mở được).

- Khóa API **không** nằm trong thư mục dữ liệu, không lên Google Drive hay Google Sheet, và Claude chạy trong Rảnh Tay không được phép đọc khóa.
- Rảnh Tay **không lưu mật khẩu** Facebook, TikTok, Google hay bất kỳ tài khoản nào. Anh/chị tự đăng nhập trong Chrome của mình.
- Gỡ Rảnh Tay thì chương trình bị xóa, **dữ liệu được giữ lại**. Muốn xóa hẳn, anh/chị tự xóa ba thư mục trên.
- Từ bản 0.16.0, khi anh/chị bấm "Xóa bài" (hoặc nhờ Rảnh Tay bỏ một bài), ảnh, video **Rảnh Tay tạo** cho bài đó bị xóa hẳn khỏi máy nếu không còn bài nào khác dùng. Ảnh, video anh/chị tự đưa vào không bị xóa.
- Từ bản 0.17.0, danh mục sản phẩm anh/chị gửi (mã, tên, ảnh) được lưu trong thư mục dữ liệu trên máy (`ho-so/san-pham.md`); ảnh sản phẩm chỉ được đăng kèm bình luận sau khi anh/chị duyệt đúng bình luận đó.

## 2. Khi nào dữ liệu rời khỏi máy

| Dịch vụ | Gửi đi những gì | Khi nào |
|---|---|---|
| **Anthropic (Claude, Claude Code)** | Tin nhắn của anh/chị, hồ sơ doanh nghiệp, bộ nhớ và quy định riêng, nội dung bài, file anh/chị gửi kèm, nội dung trang web và mạng xã hội Rảnh Tay đọc giúp | Mỗi lượt Rảnh Tay làm việc, bằng tài khoản Claude của anh/chị |
| **OpenAI (GPT)** | Nội dung bài và yêu cầu thiết kế để tạo poster (một hoặc nhiều ảnh cho một bài); logo, ảnh trong Kho ảnh và poster mẫu gửi kèm khi vẽ; lời đọc để tạo giọng cho video; poster mẫu khi rút phong cách | Chỉ khi anh/chị đã dán khóa GPT và dùng các tính năng này |
| **Gamikey (cổng trung gian tới GPT)** | Đúng những thứ ở dòng OpenAI (GPT) phía trên, đi qua máy chủ của Gamikey (ai.gamikey.com) thay cho máy chủ OpenAI | Từ bản 0.19.0: chỉ khi khóa anh/chị dán vào ô GPT là khóa Gamikey. Dùng khóa OpenAI chính hãng thì không có gì gửi tới Gamikey |
| **Google Gemini** | Dàn ý và bản nháp bài do Rảnh Tay soạn (gồm thông tin được nói công khai trong hồ sơ doanh nghiệp) để Gemini viết bài chính; nội dung, ý tưởng để viết thêm một bản bài | Từ bản 0.11.0: khi anh/chị đã dán khóa Gemini, mỗi bài mới được gửi Gemini viết. Không dán khóa Gemini thì không gửi gì |
| **Google Drive, Google Sheets** | Bài, ảnh, video, bản sao lưu hồ sơ | Chỉ khi anh/chị nối Drive hoặc Sheet |
| **Telegram** | Bài cần duyệt, thông báo; từ bản 0.12.0 thêm câu trả lời của Rảnh Tay cho lệnh và câu hỏi anh/chị (hoặc người anh/chị cho phép) nhắn tới bot | Chỉ khi anh/chị tự ghép bot Telegram trong app |
| **Facebook, TikTok, Instagram, Threads, Zalo…** | Bài, bình luận, ảnh, video anh/chị đã duyệt đăng | Chỉ khi anh/chị duyệt hoặc hẹn đăng |

Giọng đọc VieNeu (từ bản 0.15.0) chạy ngay trên máy: lời đọc của video **không** gửi đi đâu. Lúc cài, máy chỉ tải về mã nguồn và mô hình giọng, không gửi dữ liệu của anh/chị.

Tác giả không đứng giữa các luồng này và không kiểm soát việc các nhà cung cấp lưu trữ, dùng hay xử lý dữ liệu. Anh/chị nên đọc chính sách của từng nhà cung cấp.

## 3. Dữ liệu của người khác

Khi Rảnh Tay đọc trang, nhóm, bình luận công khai để tìm ý tưởng, Rảnh Tay chỉ ghi những trích dẫn ngắn và không ghi tên người bình luận. Anh/chị chịu trách nhiệm dùng dữ liệu của người khác đúng pháp luật về bảo vệ dữ liệu cá nhân.

## 4. Bảo vệ dữ liệu

Rảnh Tay có các biện pháp cơ bản (khóa mã hóa bằng DPAPI trên Windows, Keychain trên Mac, không đưa khóa và mật khẩu vào lời nhắc gửi Claude, máy chủ nội bộ chỉ nghe trên máy). Tuy vậy, an toàn của dữ liệu phụ thuộc chủ yếu vào máy tính của anh/chị. Anh/chị tự đặt mật khẩu Windows, cài phần mềm diệt virus, sao lưu thư mục `Tài liệu\RanhTay` và không cho người lạ dùng máy. Tác giả không chịu trách nhiệm khi dữ liệu bị mất hay bị lộ (Điều khoản sử dụng, mục 6).

## 5. Thay đổi chính sách

Chính sách này có thể được sửa. Bản mới đăng tại kho GitHub này và có hiệu lực từ ngày đăng.

## 6. Liên hệ

Câu hỏi về dữ liệu: mục [Issues](../../issues) của kho này. Đừng dán khóa API, mật khẩu hay dữ liệu của khách hàng vào Issues, vì Issues là công khai.
