# Nhật ký thay đổi Rảnh Tay

Bản mới nhất ở trên cùng. Tải bộ cài ở mục [Releases](../../releases/latest).

## 0.19.0 — 02/01/2027

- **Dùng được khóa Gamikey để tạo ảnh:** khóa mua ở Gamikey AI API (gamikey.com/ai-api, dạng `sk-` kèm 64 ký tự) dán vào ô khóa GPT trong Cài đặt như khóa GPT thường, không phải nhập thêm gì. Rảnh Tay nhận ra khóa Gamikey và gọi máy chủ của Gamikey (ai.gamikey.com) thay cho OpenAI; mục Cài đặt ghi "qua Gamikey". Bản trước báo khóa này không đúng. Khi dùng khóa Gamikey, nội dung gửi đi để tạo ảnh (đề bài, logo, ảnh gửi kèm) đi qua máy chủ của Gamikey, theo chính sách của Gamikey. Tạo ảnh qua Gamikey có lúc chậm hơn, Rảnh Tay chờ tối đa 5 phút mỗi ảnh. Giọng đọc GPT cho video chưa được thử với khóa Gamikey; cần giọng đọc thì dùng VieNeu hoặc khóa OpenAI chính hãng.
- **Mã SHA-256:** `RanhTay-CaiDat-0.19.0.exe`: `2976b61a520ca23a0c2b67d2fb8ea4d394e228148c665f4fc7dd853f35000bed`; `RanhTay-0.19.0-mac-arm64.dmg`: `8ffc321034e4b10f4e2d5c82fd3262f725e6b9a9bf1c1760e78d7a21b06fa133`

## 0.18.0 — 29/12/2026

- **Tải video có sẵn lên app:** màn Ảnh và video có nút "Tải video lên" (chọn một hay nhiều video, có hiện phần trăm). Cũng có thể đính kèm hoặc kéo thả video vào khung trò chuyện. Nhận file mp4, mov, webm, tối đa 300MB mỗi video; file khác loại (avi, mkv…) thì đổi sang mp4 trước. Video nằm trong thư mục `video` trên máy anh/chị. Dưới mỗi video chưa gắn bài có nút "Viết bài cho video này": anh/chị viết thêm video nói về gì (Rảnh Tay không xem được nội dung video), Rảnh Tay soạn bài kèm video đó; bài vẫn phải được anh/chị duyệt mới đăng. Rảnh Tay không cắt, không sửa video anh/chị đưa vào và không xóa khi bỏ bài; chưa có nút xóa video trong app, muốn xóa thì xóa file trong thư mục `video`.
- **Bỏ phần làm video AI:** Rảnh Tay chỉ còn làm video graphic (video ngắn dựng từ chữ, ảnh, logo và màu của doanh nghiệp). Các nút và hướng dẫn làm video AI qua Google Flow đã gỡ; việc video AI cũ đang dở vẫn hiện trong bảng "Video đang làm".
- **Bình luận seeding nhiều dòng:** nếu quy định riêng của doanh nghiệp có dòng `Bố cục bình luận: nhieu-dong`, bình luận được viết thành 2–3 đoạn ngắn và đăng đúng chỗ xuống dòng. Không có dòng đó thì bình luận vẫn một đoạn như cũ. Sửa chỗ xuống dòng sau khi duyệt thì phải duyệt lại. Đăng nhiều dòng chậm hơn một chút.
- **Quy định riêng dài không còn bị cắt:** Rảnh Tay đọc được quy định riêng dài gấp khoảng hai lần trước (khoảng 6.500 ký tự) trong mỗi lượt làm việc.
- **Mã SHA-256:** `RanhTay-CaiDat-0.18.0.exe`: `c97aeb57d952bb92db26ecb51bb1d4d7b98cc3df87e1bd5965f83290ac73d940`; `RanhTay-0.18.0-mac-arm64.dmg`: `3daaa692fa751ddd49156994fb22b8877da97da1c127c3e69d1d8dc3ecd7c489`

## 0.17.0 — 16/12/2026

- **Bình luận seeding có mã sản phẩm và ảnh:** ở nhóm cho đăng bán, khi nick và nhóm đã qua 7 ngày đầu, bình luận trả lời đúng ý khách, cuối có câu mời ghé cửa hàng kèm địa chỉ, có thể nêu 1 mã sản phẩm hợp câu hỏi và kèm 1 ảnh của đúng sản phẩm đó. Danh mục sản phẩm (mã, tên, dùng cho chỗ nào, ảnh) anh/chị gửi cho Rảnh Tay trong trò chuyện. Thẻ duyệt hiện mã và ảnh; đổi mã hay ảnh thì phải duyệt lại. Nhóm khác giữ như cũ: không câu mời, không mã, không ảnh.
- **Thẻ bình luận dễ đọc hơn:** hiện "Bài đang được bình luận nói gì" ở trên, "Bình luận đề xuất" ở dưới.
- **Seeding đăng nhóm chỉ dùng bài đã duyệt:** bỏ các nút nhờ Rảnh Tay soạn bài mới cho nhóm; muốn đưa bài vào nhóm thì tích "Seeding hội nhóm" trên bài đã duyệt (đúng chữ, ảnh, video). Tùy chọn "Bài quảng cáo thường trực" đã ngừng.
- **Mã SHA-256:** `RanhTay-CaiDat-0.17.0.exe`: `deaad45a671043f0688ba911ff020f5ecdc88a4d1f702369c3308953b64b9178`; `RanhTay-0.17.0-mac-arm64.dmg`: `14508eb722b8e00d05185030d723f1da6808623010cf7ecbe4f2db61b8a11e41`

## 0.16.0 — 16/12/2026

- **Lịch xếp bài theo khung giờ đăng:** mục Cài đặt có khối "Khung giờ đăng mỗi ngày" (ngày thường, Chủ nhật riêng; ghi "nghỉ" thì Chủ nhật không xếp bài). Bài chờ duyệt được xếp vào các khung còn trống, một ngày nhiều bài. Rảnh Tay soạn bài (kể cả lượt tự chạy) ghi sẵn "Giờ dự kiến" theo khung; các nút duyệt điền sẵn giờ đó, anh/chị vẫn phải bấm duyệt thì bài mới được hẹn. Lần đầu mở bản này, bài đang chờ duyệt được xếp lại theo khung một lần.
- **Xóa bài thì xóa luôn ảnh, video Rảnh Tay tạo cho bài:** hộp hỏi lại ghi rõ số file sẽ bị xóa hẳn, không lấy lại được. Chỉ xóa khi mọi bài dùng file đó đều đã bỏ; ảnh, video anh/chị tự đưa vào, logo, poster mẫu không bao giờ bị xóa. Lần đầu mở bản này, app dọn một lượt ảnh, video Rảnh Tay tạo cho các bài đã bỏ từ trước (theo đúng quy tắc trên).
- **Ngân hàng ý tưởng chia 3 tab:** "Ý tưởng bài viết", "Ý tưởng ảnh, video", "Dùng chung", có số đếm. Bỏ hàng bộ lọc, chỉ hiện ý chưa dùng. Ý ảnh, video có nút "Làm video". Ý cũ được tự xếp theo kênh và chủ đề, không rõ thì vào "Dùng chung".
- **Khối ảnh chỉ hiện ảnh tạo hôm nay:** nút "Xem tất cả ảnh" mở thư mục ảnh trên máy.
- **Mã SHA-256:** `RanhTay-CaiDat-0.16.0.exe`: `03a3c4d75fb9b7050aeaa3c13591e2745130a8047eba36feb9d2ec742c5a76bb`; `RanhTay-0.16.0-mac-arm64.dmg`: `e23d93c7aef9f5393fa4e5793fe26a64ca1dd7319beb7992cc73fa5130850ea4`

## 0.15.0 — 16/12/2026

- **Giọng đọc video VieNeu, miễn phí:** màn Giọng đọc video cho chọn nguồn giọng VieNeu (chạy ngay trên máy, không tốn phí, giọng Việt tự nhiên) hoặc GPT. Có 25 giọng, mặc định "Trúc Ly", có nút nghe thử. Máy chưa có VieNeu thì app đề xuất cài: cần Python 3.10 trở lên, khoảng 2 GB ổ đĩa, mất 10–30 phút; chỉ cài khi anh/chị bấm "Cài VieNeu". Giọng VieNeu hơi nhanh, chưa chỉnh được tốc độ.
- **Quét ý tưởng tốn ít lượt dùng Claude hơn:** Rảnh Tay lấy số liệu bài trên Facebook bằng một đoạn đọc gọn thay cho đọc cả trang (chỉ đọc, không bấm gì, không lấy tên người); nhớ mốc từng trang trong 14 ngày nên lần sau chỉ đọc bài mới; chấm điểm trước rồi mới đọc bình luận (10–15 bình luận mỗi bài); trang đã lâu không đăng bài mới thì dừng sớm và báo anh/chị.
- **Xem lượt dùng Claude:** mỗi lượt Rảnh Tay chạy được ghi số token và chi phí ước tính; mục Cài đặt có dòng "7 ngày qua".
- **Nút "Xóa bài"** ở cuối thẻ bài: hỏi lại rồi chuyển mọi bản chưa đăng sang mục "Đã bỏ", hủy lịch hẹn nếu có. File bài vẫn còn trên máy, chọn lọc "Đã bỏ" là xem lại được.
- **Bài nhiều kênh chỉ còn một nút duyệt:** mỗi tab chỉ còn ô giờ đăng, anh/chị đổi giờ ở đó rồi bấm "Duyệt cả bài".
- **Mã SHA-256:** `RanhTay-CaiDat-0.15.0.exe`: `0067cc6eaaded2ce1938858e9ad5fa60e74fd67d708ba4100bc945379e3dc084`; `RanhTay-0.15.0-mac-arm64.dmg`: `f133c5e0078ee1e7b59bc522ec72988fc2163a6914b23399f659f831c97054fd`

## 0.14.0 — 16/12/2026

- **Có bản cho máy Mac chip Apple** (M1 trở lên, macOS 12 trở lên): tải file `RanhTay-0.14.0-mac-arm64.dmg`, kéo vào Ứng dụng. Bản Mac chưa có chữ ký của Apple, lần mở đầu phải bấm "Vẫn mở" trong Cài đặt hệ thống (xem README). Khóa Gemini, GPT cất trong Keychain của máy Mac. Chưa hẹn được giờ đánh thức máy đang ngủ; muốn tắt Rảnh Tay thì vào Cài đặt → Thoát Rảnh Tay. Đây là bản Mac đầu tiên: gặp lỗi gì anh/chị báo ở Issues.
- **Bài viết tự nhiên hơn:** Rảnh Tay viết như người trong nghề gõ trên điện thoại, bỏ các câu sáo kiểu văn máy ("Dưới đây là…", "Không chỉ… mà còn…", "Tóm lại", từ ngữ thổi phồng, dấu gạch dài, dấu `**`). Áp cho bài fanpage, bản Threads, Instagram, TikTok, Zalo, bài và bình luận seeding, kịch bản video, và cả bài Gemini viết.
- **Mã SHA-256:** `RanhTay-CaiDat-0.14.0.exe`: `a06284c3f292abef5b34aa8e809ff4b26c49866db9de220e466ecb0156d8dbbe`; `RanhTay-0.14.0-mac-arm64.dmg`: `159364bb895b277223bc2217bfabe613eb89ee6ec7753eb9b5230099c0c80952`

## 0.13.0 — 14/12/2026

- **Tab Quy trình** (thay tab Lịch tự động): ghép các việc thành một sơ đồ: tìm ý tưởng → viết bài → tạo ảnh, video, bản cho kênh khác → anh/chị duyệt → đăng → seeding hội nhóm → báo cáo. Mỗi bước ghi rõ dùng công cụ gì. Có sẵn 4 mẫu, hẹn giờ cho quy trình tự chạy hoặc bấm "Chạy ngay". Quy trình nào cũng dừng ở bước "Anh/chị duyệt": không đăng gì khi anh/chị chưa duyệt.
- **Tạo quy trình bằng tin nhắn:** trong Trò chuyện có nhóm Quy trình. Anh/chị chỉ cần nhắn nhu cầu, ví dụ "mỗi sáng thứ Hai viết 5 bài có ảnh, có bản Threads". Chỗ nào chưa rõ (mấy bài, kênh nào, chạy lúc nào) Rảnh Tay hỏi lại, đủ rồi thì tạo quy trình kèm nút "Xem sơ đồ quy trình". Muốn sửa thì nhắn tiếp.
- **Tab Ảnh và video gọn hơn:** thiết lập xong logo, concept, ảnh thật thì chỉ còn phần tạo ảnh; nút nhỏ "Thiết lập lại" để mở lại các bước.
- **Mã SHA-256 của `RanhTay-CaiDat-0.13.0.exe`:** `cb65f00d9731ce66ffba6c7f855cad19f87a6aa7ca41dc43c54ab37419261ab5`
- **Sửa lỗi:** sửa quyền đăng nhóm của nick xong, mở lại bài là ô "Seeding hội nhóm" cập nhật ngay, không cần tải lại trang.

## 0.12.0 — 13/12/2026

- **Một bài, nhiều kênh:** trên thẻ bài có hàng "Đăng lên" (Facebook, Threads, Instagram, TikTok). Tích nhiều kênh thì Rảnh Tay viết các bản trong một lượt, mỗi kênh một tab có bộ đếm ký tự. "Duyệt cả bài" chỉ bấm được khi anh/chị đã xem hết các tab. Lịch gộp mỗi bài một ô, có chấm màu theo kênh.
- **Seeding hội nhóm dùng lại bài đã duyệt:** tích ô "Seeding hội nhóm" là Rảnh Tay đưa đúng chữ và ảnh của bài vào các nhóm anh/chị đã vào, sau bài fanpage. Nhóm không cho đăng bán thì tự bỏ số điện thoại, link và phần liên hệ. Rảnh Tay kiểm đúng nick, đúng nhóm, đúng chữ trước mỗi lần đăng.
- **Một Chrome cho mọi việc:** màn Kênh và tài khoản chỉ cần xác nhận Chrome có Claude đang đăng nhập đúng tài khoản Google và các mạng xã hội. Bỏ nick phụ.
- **Dùng Rảnh Tay qua Telegram:** lệnh nhanh, hỏi tự do bằng chữ; việc tốn tiền thì Rảnh Tay hỏi lại bằng nút "Làm". Có thể thêm người chỉ được xem.
- **Nút gửi tin chỉ điền sẵn câu vào ô nhắn**, anh/chị bấm Enter mới gửi.
- **Xóa doanh nghiệp** ngay trong khung chuyển doanh nghiệp.

## 0.11.0 — 13/12/2026

- **Gemini viết bài chính:** đã dán khóa Gemini thì mọi bài mới do Gemini viết theo dàn ý của Rảnh Tay, rồi Rảnh Tay đọc lại, sửa chỗ sai. Chưa có khóa Gemini thì Rảnh Tay tự viết như cũ. Gemini lỗi thì giữ bản Rảnh Tay và báo anh/chị.
- **Một bài nhiều ảnh:** chọn 1–5 ảnh cho một bài. Mỗi ảnh một vai (poster tiêu đề, chi tiết, so sánh, kêu gọi…), cùng màu và kiểu chữ, đăng thành một bài nhiều ảnh. Tạo N ảnh là N lần tính phí vẽ của GPT.
- **Poster mẫu gửi ngay trong khung trò chuyện:** gửi 2–3 poster anh/chị thích, Rảnh Tay học concept, bố cục để ảnh sau vẽ theo (tối đa 3 poster mẫu).
- **Bỏ giới hạn 2 việc tốn tiền mỗi lượt.** Thay vào đó, khi hướng dẫn lấy khóa GPT, Gemini, Rảnh Tay nhắc **đặt mức tiêu tối đa**: GPT chỉ nạp ít và tắt tự nạp thêm (auto-reload); Gemini bật trả phí thì đặt ngân sách và email cảnh báo. Sổ tay có khung cảnh báo riêng.
- **Màu chữ lấy đúng từ logo**, không còn hay đề xuất chữ trắng; chữ đặt trên nền màu đậm vẫn dùng trắng.
- **Trò chuyện gọn hơn:** câu hỏi dạng nút luôn hiện rõ câu hỏi; sang câu khác thì nút của câu trước tự thu gọn; có nút tròn cuộn nhanh xuống tin mới nhất.
- **Ô dán khóa** không còn bị trình duyệt tự điền sẵn.
- **Lời nhắc nhẹ nhàng hơn:** Rảnh Tay nhắc bằng "Rảnh Tay lưu ý: …" thay cho câu kiểu ra lệnh.
- **Tab Ý tưởng đứng trên Bài viết**, đúng thứ tự làm: ý tưởng trước, bài viết sau.
- **Đồng ý Điều khoản sử dụng** một lần khi mở app lần đầu.

## 0.10.0 — 13/12/2026

**Miễn phí từ bản này.**

- **Mở là dùng:** bỏ bước xin mã kích hoạt.
- **Hướng dẫn thiết lập lần đầu 7 bước (khoảng 40 phút):** nút "Bắt đầu ngay" ở trên cùng. Rảnh Tay cùng anh/chị lần lượt:
  1. kiểm tra máy;
  2. lập hồ sơ doanh nghiệp từ fanpage và website (nối Google Drive nếu muốn, có hướng dẫn xem bảng Google Sheet);
  3. logo, 3 màu và quy tắc cho poster;
  4. khóa Gemini và GPT (không bắt buộc, có hướng dẫn từng bước);
  5. chọn trang để học ý tưởng và tiêu chí quét;
  6. kết nối Facebook và TikTok;
  7. viết 3 bài mẫu có poster để anh/chị sửa, Rảnh Tay học theo chỗ anh/chị sửa.
- **Khóa Gemini, GPT dán vào ô riêng** trong khung trò chuyện, không thành tin nhắn. Lỡ dán khóa vào ô nhắn thường thì Rảnh Tay chặn lại và hỏi có lưu làm khóa không.
- **Đọc fanpage và website kỹ hơn** khi lập hồ sơ: đánh giá, Reels, bài ghim, ảnh bìa, quảng cáo đang chạy, nhiều trang website hơn.
- **Màn Ảnh và video** sắp lại thành 5 bước theo đúng thứ tự làm.
- **Kho ảnh** lấy được cả một thư mục Google Drive (cả thư mục con, ảnh HEIC của iPhone tự đổi sang JPG), lần sau chỉ lấy ảnh mới.
- **Ý tưởng bài viết có mức sàn:** chỉ lấy bài thật sự nhiều người xem (video từ 5.000 lượt xem, bài thường từ 50 tương tác). Nhắn Rảnh Tay để đổi mức này.

**Cũng có trong bản này** (các bản 0.7 đến 0.9 chỉ dùng nội bộ, nay phát cùng 0.10.0):

- **Trò chuyện:** câu hỏi dạng nút bấm, gợi ý câu nhắn tiếp (bấm Tab), các cuộc trò chuyện chia theo việc, nhờ Rảnh Tay làm hộ ngay trong chat (tạo ảnh, viết thêm bản, làm video…).
- **Ý tưởng có căn cứ:** chỉ lấy bài nổi bật hơn hẳn mức thường của trang, kèm số tương tác, điểm và bình luận tiêu biểu; nhớ ý anh/chị đã bỏ để không gợi ý lại.
- **Poster:** thư viện bố cục, yêu cầu thiết kế viết trước khi vẽ, học phong cách từ poster mẫu, tự soát chữ tiếng Việt trên ảnh.
- **Seeding trong nhóm:** bình luận đưa giải pháp thay vì quảng cáo, câu kết thay đổi, không bình luận trùng bài trong 30 ngày, nhịp nghỉ an toàn theo từng nick.
- **Duyệt bài qua Telegram** bằng nút bấm (bật khi cần); báo cáo hôm qua và sổ lỗi ở Bàn làm việc.
- **Tùy chọn nội dung** (mặc định tắt): bài quảng cáo thường trực, bản tin định kỳ, bản cho Zalo, Gemini viết nháp để Rảnh Tay soát.
- **Video:** giọng đọc tiếng Việt (cần khóa GPT), phụ đề chạy theo giọng, nhạc nền, bản chia sẻ cắt cảnh kêu gọi.

## 0.6.0 — 11/12/2026

- Tự tạo ảnh cho mọi bài; bấm ảnh để xem to.
- Kho ảnh chỉ chứa ảnh anh/chị đưa lên; ảnh trong kho dùng làm nguyên liệu cho poster.
- Lưu bài, ảnh, video lên Google Drive theo 5 thư mục.
