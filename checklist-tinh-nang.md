# Checklist kiểm thử TÍNH NĂNG — CMS Nhà hát Chèo Quân đội

Cách dùng: làm từ trên xuống, tick `[x]` khi đúng như mô tả. Sai chỗ nào thì ghi
ngay cạnh dòng đó: trình duyệt, thao tác, thấy gì.

Chuẩn bị trước khi test:
- 1 tài khoản **quản trị** (có document trong `quan-tri`)
- 1 tài khoản **đăng nhập được nhưng KHÔNG có quyền** (không có trong `quan-tri`)
- 1 tab ẩn danh (chưa đăng nhập)
- Vài ảnh: 1 ảnh < 1 MB, 1 ảnh ~4.9 MB, 1 ảnh > 5 MB, 1 tệp không phải ảnh (.pdf)
- 1 thư mục Google Drive chia sẻ công khai có ảnh + 1 tệp pdf + 1 thư mục con; 1 ảnh Drive để riêng tư
- 1–2 link bài báo (VD: qdnd.vn, vnexpress.net)
- Trang web công khai mở sẵn ở tab khác để đối chiếu

---

## 0. Lỗi nghi ngờ (thấy khi đọc code, cần test kỹ trước)

- [ ] **Lưu bài bị nhân đôi sau khi đổi lối / khôi phục nháp.** Trang soạn bài: mở bài mới → *Tự soạn* → bấm "Đổi sang biên soạn từ bài báo" (hoặc bấm *Khôi phục* nháp) → điền đủ → bấm **Lưu bài** một lần. Kiểm tra Tin tức có bị ra **2 bài** giống nhau không. Thử cả Ctrl+S, và đổi lối 2–3 lần rồi lưu. (Mỗi lần đổi lối, code gắn thêm một listener cho nút Lưu, Xem thử, phím tắt và `beforeunload`.)
- [ ] **Bấm Xem thử sau khi đổi lối** có mở 2 cửa sổ không.
- [ ] **Ảnh cũ bị bỏ lại trong Storage**: sửa một mục có ảnh → chọn ảnh khác (hoặc bấm Bỏ ảnh) → Lưu. Ảnh cũ có còn trong Firebase Storage không. Tương tự: tải ảnh lên rồi bấm **Huỷ** hộp thoại.
- [ ] **Thông tin chung xoá được bằng ô tích**: mục này giấu nút Xoá, nhưng vẫn còn ô tích chọn → tích → "Xoá mục đã chọn" → gõ XOA. Kiểm tra có xoá mất bản ghi duy nhất không (không nên cho).
- [ ] **Esc / bấm ra ngoài đóng hộp thoại không hỏi lại**: đang gõ dở biểu mẫu dài → bấm Esc → mất hết. Đang "Đang lưu…" mà bấm Esc thì có lỗi gì không.
- [ ] **Trang Nạp dữ liệu ghi "Xoá sạch 6 mục"** nhưng thực tế chỉ xoá/nạp 2 mục (Lịch diễn, Vở diễn). Kiểm tra câu chữ có gây hiểu nhầm không.
- [ ] **Tổng quan báo "Còn N mục chưa có dữ liệu → Nạp dữ liệu vào N mục này"** nhưng trang nạp chỉ nạp được Lịch diễn và Vở diễn. Kiểm tra với các mục trống khác (Ảnh bìa, Dấu mốc…).
- [ ] **Khung xanh "đã giữ nháp" / "Đã lấy về…"** dùng lớp `nhac--tot` không có trong CSS → hiện màu vàng như cảnh báo. Xem mục 6 checklist giao diện.
- [ ] **Quên mật khẩu với email chứa ký tự `<`…**: dòng "Đã gửi thư tới …" chèn email thẳng vào HTML. Thử email lạ, xem có vỡ khung không.
- [ ] **Đối chiếu Lịch diễn khi ngày là Timestamp**: `ngay10()` đổi theo giờ UTC, suất diễn lưu dạng Timestamp có thể lệch 1 ngày → báo "thiếu" sai. Chỉ test nếu có bản ghi ngày kiểu Timestamp.

---

## 1. Đăng nhập & phân quyền

### Trang đăng nhập (`index.html`)
- [ ] Đúng email + mật khẩu của quản trị → vào `app.html`
- [ ] Đã đăng nhập sẵn mà mở `index.html` → tự chuyển vào `app.html`
- [ ] Bỏ trống email hoặc mật khẩu → "Nhập đủ email và mật khẩu."
- [ ] Email sai định dạng → "Email không đúng định dạng."
- [ ] Sai mật khẩu → "Sai email hoặc mật khẩu." (hoặc "Sai mật khẩu.")
- [ ] Sai nhiều lần liên tiếp → "Sai quá nhiều lần, thử lại sau vài phút."
- [ ] Ngắt mạng rồi đăng nhập → "Không kết nối được…"
- [ ] Tài khoản không có trong `quan-tri` → báo "chưa được cấp quyền quản trị", **bị đăng xuất**, không vào được app
- [ ] Trong lúc chờ, nút đổi thành "Đang đăng nhập…" và không bấm được; xong thì trở lại bình thường
- [ ] Nhấn Enter trong ô mật khẩu → gửi form
- [ ] **Quên mật khẩu**: để trống email → nhắc nhập email; có email → báo đã gửi thư, thư đến thật (kiểm tra cả hộp thư rác), link đặt lại dùng được
- [ ] `cau-hinh.js` còn chữ `DAN_VAO_DAY` → hiện "Chưa nối Firebase", ô nhập và nút bị khoá

### Bảo vệ các trang
- [ ] Tab ẩn danh mở thẳng `app.html` → bị đá về `index.html`
- [ ] Tab ẩn danh mở `soan-bai.html` → bị đá về `index.html`
- [ ] Tab ẩn danh mở `nap-du-lieu.html` → báo "Cần đăng nhập bằng tài khoản quản trị"
- [ ] Tab ẩn danh mở `gop-nhan-su.html` → không đọc/ghi được gì
- [ ] Đang dùng mà xoá document `quan-tri` của mình → tải lại trang thì bị đá ra
- [ ] **Đăng xuất** → về `index.html`; bấm Back của trình duyệt không vào lại được app

### Luật Firebase (test bằng Console hoặc DevTools)
- [ ] Chưa đăng nhập: **đọc được** tin-tuc, lich-dien, thu-vien-anh, vo-dien, nhan-su, anh-bia, dau-moc, thong-tin, khoi-trang
- [ ] Chưa đăng nhập: **không ghi** được bất kỳ collection nào ở trên
- [ ] Chưa đăng nhập: **không đọc** được `dat-cho` (thông tin cá nhân)
- [ ] Tài khoản thường (không quản trị): không ghi được nội dung, không đọc được `dat-cho`
- [ ] Không ai ghi được `quan-tri` từ ứng dụng (kể cả quản trị)
- [ ] Collection lạ (VD `thu-nghiem`) → bị chặn cả đọc lẫn ghi
- [ ] Đơn đặt chỗ từ web: thiếu họ tên / điện thoại / maSuat → bị chặn
- [ ] Đơn đặt chỗ: `soGhe` = 0 hoặc 21 → bị chặn; 1 và 20 → qua
- [ ] Đơn đặt chỗ: `trangThai` khác `moi` → bị chặn
- [ ] Đơn đặt chỗ: ghi chú > 1000 ký tự / email > 160 / đơn vị > 200 → bị chặn
- [ ] Storage: tải ảnh > 5 MB hoặc tệp không phải ảnh bằng API → bị chặn
- [ ] Storage: chưa đăng nhập vẫn **xem** được ảnh (trang web cần)

---

## 2. Khung ứng dụng & Tổng quan

- [ ] Menu trái liệt kê đủ: Tổng quan, Tin tức, Lịch diễn, Thư viện ảnh, Vở diễn, Nhân sự, Ảnh bìa trang chủ, Dấu mốc, Thông tin chung, Khối nội dung, Đơn đặt chỗ
- [ ] **Không còn** "Nghệ sĩ (bản cũ)" và "Lãnh đạo (bản cũ)" trong menu
- [ ] Bấm từng mục → đúng màn, mục đang mở được tô sáng
- [ ] Địa chỉ đổi theo `#/ten-muc`; tải lại trang vẫn ở đúng mục
- [ ] Nút Back/Forward của trình duyệt chuyển qua lại giữa các mục đúng
- [ ] Gõ bừa `#/khong-co` → "Không có mục này" + nút Về Tổng quan
- [ ] Email người đang đăng nhập hiện ở chân menu
- [ ] Link "Hướng dẫn sử dụng" mở `huong-dan.html` ở tab mới
- [ ] **Tổng quan**: mỗi thẻ hiện đúng số bản ghi của mục; bấm thẻ → vào mục đó
- [ ] Mục nào lỗi quyền đọc → thẻ hiện "—" thay vì làm hỏng cả màn
- [ ] Có đơn đặt chỗ "Mới" → số vàng hiện cạnh "Đơn đặt chỗ" trong menu, đúng số đơn mới; không có thì ẩn

---

## 3. Màn danh sách (áp dụng cho MỌI mục — test ít nhất Tin tức, Lịch diễn, Nhân sự, Đơn đặt chỗ)

### Hiển thị
- [ ] Tiêu đề + mô tả mục đúng
- [ ] Cột trong bảng đúng như lược đồ; trường dạng chọn hiện **nhãn tiếng Việt** (VD "Chèo cổ") chứ không hiện mã (`cheo-co`)
- [ ] Cột ảnh hiện ảnh nhỏ; không có ảnh hiện "—"
- [ ] Cột Hiện/Ẩn: thiếu hẳn trường thì coi là "Hiện"
- [ ] Cột ngày hiện kiểu Việt Nam (dd/mm/yyyy), **không lệch 1 ngày**
- [ ] Sắp xếp đúng: Tin tức ngày mới trước; Lịch diễn ngày tăng dần; Thư viện/Vở diễn/Nhân sự/Ảnh bìa/Dấu mốc/Khối nội dung theo Thứ tự; Đơn đặt chỗ mới gửi trước
- [ ] Mục trống → "Chưa có gì ở đây"; Đơn đặt chỗ trống → câu riêng "Đơn đặt chỗ sẽ tự hiện…"
- [ ] **Thời gian thực**: mở cùng một mục ở 2 tab, sửa/xoá ở tab A → tab B tự cập nhật, không cần tải lại
- [ ] Nút "Xem trên web ↗" (Ảnh bìa, Dấu mốc, Thông tin chung, Khối nội dung) mở đúng trang + đúng đoạn trên web

### Tìm kiếm & lọc
- [ ] Ô tìm: gõ một phần tiêu đề/tên → lọc ngay khi gõ, không phân biệt hoa thường
- [ ] Tìm bằng nhãn tiếng Việt của trường chọn (VD gõ "Chèo cổ" ở Vở diễn) → ra kết quả
- [ ] Tin tức: gõ "img" hoặc "href" → **không** ra mọi bài (thẻ HTML đã bị bỏ khi tìm)
- [ ] Ô chọn lọc (trường kiểu chọn) → lọc đúng
- [ ] Ô lọc Có/Không (trường công tắc) → lọc đúng
- [ ] Lọc khoảng ngày Từ → Đến: biên hai đầu tính cả ngày đó
- [ ] Kết hợp tìm + nhiều bộ lọc cùng lúc → đúng giao của các điều kiện
- [ ] Số đếm hiện "X / Y mục" khi đang lọc, "Y mục" khi không lọc
- [ ] Nút "Xoá lọc" chỉ hiện khi đang lọc; bấm → sạch hết, con trỏ về ô tìm
- [ ] Lọc ra rỗng → "Không có mục nào khớp… Bấm Xoá lọc"
- [ ] **Nút lọc nhanh** bấm lần 1 bật (tô đỏ), bấm lần 2 tắt:
  - [ ] Tin tức: "30 ngày qua", "Đang ẩn"
  - [ ] Lịch diễn: "Sắp diễn" (từ hôm nay), "Đã qua" (đến hôm qua)
  - [ ] Thư viện ảnh: "Thư viện ảnh (Thư viện)", "Tư liệu (Lịch sử)"
  - [ ] Vở diễn: "Thẻ lớn đầu mục", "Đang ẩn"
  - [ ] Nhân sự: "Nghệ sĩ", "Lãnh đạo", "Giữ cả hai vai"
  - [ ] Ảnh bìa / Dấu mốc: "Đang ẩn"
  - [ ] Khối nội dung: "Giới thiệu", "Đang ẩn"
  - [ ] Đơn đặt chỗ: "Đơn mới", "Đã xác nhận"
- [ ] Tự chỉnh tay ô lọc trùng với nút lọc nhanh → nút tự sáng lên
- [ ] Nhớ bộ lọc: lọc ở Tin tức → sang Lịch diễn → quay lại Tin tức → bộ lọc còn nguyên
- [ ] Đóng tab, mở lại CMS → bộ lọc đã sạch
- [ ] Để CMS mở qua nửa đêm → bấm "Sắp diễn" vẫn tính theo ngày mới

### Chọn nhiều & xoá nhiều
- [ ] Tích 1 dòng → thanh đỏ "Đã chọn 1 mục" hiện ra
- [ ] Ô tích ở đầu bảng: chọn/bỏ chọn tất cả dòng **đang hiện**; chọn một phần → trạng thái gạch ngang (indeterminate)
- [ ] "Chọn cả … đang lọc" → chọn đúng các dòng sau lọc
- [ ] "Bỏ chọn" → sạch
- [ ] Lựa chọn giữ nguyên khi bảng tự cập nhật (người khác sửa ở tab khác)
- [ ] Người khác xoá một dòng đang được chọn → số đếm tự giảm
- [ ] "Xoá mục đã chọn" → hộp thoại liệt kê tối đa 10 tên + "… và N mục nữa"
- [ ] Không gõ / gõ sai XOA → không xoá, báo "Gõ đúng chữ XOA…"
- [ ] Gõ `xoa` chữ thường → vẫn chấp nhận
- [ ] Gõ XOA → hiện tiến độ "Đang xoá x/y…", xong báo số đã xoá; ảnh kèm theo bị xoá khỏi Storage
- [ ] Một vài mục xoá lỗi → báo "Đã xoá A mục, B mục không xoá được"

### Xoá một mục
- [ ] Bấm Xoá → hộp thoại hẹp "Sắp xoá **tên mục**"
- [ ] Huỷ → không xoá gì
- [ ] Xoá → bản ghi mất, ảnh trong Storage mất theo, trang web mất mục đó
- [ ] Ảnh lấy từ Google Drive → xoá bản ghi không báo lỗi (không có tệp Storage để xoá)

---

## 4. Biểu mẫu Thêm / Sửa (hộp thoại)

### Chung cho mọi mục
- [ ] "+ Thêm mới" → hộp thoại "Thêm …", nút "Tạo mới"; giá trị mặc định đã điền (VD Lịch diễn: giờ 20:00, địa điểm, 120 chỗ, đã nhận 0)
- [ ] "Sửa" → hộp thoại "Sửa …", điền sẵn dữ liệu cũ, nút "Lưu thay đổi"
- [ ] Bỏ trống ô bắt buộc (*) → viền đỏ + "Bắt buộc điền." dưới ô, toast "Còn ô bắt buộc chưa điền.", hộp thoại **không đóng**
- [ ] Điền lại ô bị lỗi rồi lưu → lỗi biến mất, lưu được
- [ ] Ô số: để trống → lưu là trống (null), không thành 0
- [ ] Ô ngày/giờ/url dùng đúng kiểu ô của trình duyệt
- [ ] Lưu xong → toast "Đã tạo mới." / "Đã lưu.", hộp thoại đóng, bảng cập nhật
- [ ] Nút lưu hiện "Đang lưu…" và bị khoá trong lúc chờ → bấm liên tục không tạo bản trùng
- [ ] Mất quyền ghi → toast "Luật Firestore chặn thao tác này…"
- [ ] Huỷ / Esc / bấm nền tối → đóng, không lưu gì
- [ ] Mở hộp thoại → con trỏ tự vào ô đầu tiên

### Ô ảnh
- [ ] "Chọn ảnh…" → chọn ảnh < 5 MB → "Đang tải lên…" → "Đã tải lên", ảnh xem trước hiện
- [ ] Ảnh > 5 MB → báo "Ảnh nặng X MB, vượt mức 5 MB…", không tải
- [ ] Tệp không phải ảnh → "Tệp này không phải ảnh."
- [ ] "Bỏ ảnh" → ô về "Chưa có ảnh", lưu xong bản ghi không còn ảnh
- [ ] Dán link ảnh Google Drive (dạng `/file/d/…`, `?id=…`) → "Lấy ảnh" → ảnh hiện, "Đã lấy ảnh từ Drive"
- [ ] Nhấn Enter trong ô link Drive → lấy ảnh, **không** bấm nhầm nút lưu hộp thoại
- [ ] Link Drive riêng tư → báo kiểm tra chia sẻ "Bất kỳ ai có đường liên kết"
- [ ] Dán link thư mục Drive vào ô một ảnh → báo dùng nút "Tải nhiều ảnh"
- [ ] Dán link không phải Drive → "Link này không phải link ảnh Google Drive."
- [ ] Ảnh Drive hiện đúng trên trang web công khai

### Trường phụ thuộc (hiện/ẩn theo ô khác)
- [ ] **Nhân sự**: tắt "Là nghệ sĩ có danh hiệu" → ẩn Danh hiệu, Năm NSND, Năm NSƯT; bật → hiện
- [ ] **Nhân sự**: tắt "Trong ban lãnh đạo" → ẩn Cương vị, Nhiệm kỳ, Các cương vị trước
- [ ] Ô bắt buộc đang bị ẩn → **không** đòi điền
- [ ] Tắt công tắc rồi lưu → giá trị của các ô bị ẩn bị xoá trắng (mở lại không còn nhiệm kỳ cũ)
- [ ] **Thư viện ảnh**: Khu vực = "Trang Lịch sử" → ẩn "Xếp ảnh theo", Vở diễn, Chủ đề
- [ ] Khu vực = "Trang Thư viện" + Xếp theo "vở diễn" → hiện ô Vở diễn, ẩn Chủ đề; theo "chủ đề" → ngược lại
- [ ] Phụ thuộc lồng: đổi Khu vực sang Lịch sử thì cả Vở diễn lẫn Chủ đề đều ẩn dù "Xếp ảnh theo" vẫn đang chọn

### Gợi ý tự động (datalist)
- [ ] Thư viện ảnh → ô Vở diễn: gõ vài chữ → gợi ý tên vở lấy từ mục Vở diễn, xếp theo ABC tiếng Việt
- [ ] Ô Chủ đề: gợi ý có sẵn (Biểu diễn, Hậu trường, Phục vụ bộ đội, Sự kiện) + các chủ đề đã dùng; không trùng lặp
- [ ] Vẫn gõ tự do được giá trị mới

### Từng mục — kiểm tra trường đặc thù và hiển thị trên web
- [ ] **Lịch diễn**: thêm suất → hiện ở trang chủ + danh sách chọn suất khi đặt chỗ; tắt "Nhận đặt chỗ" → không cho đặt
- [ ] **Lịch diễn**: bảng dạng lưới kẻ ô (bảng tính)
- [ ] **Thư viện ảnh**: Khổ (Thường/Cao/Rộng) đổi đúng kích thước ô trên lưới web; ảnh khu "tu-lieu" ra trang Lịch sử
- [ ] **Vở diễn**: Nhóm (Chèo cổ/Người lính/Danh nhân) đổ đúng mục trên web; "Thẻ lớn đầu mục" + "Nhãn trên thẻ lớn" ra thẻ lớn; Thứ tự đúng thứ tự trên web
- [ ] **Nhân sự**: một người bật cả 2 vai → hiện ở cả mục NSND/NSƯT lẫn Ban lãnh đạo trên trang Nghệ sĩ; tên ghép đúng "Quân hàm, Nghề, Danh hiệu Họ tên"
- [ ] **Ảnh bìa trang chủ**: ảnh + nhãn + tiêu đề + phần tô vàng + mô tả + 2 nút hiện đúng trên dải ảnh đầu trang chủ; xoá hết → trang chủ dùng lại 3 ảnh viết sẵn
- [ ] **Dấu mốc**: hiện ở mục "Dấu mốc nổi bật" trang Lịch sử, đúng thứ tự
- [ ] **Thông tin chung**: sửa địa chỉ/điện thoại/email/mạng xã hội → đổi ở dải trên cùng, chân trang **mọi trang**, mục Liên hệ trang chủ
- [ ] **Thông tin chung**: đã có 1 bản ghi → ẩn nút "Thêm mới", "Nhập bảng tính", nút Xoá
- [ ] **Khối nội dung**: thử từng Khu vực (9 khu) → ra đúng vùng trên web; "Thẻ lớn nổi bật" cho Phần thưởng; Biểu tượng cho Thông tin nhanh
- [ ] Mọi mục: tắt "Hiện trên web" → web ẩn mục đó; bật lại → hiện lại
- [ ] Bỏ trống ảnh ở một bản ghi → web **không** bị mất hàng ảnh (cơ chế giữ bản HTML cũ), có cảnh báo trong Console

---

## 5. Đơn đặt chỗ

- [ ] Không có nút "Thêm mới" và "Nhập bảng tính"
- [ ] Gửi một đơn thật từ trang web → đơn tự hiện trong CMS không cần tải lại, trạng thái "Mới" màu vàng, số đơn mới ở menu tăng
- [ ] Bấm "Xem" → phần thông tin người đặt chỉ đọc (Mã, Họ tên, ĐT, Email, Đơn vị, Vở, Suất, Chỗ ngồi, Số chỗ, Ghi chú, Gửi lúc), không sửa được
- [ ] Đổi trạng thái Mới → Đã liên hệ → Đã xác nhận → Đã huỷ: chip đổi màu đúng (vàng / xám / xanh / đỏ)
- [ ] Ghi chú nội bộ lưu được, không hiện ra web
- [ ] Lọc theo "Ngày gửi" (từ–đến) đúng theo giờ Việt Nam (đơn gửi 1–2h sáng không bị tính sang hôm trước)
- [ ] Tìm theo số điện thoại / mã đặt chỗ → ra đúng đơn
- [ ] Xoá đơn rác được (cả xoá nhiều)
- [ ] "Số chỗ đã nhận" của suất diễn có cập nhật khớp với đơn không (kiểm tra luồng bên web)

---

## 6. Trang soạn bài (Tin tức — `soan-bai.html`)

### Mở trang
- [ ] Tin tức → "+ Thêm mới" → mở tab mới, hỏi "Làm theo cách nào?" (2 thẻ); nút Xem thử và Lưu bị ẩn
- [ ] Chọn "Tự soạn thảo" → địa chỉ thành `?che=tu`; tải lại vẫn đúng lối
- [ ] Chọn "Chép link rồi biên soạn" → `?che=bao`, có thanh dán link + ô Tên nguồn + Đường dẫn bài gốc
- [ ] Lối tự soạn **không** có hai ô nguồn
- [ ] Tin tức → "Sửa" một bài → mở `?id=…`, tiêu đề trang "Sửa bài viết"; bài có nguồn tự vào lối báo, không có nguồn vào lối tự soạn
- [ ] `?id=` không tồn tại → "Không tìm thấy bài"
- [ ] Nút "← Danh sách tin" về đúng `app.html#/tin-tuc`

### Đổi lối giữa chừng
- [ ] Đang gõ dở → đổi lối → tiêu đề, tóm tắt, nội dung, ngày, chủ đề, ghi công ảnh, Hiện trên web **giữ nguyên**
- [ ] Từ lối báo (đã điền nguồn) → đổi sang tự soạn → hỏi xác nhận; Huỷ thì giữ nguyên lối báo
- [ ] Lưu ở lối tự soạn → Tên nguồn và Đường dẫn bài gốc bị xoá hẳn trong Firestore
- [ ] (Xem mục 0) sau khi đổi lối, Lưu **chỉ tạo 1 bài**

### Thanh công cụ định dạng
- [ ] **B** đậm, *I* nghiêng (cả nút lẫn Ctrl+B / Ctrl+I)
- [ ] Phông: Chữ thường / Chữ tiêu đề / Chữ có chân / về mặc định
- [ ] Cỡ chữ 8–14 và "—" (bỏ cỡ)
- [ ] Không bôi đen → áp cho cả đoạn đang đứng
- [ ] Ô soạn rỗng mà bấm cỡ/phông/màu → "Chưa có chữ nào để định dạng."
- [ ] Màu chữ 4 màu + Bỏ màu; Tô nền 4 màu + Bỏ màu; bảng màu tự đóng sau khi chọn
- [ ] Đặt cỡ rồi phông rồi màu cho cùng một đoạn → HTML không bị lồng nhiều lớp span (xem bằng F12)
- [ ] Sau khi đặt định dạng, vùng bôi đen vẫn giữ để bấm tiếp nút khác
- [ ] Căn trái / giữa / phải / đều: áp đúng các đoạn trong vùng chọn; dòng đầu gõ trần cũng căn được
- [ ] ¶ đoạn thường, H2, H3, ❝ trích dẫn
- [ ] Danh sách gạch đầu dòng, danh sách đánh số
- [ ] Chèn liên kết: chưa bôi đen → nhắc bôi đen; nhập không có http(s) → báo lỗi; đúng → thành link
- [ ] Bỏ liên kết
- [ ] Chèn ảnh trong bài → tải lên → chèn khung ảnh + "Chú thích ảnh" sửa được + dòng trống phía dưới
- [ ] Chèn ảnh > 5 MB / không phải ảnh → báo lỗi
- [ ] Tx xoá định dạng: gỡ cả màu, cỡ, phông, căn lề của vùng chọn
- [ ] Enter tạo đoạn `<p>` chứ không phải `<div>`; lưu xong các đoạn **không dính** vào nhau
- [ ] Bộ đếm "X chữ · Y ký tự · Z ảnh" cập nhật khi gõ

### Hoàn tác / Làm lại
- [ ] Nút ↶ ↷ bị mờ khi không có gì để hoàn tác / làm lại
- [ ] Ctrl+Z hoàn tác cả các thao tác cỡ/phông/màu/căn lề, không chỉ chữ gõ
- [ ] Gõ liền một mạch rồi Ctrl+Z → lùi cả cụm, không lùi từng chữ cái
- [ ] Ctrl+Y và Ctrl+Shift+Z làm lại
- [ ] Sau hoàn tác, con trỏ ở đúng chỗ, không nhảy về đầu bài
- [ ] Đang đứng ở ô Tiêu đề mà Ctrl+Z → hoàn tác của ô tiêu đề (trình duyệt), không đụng nội dung bài
- [ ] Làm > 60 bước → vẫn chạy, bước cũ nhất bị bỏ

### Lấy bài từ link báo (lối báo)
- [ ] Dán link → "Lấy về" (hoặc Enter) → nút "Đang đọc…", hiện vòng xoay
- [ ] Điền tiêu đề, ngày, tóm tắt, tên nguồn, đường dẫn gốc, "Ảnh: <tên báo>" — **chỉ điền ô đang trống**, không đè ô đã gõ
- [ ] Ảnh đại diện tải về Firebase Storage (không trỏ sang báo)
- [ ] Ảnh trong bài tải về kho, tối đa 20 ảnh, tiến độ "Đang tải ảnh trong bài i/n…"
- [ ] Ảnh nào tải hỏng → bị gỡ khỏi bài, báo "N ảnh trong bài không tải được, đã bỏ."
- [ ] Ô soạn đang có chữ → hỏi trước khi thay toàn bộ
- [ ] Thành công → "Đã lấy về X ký tự, a/b ảnh… Nhớ chọn Chủ đề"
- [ ] Trang không bóc được toàn văn → báo "Không bóc được toàn văn", các ô khác vẫn điền
- [ ] Link rỗng → "Chưa dán đường dẫn."; link sai / tên miền không tồn tại / trang lỗi 404 / quá chậm → báo lỗi tiếng Việt dễ hiểu
- [ ] Link tới tệp (pdf) → "Đường dẫn này không phải trang web"
- [ ] Nội dung lấy về đã sạch rác: không quảng cáo, tin liên quan, nút chia sẻ, script, iframe

### Ảnh minh hoạ & các ô bên phải
- [ ] Chọn ảnh bìa / Bỏ ảnh hoạt động; placeholder Ghi công ảnh khác nhau theo lối
- [ ] Ngày đăng, Chủ đề (Hoạt động / Sự kiện), Hiện trên web (bài mới mặc định bật)

### Lưu
- [ ] Thiếu Tiêu đề / Ngày / Chủ đề / Tóm tắt → báo lỗi từng ô, tự cuộn tới ô lỗi đầu tiên
- [ ] Nội dung rỗng + đang bật "Hiện trên web" → chặn, báo "Chưa có nội dung thì bài không ra web được…"
- [ ] Nội dung rỗng + tắt "Hiện trên web" → lưu được (nháp trong CMS)
- [ ] Ctrl+S lưu bài (kể cả đang ở ô khác ngoài ô soạn)
- [ ] Bài mới lưu xong → địa chỉ đổi thành `?id=…`, tiêu đề "Sửa bài viết"; bấm Lưu lần nữa **cập nhật**, không tạo bài mới
- [ ] Trạng thái góc trên: "Chưa lưu" → "Chưa lưu · đã giữ nháp" → "Đã lưu"
- [ ] Bài hiện đúng trên web: trang chủ (khối tin mới) + trang Tin tức + trang chi tiết; định dạng cỡ/phông/màu/căn lề **giữ nguyên** trên web (không bị bộ lọc `quet()` bên web vứt)
- [ ] Dán HTML từ Word / trang khác → lưu xong không còn `style=""`, `class` lạ, script

### Xem thử
- [ ] Mở cửa sổ mới hiện tiêu đề, tóm tắt, ảnh bìa, nội dung, nguồn — đúng như sẽ lên web
- [ ] Trình duyệt chặn popup → báo "Trình duyệt chặn cửa sổ mới."

### Nháp tự động
- [ ] Gõ rồi dừng 1,5 giây → nháp được giữ (localStorage `nhap-bai:<id>` hoặc `nhap-bai:moi`)
- [ ] Đóng tab khi chưa lưu → trình duyệt hỏi "Rời trang?"
- [ ] Mở lại → dải "Có bản nháp chưa lưu — giữ lúc …" với Khôi phục / Bỏ nháp
- [ ] Khôi phục → đúng nội dung + đúng lối (tự/báo) như lúc gõ dở
- [ ] Bỏ nháp → dải biến mất, mở lại không hỏi nữa
- [ ] Lưu thành công → nháp bị xoá
- [ ] Bài được sửa ở máy khác sau thời điểm nháp → nháp cũ tự bị bỏ, không hỏi
- [ ] Bài mới mà nháp rỗng (không tiêu đề, không nội dung) → không hỏi

---

## 7. Tải nhiều ảnh (Thư viện ảnh)

- [ ] Nút "Tải nhiều ảnh" chỉ có ở Thư viện ảnh
- [ ] Chọn nhiều ảnh một lượt → lưới xem trước, "Đã chọn N ảnh"
- [ ] Kéo thả ảnh vào vùng → viền đỏ khi kéo qua, thả xong ảnh vào lưới
- [ ] Trộn ảnh > 5 MB / tệp pdf → bị bỏ, báo "Bỏ qua N tệp…"
- [ ] Nút × trên từng ảnh → bỏ ảnh đó
- [ ] Dán nhiều link ảnh Drive (cách nhau bởi xuống dòng, dấu cách, dấu phẩy) → thêm đủ, có nhãn "Drive"
- [ ] Dán link thư mục Drive → lấy hết ảnh trong thư mục; nút đổi "Đang đọc thư mục…"
- [ ] Thư mục có pdf + thư mục con → báo "bỏ qua N tệp không phải ảnh", "N thư mục con không đọc vào"
- [ ] Dán lại link đã có → "bỏ qua N ảnh trùng"
- [ ] Thư mục riêng tư / không tồn tại / rỗng → báo lỗi đúng
- [ ] Ảnh Drive riêng tư → thẻ hiện lỗi chia sẻ, khi tải lên thì tấm đó lỗi, không lưu
- [ ] Điền chung: Khu vực, Xếp theo, Vở diễn / Chủ đề, Nguồn, Khổ, Hiện trên web — áp cho mọi ảnh
- [ ] Chú thích riêng từng tấm; để trống → lấy tên vở / chủ đề làm chú thích
- [ ] Không có tên vở/chủ đề và có tấm trống chú thích → chặn, báo cần điền
- [ ] Chưa chọn ảnh nào → "Chưa chọn ảnh nào."
- [ ] Bấm Tải lên → "Đang tải lên x / N ảnh…", tải 3 tấm song song
- [ ] Thứ tự: ảnh mới nối tiếp sau Thứ tự lớn nhất hiện có, **đúng thứ tự đã chọn**
- [ ] Có tấm lỗi → hộp thoại không đóng, chỉ còn tấm lỗi; bấm Tải lên lần nữa → **không** tạo bản trùng cho tấm đã xong
- [ ] Tất cả thành công → "Đã tải lên N ảnh.", hộp thoại đóng
- [ ] Trên web: nút lọc theo từng vở / chủ đề hiện đúng, ảnh vào đúng nhóm

---

## 8. Xuất / Nhập bảng tính

### Xuất Excel
- [ ] "Xuất Excel" → tải tệp `<ma-muc>-YYYYMMDD.xlsx`
- [ ] Đang lọc → chỉ xuất **dòng đang hiện**; toast "Đã xuất N dòng…"
- [ ] Không có dòng nào → "Không có dòng nào để xuất."
- [ ] Mở bằng Excel và Google Sheets đều được, tiếng Việt không lỗi phông
- [ ] Cột đầu là `id`; ngày dạng YYYY-MM-DD; công tắc "Hiện/Ẩn"; trường chọn là nhãn tiếng Việt; ảnh là đường dẫn

### Nhập bảng tính
- [ ] Không có nút Nhập ở Đơn đặt chỗ và Thông tin chung
- [ ] Nạp tệp .csv → xem trước: "N dòng thêm mới", "N dòng cập nhật", "N dòng lỗi"
- [ ] Dán thẳng các ô copy từ Excel/Google Sheets (ngăn bằng tab) → đọc được
- [ ] Vòng đi-về: Xuất → sửa trong Excel → lưu CSV → Nhập → đúng các dòng được cập nhật
- [ ] Dòng giữ `id` → cập nhật; dòng trống `id` → thêm mới; `id` không tồn tại → lỗi dòng
- [ ] Xoá một dòng trong Excel rồi nhập → bản ghi trên hệ thống **không bị xoá**
- [ ] Tiêu đề cột gõ thiếu dấu / khác hoa thường → vẫn nhận
- [ ] Cột lạ → "Bỏ qua cột không nhận ra: …"
- [ ] Không nhận ra cột nào → báo lỗi chung, nút Nạp bị khoá
- [ ] Tệp chỉ có dòng tiêu đề → "Tệp không có dòng dữ liệu nào…"
- [ ] Ngày gõ dd/mm/yyyy → nhận; ngày bừa → lỗi dòng
- [ ] Số có dấu chấm ngăn nghìn ("1.200") → nhận đúng 1200; chữ trong ô số → lỗi dòng
- [ ] Công tắc nhận: Hiện/Ẩn, Có/Không, x, 1/0, true/false, bật/tắt; giá trị lạ → lỗi dòng
- [ ] Trường chọn nhận cả nhãn ("Chèo cổ") lẫn mã ("cheo-co"); giá trị ngoài danh sách → lỗi dòng
- [ ] Thiếu ô bắt buộc → lỗi dòng "thiếu …"
- [ ] Danh sách lỗi hiện tối đa 12 dòng + "… và N dòng nữa", số dòng khớp số dòng trong Excel
- [ ] Cột ảnh bị bỏ qua (ảnh phải tải qua biểu mẫu)
- [ ] Nạp > 10 dòng → ghi theo chùm, xong báo "Đã nạp: thêm A, cập nhật B."

---

## 9. Lấy từ link báo trong hộp thoại (mục có `layTuBao` mà không có trang soạn riêng)

- [ ] Hiện tại chỉ Tin tức có `layTuBao` nhưng Tin tức dùng trang soạn riêng → nút "Lấy từ link báo" **không** hiện ở danh sách Tin tức. Xác nhận đúng ý muốn.
- [ ] (Nếu sau này bật cho mục khác) Lấy về → xem trước ảnh/tiêu đề/tóm tắt; báo trùng nếu bài đã có cùng đường dẫn gốc; "Điền vào biểu mẫu" mở hộp thêm mới đã điền sẵn

---

## 10. Nạp dữ liệu & Đối chiếu (`nap-du-lieu.html`)

- [ ] Bảng hiện Lịch diễn, Vở diễn: số sẽ thêm, số đang có
- [ ] Mục trống → nút "Nạp" (đỏ); mục đã có → "Vẫn nạp thêm" + hỏi xác nhận về bản trùng
- [ ] Nạp → tiến độ "Đang nạp i/n…" → "Đã nạp N"
- [ ] "Nạp tất cả mục đang trống" → bỏ qua mục đã có dữ liệu
- [ ] Lỗi quyền → dừng hẳn, báo kiểm tra firestore.rules / quan-tri
- [ ] **Đối chiếu**: hiện chip "khớp" / "thiếu trường" / "khác bản gốc" / "thiếu bản ghi" / "chỉ có trong CMS" / "trùng khoá"
- [ ] Lịch diễn có chip "chỉ so trường", **không** đề xuất thêm lại suất đã xoá
- [ ] "Xem" → danh sách chi tiết từng thay đổi trước khi ghi
- [ ] "Điền chỗ trống" → chỉ điền ô đang trống; ô đã nhập (kể cả số 0 và công tắc tắt) không bị đè
- [ ] "Ghi đè cả chỗ khác bản gốc" → hỏi xác nhận; ảnh đã tải lên Storage và ảnh Drive **không bị đè**
- [ ] "Xoá sạch rồi nạp lại" → hỏi confirm + bắt gõ XOA; gõ sai → "Đã huỷ, không xoá gì cả."
- [ ] Xoá sạch không đụng Đơn đặt chỗ và `quan-tri`; ảnh của bản ghi bị xoá khỏi Storage
- [ ] Hỏng giữa chừng → báo dở tới đâu, bấm lại chạy tiếp được

## 11. Gộp nhân sự (`gop-nhan-su.html`)

- [ ] Đọc hai mục cũ `nghe-si` + `lanh-dao`, xem trước kết quả gộp trước khi ghi
- [ ] Tách đúng quân hàm / nghề / danh hiệu khỏi họ tên (VD "Đại tá, Đạo diễn, NSƯT Đào Văn Lê")
- [ ] Người có ở cả hai bên → gộp thành 1 bản ghi, bật cả 2 vai
- [ ] Hai dòng ghi danh hiệu khác nhau → lấy NSND
- [ ] Cương vị chính = bậc cao nhất từng giữ
- [ ] Dữ liệu hai mục cũ giữ nguyên, không bị xoá
- [ ] Chạy lại lần 2 → không tạo trùng (hoặc có cảnh báo rõ)

---

## 12. API máy chủ (`/api/*`) — bảo mật & độ bền

- [ ] `/api/lay-bai` thiếu `url` → 400 "Thiếu tham số url."
- [ ] Phương thức POST → 405
- [ ] `url=file:///etc/passwd`, `ftp://…` → "Chỉ nhận đường dẫn http hoặc https."
- [ ] `url=http://127.0.0.1`, `http://localhost`, `http://169.254.169.254`, `http://10.0.0.1`, `http://192.168.1.1`, `http://[::1]` → "trỏ vào mạng nội bộ"
- [ ] Tên miền ngoài chuyển hướng về 127.0.0.1 → bị chặn ở chặng chuyển hướng
- [ ] Chuyển hướng > 4 lần → báo vòng vo
- [ ] Trang > 3 MB → "Nội dung quá nặng."; phản hồi > 12 giây → "Trang phản hồi quá chậm."
- [ ] `/api/lay-anh` với link không phải ảnh → 415; ảnh > 5 MB → "Ảnh nặng quá 5 MB…"
- [ ] `/api/lay-anh` lấy được ảnh VnExpress (báo chặn tải chéo, cần Referer)
- [ ] `/api/drive-thu-muc` id rỗng / có ký tự lạ → "Mã thư mục không hợp lệ."
- [ ] Ghi nhận: các API này **ai cũng gọi được, không cần đăng nhập** — cân nhắc có cần chặn thêm không
- [ ] Mọi API trả `Cache-Control: no-store`

## 13. Triển khai (Vercel)

- [ ] Mọi trang trả header `X-Robots-Tag: noindex, nofollow`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`
- [ ] Không nhúng CMS vào iframe được
- [ ] Đường dẫn gọn (`/app`, `/soan-bai`) hoạt động nhờ `cleanUrls`
- [ ] Sau khi sửa JS/CSS, tăng số `?v=` trong HTML → người dùng nhận bản mới, không dính cache cũ
- [ ] Mở bằng `file://` → (dự kiến) trang trắng — chỉ ghi nhận, không phải lỗi

## 14. Trình duyệt & dữ liệu lớn

- [ ] Chạy đủ các luồng chính trên Chrome, Edge, Firefox, Safari (Mac/iPhone)
- [ ] Trình duyệt ẩn danh chặn sessionStorage/localStorage → CMS không vỡ, chỉ mất nhớ lọc / nháp
- [ ] Mục có vài trăm bản ghi (VD Thư viện ảnh) → tìm kiếm vẫn mượt khi gõ
- [ ] Bài viết rất dài (vài chục nghìn ký tự, 20 ảnh) → soạn, hoàn tác, lưu vẫn ổn
- [ ] Mạng chập chờn (DevTools → Slow 3G / Offline) giữa lúc lưu → báo lỗi rõ, không mất dữ liệu đang gõ
