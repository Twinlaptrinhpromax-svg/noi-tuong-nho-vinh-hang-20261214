# NƠI TƯỞNG NHỚ VĨNH HẰNG — prototype tưởng niệm

Prototype web responsive, ưu tiên tiếng Việt. Giao diện, nội dung, logo và biểu tượng nến tưởng nhớ đều được nhúng trong một file `index.html` độc lập để chia sẻ riêng vẫn hoạt động. Ảnh nến do người dùng cung cấp được cắt phần trong suốt bao quanh, giữ đúng tỷ lệ và chuyển sang tông vàng; `memorial-reaction.png` là asset tùy chọn. Nút, biểu tượng điều hướng, đường viền và trạng thái tương tác dùng tông vàng cùng viền focus tương phản rõ. Không cần cài package hay chạy backend.

Bản cập nhật giao diện sử dụng ngôn ngữ vàng–trắng cao cấp: nền sáng, gradient vàng dịu, thẻ trắng với viền vàng nhạt, bóng mềm, control bo tròn và trạng thái hover/focus rõ. Layout desktop có 3 cột; mobile chuyển sang nội dung một cột với thanh điều hướng dưới cùng.

Bản giao diện mới giới hạn palette chính ở vàng/vàng nhạt, trắng và đen. Văn bản/đường viền/control dùng đen và vàng để đảm bảo tương phản; hover/focus có nền vàng nhạt hoặc outline đen rõ. Ảnh logo, nến, hoa sen và huy hiệu cáo phó giữ nguyên artwork/đóng gói local; không thay đổi cấu trúc, form hoặc hành vi.

Tên thương hiệu hiển thị là `Nơi Tưởng Nhớ Vĩnh Hằng` ở title trang, header và footer. Header dùng chữ đậm, kích thước 20px trên desktop và 14px trên mobile để dễ đọc; logo artwork không được thay đổi.

Trang riêng **Anh Linh các Anh Hùng** nằm ngoài dòng cá nhân/cáo phó. Trang có năm nhân vật: Hồ Chí Minh, Lê Lợi, Võ Nguyên Giáp, Hai Bà Trưng và Hùng Kings (tập thể truyền thuyết). Các thẻ ghi tên đầy đủ, thành tích/dữ kiện nổi bật, trạng thái ngày mất và liên kết nguồn công khai. Ngày mất cụ thể không được suy đoán cho Lê Lợi, Hai Bà Trưng và Hùng Kings; “Ngãi Trại” không được đưa vào vì không có nội dung xác nhận.

Trang được nhóm theo mốc lịch sử có nhãn năm từ–đến: truyền thuyết/dựng nước, kháng chiến Hai Bà Trưng, khởi nghĩa Lam Sơn và giai đoạn lập quốc/kháng chiến hiện đại. Khoảng năm truyền thuyết hoặc ranh giới khởi nghĩa được ghi là gần đúng/tranh cãi; nhãn mốc không ngụ ý nhân vật sống trọn giai đoạn đó.

Nút **＋ Thêm nhân vật** mở form demo cho tên, vai trò, ngày sinh/mất hoặc “Không rõ”, thành tựu, dữ kiện, nguồn và ảnh địa phương. Ảnh chỉ xem trước trong trình duyệt; hồ sơ mới hiển thị tạm trong khu mốc hiện đại với trạng thái “CHỜ KIỂM DUYỆT · BẢN DEMO” và không lưu/persist hoặc công bố xác minh.

Trong góc trên avatar có nút **＋** duy nhất liên kết đến form thêm nhân vật; nó không đặt trên logo thương hiệu. Bên cạnh tên tài khoản có switch vai trò mô phỏng **Người thường / Developer**. Chỉ trạng thái Developer mới thấy nút “Chỉnh trang · Developer” và hộp chỉnh tiêu đề, giới thiệu, ẩn/hiện mốc và tên/ngày của hồ sơ. Đây chỉ là mô phỏng giao diện: không có phân quyền/backend/xác thực/lưu bền vững thật.

Ba công cụ tạo chính trong thanh được sắp theo thứ tự từ trái sang phải: **Tạo tin buồn**, **Tưởng nhớ**, **Tạo cáo phó**. Mỗi thẻ giữ dấu **＋** vàng ở mép phải giữa, icon và dialog tạo tương ứng; bố cục mobile dùng cùng thứ tự và có nhãn aria rõ ràng. Mọi dấu cộng được căn bằng flex/grid trong khung tròn, không phụ thuộc baseline của ký tự. Biểu tượng Tạo tin buồn dùng ảnh lotus đính kèm mới nhất trong khung đen căn giữa; icon lotus riêng cho Chia buồn vẫn được giữ.

Trên viewport điện thoại, header ẩn ngôn ngữ/trạng thái phụ để ưu tiên vai trò và avatar, thanh điều hướng dưới cùng có nhanh lối tới Bảng tin, Anh Linh, Thêm nhân vật, Vai trò, Sửa trang và Quản trị. Cửa sổ form cuộn tối đa theo chiều cao màn hình, có thanh hành động dính đáy để thao tác bằng chạm; switch Vai trò mô phỏng Developer mới hiển thị nút Sửa trang. Địa chỉ `127.0.0.1:8765` chỉ truy cập được trên máy đang chạy preview và không mở được trực tiếp từ điện thoại khác.

Typography tiếng Việt dùng stack hệ thống `Segoe UI`, `Segoe UI Variable`, `Noto Sans`, Arial và font Microsoft/Unicode tương ứng. Không tải font từ mạng. Font được bật kerning/ligature và text-rendering tinh chỉnh; tên thương hiệu và tên mẫu được chuẩn hóa Unicode NFC khi trang khởi tạo để dấu như ă, ầ, ặ, ễ, ệ, ơ, ư được ghép đúng.

Bản nhớ/tưởng niệm sử dụng hai biểu tượng riêng: nến đính kèm cho **Tưởng nhớ**, hoa sen đính kèm cho **Chia buồn** và mục **Tạo tin buồn**. Cả hai ảnh đều được crop/căn đóng gói trong `index.html` bằng data URI; `memorial-reaction.png` và `lotus-reaction.png` là asset tùy chọn. Không thay đổi logo ứng dụng, tên hiển thị hay luồng demo cáo phó/tin buồn.

Luồng **Cáo phó / Tạo cáo phó** sử dụng phiên bản huy hiệu tròn mới nhất trong nút tạo, tiêu đề dialog và phần xem trước. Phiên bản mới không có dòng chữ “THÀNH KÍNH PHÂN ƯU” ở dưới. Huy hiệu được phục vụ cùng prototype qua `obituary-badge.png?v=latest`; giữ file này cùng `index.html` để xem preview/đóng gói local. Không thay thế logo app, nến Tưởng nhớ hoặc hoa sen Chia buồn/Tin buồn.

## Mở prototype

- Mở `index.html` trực tiếp bằng trình duyệt trên máy tính hoặc điện thoại; logo và biểu tượng ứng dụng đều được nhúng trong file.
- Có thể phục vụ file bằng máy chủ tệp tĩnh để mở qua HTTP trên cùng máy hoặc mạng nội bộ. Không có dịch vụ hay website công khai được triển khai.
- Trong phiên xem thử hiện tại, máy chủ loopback đang mở tại `http://127.0.0.1:8765/`. Địa chỉ này chỉ hoạt động khi máy chủ demo còn chạy trên máy này; không phải website công khai.

## Luồng tạo nội dung

- **Tưởng nhớ:** dành cho người còn sống để viết và chia sẻ một kỷ niệm đã trải qua cùng người đã khuất. Luồng này không mô phỏng thủ tục xác minh hay cáo phó chính thức.
- **Tạo cáo phó:** bản thông báo trang trọng dùng dữ liệu giả, chỉ được bật sau khi checklist thủ tục giả lập được chọn. Không có xác minh danh tính, xác nhận thủ tục, lưu trữ hay thông báo chính thức trong demo.
- **Tạo tin buồn:** bản xem trước ảnh/video dọc theo tỉ lệ 9:16 với placeholder mock. Không tải tệp, không đăng mạng xã hội thật và không lưu dữ liệu.

## Ranh giới của bản demo

- Dữ liệu hồ sơ, bài viết, bình luận, nhóm, ngày kỷ niệm và hàng chờ quản trị đều là dữ liệu giả. Nội dung người dùng nhập chỉ được thêm tạm vào giao diện của phiên trình duyệt; tải lại trang sẽ xóa.
- Không có đăng nhập, xác minh danh tính, lưu trữ, thông báo, chia sẻ liên kết, kiểm duyệt thật, giám sát tải thật hay kết nối với cơ quan/đơn vị bên ngoài.
- Nhãn “Tiếng Việt / English (demo)” chỉ minh họa lựa chọn ngôn ngữ; chưa có bản dịch tiếng Anh.
- Địa điểm an nghỉ chính xác không được đưa vào dữ liệu công khai; giao diện mô tả việc ẩn vị trí và giới hạn truy cập giả lập.
- Không nhập thông tin cá nhân hoặc giấy tờ thật vào bản demo.

## Tối thiểu trước khi đưa vào sử dụng thật

1. Xác định cơ sở pháp lý, quy trình ủy quyền/đính chính/xóa hồ sơ, sự đồng ý của thân nhân và chính sách lưu giữ dữ liệu.
2. Thiết kế backend có phân quyền tối thiểu, xác thực an toàn, kiểm soát truy cập cho dữ liệu nhạy cảm, nhật ký kiểm duyệt và cơ chế báo cáo/xử lý khiếu nại.
3. Thực hiện đánh giá quyền riêng tư và an ninh, kiểm thử độc lập, kiểm tra khả năng tiếp cận; thiết lập sao lưu, giám sát vận hành và quy trình ứng phó sự cố.
4. Chỉ tích hợp xác minh danh tính, thông báo, vị trí hoặc dịch vụ bên ngoài sau khi có yêu cầu, đánh giá cần thiết, thông báo minh bạch và biện pháp bảo vệ phù hợp.
