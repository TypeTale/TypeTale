# TypeTale · Lịch sử cập nhật

[简体中文](../../README.md#更新日志) · [繁體中文](../zh-Hant/CHANGELOG.md) · [English](../en-US/CHANGELOG.md) · [日本語](../ja-JP/CHANGELOG.md) · [한국어](../ko-KR/CHANGELOG.md) · [Español](../es-ES/CHANGELOG.md)<br>
[Português](../pt-BR/CHANGELOG.md) · **Tiếng Việt** · [Français](../fr-FR/CHANGELOG.md) · [Deutsch](../de-DE/CHANGELOG.md) · [Bahasa Indonesia](../id-ID/CHANGELOG.md) · [Русский](../ru-RU/CHANGELOG.md)

[Quay lại TypeTale](./README.md) · [Lịch sử đầy đủ bằng tiếng Trung giản thể](../../README.md#更新日志)

## v9.1.103

### 1. Mô hình và tạo nội dung

**1.1** Bổ sung HappyWan bản ưu đãi, tiêu chuẩn và Prime, hỗ trợ 480p, 720p và 1080p cho video dài 2–45 giây.

| CNY mỗi giây tại thời điểm phát hành | 480p | 720p | 1080p |
| --- | ---: | ---: | ---: |
| HappyWan (Ưu đãi) | 0.15 | 0.30 | 0.60 |
| HappyWan | 0.26 | 0.51 | 1.02 |
| HappyWan Prime | 0.43 | 0.86 | 1.71 |

**1.2** Chế độ Nhanh và Chất lượng cao tự chọn mô hình ảnh và đổi khi tạo thất bại. Thêm MiniMax H3 và omni-image-2.6 (flare và sunburst).

**1.3** Thêm lựa chọn Chất lượng cao và Tiết kiệm cho mô hình ngôn ngữ. Danh sách rút gọn có MiniMax-M4 và step-5. Các lựa chọn cũ vẫn dùng được.

**1.4** Hai chế độ tạo video tham chiếu hỗ trợ câu lệnh cho khung đầu và cuối. Chuẩn hóa tên nhóm mô hình trong Jimeng CLI.

**1.5** Chuyển mã tăng tính tương thích, cho phép sửa màn hình đen khi cần và trích khung cuối chính xác hơn.

**1.6** Cảnh không còn kẹt ở trạng thái đang tạo khi nền tảng báo lỗi.

### 2. Từ văn bản đến video

**2.1** Dự án mới dùng một ô câu lệnh cho từng cảnh, tự thêm phong cách hình ảnh và yêu cầu không có phụ đề. Dự án cũ giữ nguyên.

**2.2** Các cảnh liên tiếp cùng bối cảnh dùng ảnh chụp không gian trước đó thay cho video đính kèm tự động.

**2.3** Đánh giá bên dưới các phiên bản video. Màn hình lớn có thêm chỗ cho video và kết quả trực tiếp khi lên ý tưởng và trích xuất.

**2.4** Tác vụ ý tưởng tiếp tục khi mở lại dự án. Bỏ giới hạn tổng thời lượng hai giờ khi tạo hàng loạt.

**2.5** Sửa lỗi lẫn tư liệu giữa các dự án chạy đồng thời, lỗi tải mô hình và ước tính khi tra giá chậm, lỗi ghép cảnh và nhận diện ánh sáng.

### 3. TypeTale Agent và sáng tạo bằng AI

**3.1** Kéo ảnh, video vào trang tạo dự án để trợ lý nhận diện nội dung và tạo dự án.

**3.2** Hỗ trợ MiniMax-M4 và step-5. Tải danh sách trò chuyện nhanh hơn.

### 4. Giao diện tùy chỉnh và xưởng thiết kế

**4.1** Tiếp tục trong cuộc trò chuyện mới. Hội thoại cũ được lưu ở chế độ chỉ đọc. Rút gọn ngữ cảnh để giảm mức sử dụng.

**4.2** Bật hoặc cài tiện ích cần thiết bằng một lần nhấp. Có thể phát hành tiện ích phụ thuộc riêng cùng giao diện.

### 5. Bảng vẽ, Jimeng CLI và Skill

**5.1** Sửa lỗi tạo ảnh trên bảng vẽ cục bộ, gia hạn đăng nhập và lưu kết quả. Tăng thời gian chờ gửi tác vụ lên 3 phút.

**5.2** Jimeng CLI đợi đến khi có kết quả hoặc người dùng hủy.

**5.3** Sửa lỗi nhảy tiến độ, không nối lại được tác vụ đang chạy và báo nhầm lỗi tạo dự án.

### 6. Dựng lại video, chuyển đổi kịch bản và xuất tệp

**6.1** Đặt thời lượng tối đa cho từng cảnh. Cải thiện việc đo thời lượng và trích xuất khung hình, phụ đề, âm thanh.

**6.2** Chuyển đổi kịch bản có hiển thị tiến độ và xử lý quá hạn. Sửa dấu phân cách trong mẫu mã hóa, khôi phục khi phân tích lỗi và tiếp tục sau khi khởi động lại.

**6.3** Sửa phụ đề ghi vào MP4 và ảnh tham chiếu trong công cụ ảnh. Không mở thư mục trống khi không có gì để xuất.

## v9.1.88

### 1. Giao diện tùy chỉnh và chợ ứng dụng

**1.1** Thêm giao diện vào dự án, thanh bên, cài đặt, thư viện và trang tạo dự án.

**1.2** Trò chuyện với AI trong xưởng để tạo hoặc chỉnh giao diện ngay cả sau khi cài.

**1.3** Phát hành, mua, cài đặt, cập nhật và gỡ giao diện trên chợ.

**1.4** Nhấn giữ để sắp xếp nút ở thanh bên, bộ chuyển giao diện, thư viện và cài đặt. Có thể ẩn hoặc khôi phục nút mặc định.

### 2. Bảng vẽ

**2.1** Bảng vẽ tích hợp trên máy mở và chuyển nhanh hơn, đồng thời hỗ trợ giao diện tùy chỉnh.

### 3. Biên tập và xuất tệp

**3.1** Xuất thẳng MP4, chọn độ phân giải, tốc độ khung hình, âm thanh gốc, lồng tiếng, nhạc và phụ đề.

**3.2** Thêm chuyển cảnh, tốc độ, phụ đề, hiệu ứng mờ dần và nhập tệp từ máy.

**3.3** Chuyển giữa Eleven Music v2 và MiniMax Music 2.6 với ước tính chi phí theo thời gian thực.

**3.4** Ảnh xem trước và ảnh thu nhỏ giữ đúng tỷ lệ, không cắt ảnh dọc.

**3.5** Sửa video dài bị cắt, phát tiếp khi đổi trang và lỗi âm lượng hay tắt nhạc.

**3.6** Tăng tốc nâng độ phân giải khi xuất, sửa lỗi chọn nhầm nhiều cột.

### 4. Ngôn ngữ

**4.1** Thêm tiếng Trung phồn thể, Anh, Nhật, Hàn, Tây Ban Nha, Bồ Đào Nha, Pháp, Đức, Việt, Indonesia và Nga, nâng tổng số lên 12 ngôn ngữ.

**4.2** Xuất mẫu và nhập gói trong cài đặt. Các gói đã nhập được giữ khi cập nhật.

### 5. Mô hình và công cụ video

**5.1** TypeTale bổ sung Seedance 2.5 Flash cho video và các mô hình ngôn ngữ sau.

- OmniO-6.2-astra / OmniO-6.2-sol
- qwen4-max / qwen3.8-flash / qwen3.8-omni-flash
- GLM 5.2 / 5.3 / 5.3 Flash

**5.2** Thêm tùy chọn video liền mạch, tự nhận diện và xóa phụ đề, nâng độ phân giải trên đám mây.

### 6. TypeTale Agent

**6.1** Mở cho mọi người. Dùng F1 thay cho nút trên thanh tiêu đề để chuyển giữa không gian làm việc và trợ lý.

**6.2** Thêm giao diện sáng tối, tham chiếu @, tự đưa thẻ được chọn bên phải vào hội thoại, thẻ tab và tự hoàn thành.

**6.3** Chạy nền, xem phí từng lượt và thông báo hoàn tất. Mặc định chỉ xác nhận thao tác mất phí.

**6.4** Sao chép Skill sang công cụ AI khác bằng một cú nhấp. Kéo hoặc dán tệp nén và thư mục để nhập.

### 7. Từ văn bản đến video

**7.1** Chọn mô hình ảnh, video và độ dài tối đa mỗi đoạn. Nếu giới hạn mới ngắn hơn, quay lại mô hình cũ hoặc chỉ tạo đoạn phù hợp.

**7.2** Tải toàn bộ ảnh tư liệu và lưu tự động. Chuyển phiên bản video theo cảnh, dừng và tiếp tục tạo câu lệnh.

**7.3** Biến thể nhân vật dùng được ảnh gốc. Cảnh thiếu ảnh tham chiếu sẽ được bỏ qua kèm thông báo để xác nhận tiếp tục.

**7.4** Sửa lỗi không nghe được giọng mẫu, tiến độ không cập nhật khi quay lại và mất kết nối khi chuyển đổi nội dung dài.

### 8. Sáng tạo với Skill

**8.1** Bỏ bước kiểm tra chất lượng, giữ ba bước viết kịch bản, trích xuất tư liệu và phân cảnh. Vẫn có thể tinh chỉnh câu lệnh.

**8.2** Danh sách chính thức chỉ giữ Skill chọn lọc và công cụ trợ lý.

### 9. Các cải tiến và bản sửa lỗi khác

**9.1** Bỏ trang xử lý văn bản trên thanh bên và phím tắt tương ứng.

**9.2** Lọc mẫu câu lệnh theo nguồn chính thức, mã hóa hoặc nhóm mô hình và tự tạo nhóm.

**9.3** Đính kèm tối đa 9 ảnh hoặc video và xem tệp phản hồi của bộ phận hỗ trợ.

**9.4** Khởi động nhanh hơn. Sửa bộ lọc khi thu thanh bên, lỗi trùng nhân vật, bối cảnh, đạo cụ và tổng hợp chi phí.

**9.5** Thêm 80 giọng mẫu.

**9.6** Đổi thời lượng cảnh dưới nút tạo.

**9.7** Nhấp chuột phải vào thao tác của một cảnh để mở hộp thoại xử lý hàng loạt.

## v9.1.69

### 1. Bảng vẽ

**1.1** Bảng vẽ web tích hợp dùng cùng tài khoản và tính năng như trên trình duyệt.

**1.2** Hiển thị tất cả cảnh khi mở. Nhấp chuột phải để tìm đúng cảnh.

**1.3** Tạo cảnh trên bảng vẽ và đồng bộ hai chiều ảnh nhân vật, bối cảnh, đạo cụ.

### 2. Mô hình video

**2.1** MiniMax H3 Express có giá 0,01 CNY mỗi giây, tốc độ cao, chi phí thấp và chất lượng cơ bản. Hỗ trợ văn bản và tham chiếu hình ảnh ở 480p hoặc 608p, không hỗ trợ âm thanh tham chiếu.

**2.2** Thêm MiniMax H3 Pro ở 480p, 768p, 1080p và 2K. Chọn 768p không còn bị chuyển về 480p.

**2.3** Bản ưu đãi có thời lượng tối thiểu 3 giây, bỏ khung đầu và cuối cùng tính năng khớp khẩu hình. Cài đặt cũ tự điều chỉnh.

**2.4** Đồng bộ độ phân giải, tỷ lệ và thời lượng giữa các dự án đang mở dùng cùng mô hình.

### 3. Nhân vật, bối cảnh và đạo cụ

**3.1** Xóa hàng loạt và chuyển ảnh vào thùng rác.

**3.2** Nhập và xuất JSON để chuyển sang máy khác.

**3.3** Mở lại dự án không gửi lại yêu cầu cho ảnh đang tạo.

### 4. Từ văn bản đến video

**4.1** Chia phong cách thành người thật, 3D và 2D. Dự án cũ giữ phong cách đã ngừng cung cấp.

**4.2** Phân cảnh theo tỷ lệ đã chọn. Khi thiếu thời lượng, ước tính theo lời thoại thay vì gộp cảnh thành đoạn 5 giây.

**4.3** Thử lại, mất kết nối hay chờ xử lý không tạo và tính phí trùng cho cảnh đã gửi hoặc hoàn tất.

**4.4** Dùng video đoạn trước vẫn giữ các ảnh tham chiếu.

**4.5** Video hiện sau khi hoàn thành và khi mở lại. Có thể tiếp tục nếu đóng giữa chừng.

**4.6** Vô hiệu hóa nút khi lượt trước đang chạy, không lặp thông báo.

**4.7** Quy trình tạm dừng và nêu lý do nếu thiếu ảnh tham chiếu, số dư hoặc khóa.

### 5. Sáng tạo với Skill

**5.1** Viết kịch bản, trích xuất tư liệu, phân cảnh rồi tạo dự án.

**5.2** Văn bản các cảnh ghép lại khớp kịch bản. Skill đầu tiên quyết định định dạng.

**5.3** Hủy sẽ dừng tính phí ngay. Công việc còn lại có thể tiếp tục.

### 6. Trợ lý AI

**6.1** So sánh văn bản, câu lệnh đã chỉnh và hoàn tác từng thay đổi.

**6.2** Lượt kết thúc khi tác vụ vào hàng đợi. Kết quả được trả về hội thoại khi xong.

**6.3** Hỗ trợ tìm kiếm trên web.

### 7. Suy luận, tạo nội dung và tài khoản

**7.1** Cảnh trước và sau lại bao gồm câu lệnh của cảnh liền kề.

**7.2** Không lưu câu lệnh bị cắt. Kết quả đã nhận vẫn ghi vào cảnh nếu cửa sổ mất kết nối.

**7.3** Tệp tải về không phải video sẽ báo lỗi. Có thể tải lại video hỏng.

**7.4** Hiển thị số dư khi dùng khóa TypeTale. Nạp liên tiếp không còn yêu cầu đăng nhập nhiều lần.

**7.5** Tiến độ trang chủ tính cả cảnh đã tạo video.

[Lịch sử đầy đủ bằng tiếng Trung giản thể](../../README.md#更新日志) · [Quay lại TypeTale](./README.md)
