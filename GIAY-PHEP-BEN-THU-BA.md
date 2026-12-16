# Giấy phép phần mềm bên thứ ba

Bộ cài Rảnh Tay có kèm các phần mềm dưới đây. Mỗi phần mềm thuộc về tác giả của nó và theo giấy phép riêng của nó. [Điều khoản sử dụng Rảnh Tay](DIEU-KHOAN-SU-DUNG.md) không hạn chế quyền mà các giấy phép này trao cho anh/chị.

## FFmpeg

- **Dùng để:** xuất video (ghép cảnh, giọng đọc, nhạc nền thành file mp4).
- **Nằm ở:** `app\07-Dung-video\ffmpeg\ffmpeg.exe` trong thư mục cài Rảnh Tay (Windows); `RanhTay.app/Contents/Resources/app/07-Dung-video/ffmpeg/ffmpeg` (Mac, từ bản 0.14.0).
- **Bản kèm trong bản Mac 0.14.0:** FFmpeg 9.1, bản dựng tĩnh macOS arm64 của Martin Riedl (https://ffmpeg.martin-riedl.de), phát hành nguyên bản, chỉ thêm chữ ký ad-hoc để chạy được trên máy chip Apple.
- **Bản kèm trong Rảnh Tay 0.10.0:** FFmpeg 9.1, bản dựng "full" của gyan.dev (https://www.gyan.dev/ffmpeg/builds/).
- **Giấy phép:** GNU General Public License phiên bản 3 (GPL v3), toàn văn tại https://www.gnu.org/licenses/gpl-3.0.html.
- **Bản quyền:** Copyright (c) 2000-2026 the FFmpeg developers. Trang chủ: https://ffmpeg.org.
- Rảnh Tay gọi `ffmpeg.exe` như một chương trình riêng; Rảnh Tay **không sửa** và **không liên kết** mã của FFmpeg. File `ffmpeg.exe` được phát hành nguyên bản như bản dựng gốc.
- **Mã nguồn:** mã nguồn FFmpeg có tại https://ffmpeg.org/download.html và kho https://git.ffmpeg.org/ffmpeg.git. Theo GPL v3, trong vòng ba năm kể từ ngày phát hành mỗi bản Rảnh Tay, bất kỳ ai cũng có thể yêu cầu bản mã nguồn tương ứng của đúng bản FFmpeg đi kèm, bằng cách mở một mục trong [Issues](../../issues) của kho này; chỉ tính chi phí sao chép thực tế (nếu có).

## Node.js

- **Dùng để:** chạy phần lõi của Rảnh Tay.
- **Nằm ở:** `node\node.exe` trong thư mục cài Rảnh Tay (Windows); `Contents/Resources/node/node` trong RanhTay.app (Mac, bản macOS arm64 cùng số bản).
- **Bản kèm trong Rảnh Tay 0.10.0:** Node.js v26.13.1.
- **Giấy phép:** MIT, cùng giấy phép của các thành phần mà Node.js đóng gói sẵn, toàn văn tại https://github.com/nodejs/node/blob/main/LICENSE.
- **Bản quyền:** Copyright Node.js contributors. All rights reserved. Trang chủ: https://nodejs.org.

Toàn văn giấy phép MIT của Node.js:

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to
deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
IN THE SOFTWARE.
```

## Phần mềm anh/chị tự cài, không nằm trong bộ cài

**VieNeu-TTS** (giọng đọc tiếng Việt cho video, từ bản 0.15.0): không nằm trong bộ cài. Khi anh/chị bấm "Cài VieNeu" trong màn Giọng đọc video, Rảnh Tay tạo một môi trường Python riêng trên máy và cài gói `vieneu` từ PyPI (kho gói Python chính thức); mô hình giọng do gói này tải về từ nơi phát hành của tác giả VieNeu. Mã nguồn và mô hình dùng theo giấy phép Apache-2.0 (dùng cho kinh doanh được). Rảnh Tay cần Python 3.10 trở lên, anh/chị tự cài nếu máy chưa có.

Rảnh Tay làm việc cùng các phần mềm và dịch vụ sau nhưng **không** phát hành lại chúng: Claude Code (Anthropic), Google Chrome và tiện ích Claude cho Chrome, Microsoft Windows và .NET Framework, Microsoft Edge (cửa sổ app). Màn Chuẩn bị có thể giúp tải Claude Code từ trang chính thức của Anthropic. Mỗi phần mềm theo điều khoản của nhà cung cấp.
