# Checklist kiểm thử GIAO DIỆN — CMS Nhà hát Chèo Quân đội

Cách dùng: test ở **4 khổ màn hình** cho mỗi mục lớn — **1440px**, **1280px**
(laptop phổ biến), **~860px** (máy tính bảng), **375px** (điện thoại). Dùng F12 →
biểu tượng điện thoại (Ctrl+Shift+M) để đổi khổ. Có lỗi thì chụp màn hình kèm
khổ đang dùng.

Các mốc chuyển bố cục trong `cms.css`: **900px** (menu trái thành menu trượt,
trang soạn bài thành 1 cột), **860px** (thanh lọc xếp dọc), **720px** (màn chọn
lối soạn bài thành 1 cột), **560px** (khung xem bài báo xếp dọc).

---

## 0. Lỗi giao diện nghi ngờ (thấy khi đọc code)

- [ ] **Khung "Có bản nháp chưa lưu" và "Đã lấy về … ký tự"** dùng lớp `nhac--tot`, mà lớp này **không có trong `cms.css`** → đang hiện màu vàng giống cảnh báo thay vì màu xanh "thành công". Kiểm tra và quyết định có thêm kiểu xanh không.
- [ ] **Hộp thoại không giữ phím Tab bên trong**: mở hộp thoại → bấm Tab liên tục → con trỏ có chạy ra các nút phía sau lớp nền tối không.
- [ ] **Đóng hộp thoại không trả con trỏ về nút đã bấm**: đóng xong, bấm Tab xem con trỏ nằm ở đâu.
- [ ] **Bảng màu (A / ▭) trên thanh công cụ soạn bài** không tự đóng khi bấm ra ngoài (dùng `<details>`): mở bảng màu chữ rồi mở bảng tô nền → có bị mở cả hai chồng lên nhau không.
- [ ] **Nút trên thanh công cụ soạn bài chỉ có `title`, không có `aria-label`**, và nhiều nút là biểu tượng (⬅ ↔ ➡ ☰ ¶ ❝ 🔗 ⛓ 🖼 Tx): xem trên điện thoại (không có hover để hiện title) người dùng có hiểu nút nào làm gì không.
- [ ] **Nút đang bật không có trạng thái**: bôi đậm một đoạn, đặt con trỏ vào đó → nút **B** không sáng lên; ô Phông/Cỡ luôn quay về "Phông"/"Cỡ" sau khi chọn. Cân nhắc có cần không.
- [ ] **Toast tự tắt sau 4,2 giây** kể cả toast lỗi dài (VD lỗi Drive, lỗi nhập bảng tính): đọc kịp không.
- [ ] **Trang đăng nhập & nap-du-lieu dùng `style=""` viết tay** (màu lỗi, khoảng cách): kiểm tra khớp tông với phần còn lại.

---

## 1. Nhận diện chung

- [ ] Phông tải đúng: tiêu đề dùng **Playfair Display**, chữ thường dùng **Montserrat**; tiếng Việt có dấu không bị rơi về phông hệ thống (soi chữ "Ượ", "ỗ", "ữ")
- [ ] Mạng chậm/chặn Google Fonts → chữ vẫn đọc được bằng phông dự phòng, không vỡ bố cục
- [ ] Bảng màu thống nhất: đỏ `#cc4752` (nút chính, mục đang chọn), vàng `#ffcd00` (nhấn), xanh quân đội `#182621` (menu trái), nền kem `#f7f4ee`
- [ ] Logo hiện đúng tỉ lệ, **không** bị kéo cao (ở menu trái 36px, ở trang đăng nhập 62px)
- [ ] Biểu tượng tab (favicon) là logo Nhà hát
- [ ] Tiêu đề tab đúng từng trang: "Đăng nhập · …", "Quản lý nội dung · …", "Soạn bài viết · …", "Nạp dữ liệu ban đầu · …", "Gộp Nghệ sĩ và Lãnh đạo · …"
- [ ] Toàn bộ chữ trên giao diện là tiếng Việt, không lẫn mã kỹ thuật (`cheo-co`, `hoat-dong`, `permission-denied`…) ở chỗ người dùng đọc
- [ ] Cách viết thống nhất: "Xoá" hay "Xóa", "Huỷ" hay "Hủy", "ảnh" … — chọn một kiểu và dùng khắp nơi

## 2. Nút bấm

- [ ] 3 kiểu nút phân biệt rõ: **thường** (viền xám), **chính** (nền đỏ), **nguy hiểm** (chữ đỏ viền hồng, rê chuột thành nền đỏ)
- [ ] Rê chuột: nút thường đậm viền; nút chính đỏ đậm hơn
- [ ] Nút bị khoá mờ 50% và con trỏ hình "cấm"
- [ ] Nút nhỏ (`nut--nho`) cao 34px, nút thường 42px — bấm được bằng ngón tay trên điện thoại
- [ ] Chữ trên nút đổi khi đang xử lý ("Đang lưu…", "Đang đọc…", "Đang đăng nhập…") rồi trở về đúng chữ cũ
- [ ] Nút có thuộc tính ẩn (Bỏ ảnh khi chưa có ảnh, Xoá lọc khi chưa lọc) **thật sự ẩn**
- [ ] Nút xoá luôn là kiểu nguy hiểm, không bao giờ là nút đỏ đặc dễ bấm nhầm thành "đồng ý"

## 3. Trang đăng nhập

- [ ] Nền chuyển màu xanh quân đội → nâu vàng, thẻ trắng ở giữa màn
- [ ] 1440px / 375px: thẻ luôn ở giữa, không tràn, cách mép ít nhất 24px
- [ ] Điện thoại xoay ngang: thẻ cuộn được, không bị cắt
- [ ] Ô nhập cao 44px, viền đỏ + quầng đỏ nhạt khi được chọn
- [ ] Dòng lỗi đỏ đậm, hiện ngay trên nút Đăng nhập, biến mất khi gửi lại
- [ ] Thông báo "Đã gửi thư đặt lại mật khẩu" hiện khung vàng phía trên form
- [ ] Trình duyệt gợi ý lưu / tự điền mật khẩu đúng (autocomplete username / current-password)
- [ ] Bàn phím điện thoại: ô email bật bàn phím có @

## 4. Khung ứng dụng & menu

### Máy tính (> 900px)
- [ ] Menu trái rộng 248px, nền xanh quân đội, dính khi cuộn trang
- [ ] Menu dài hơn màn hình (màn thấp) → menu tự cuộn riêng, Đăng xuất vẫn với tới
- [ ] Mục đang mở tô nền đỏ chữ trắng; rê chuột mục khác sáng nhẹ
- [ ] Biểu tượng mỗi mục đúng nghĩa, cùng cỡ 19px, thẳng hàng với chữ
- [ ] Huy hiệu số đơn mới (vàng) nằm sát phải dòng "Đơn đặt chỗ"
- [ ] Chân menu: Hướng dẫn sử dụng, email (email dài tự xuống dòng không tràn), nút Đăng xuất rộng hết khung
- [ ] Vùng nội dung không bị menu đè; nội dung rộng (bảng) cuộn ngang trong khung, không đẩy cả trang

### Điện thoại / máy tính bảng (≤ 900px)
- [ ] Menu trái ẩn, có nút ☰ (44×44px) cạnh tiêu đề mỗi màn
- [ ] Bấm ☰ → menu trượt từ trái (270px) + nền tối mờ phía sau
- [ ] Bấm nền tối hoặc bấm một mục → menu đóng
- [ ] Menu đang mở không cuộn được nội dung phía sau (hoặc chấp nhận được)
- [ ] Hiệu ứng trượt mượt; bật "giảm chuyển động" trong hệ điều hành → không còn hiệu ứng

## 5. Tổng quan

- [ ] Lưới thẻ số tự chia cột (tối thiểu 190px/thẻ): 1440px ~5 cột, 375px 1 cột
- [ ] Số to (32px, đỏ, phông có chân), nhãn nhỏ xám bên dưới; viền trái đỏ
- [ ] Rê chuột thẻ có bóng nhẹ; cả thẻ bấm được
- [ ] Khung vàng "Còn N mục chưa có dữ liệu" hiện đúng khi có mục trống
- [ ] Nút "Nạp dữ liệu" ở góc phải tiêu đề

## 6. Màn danh sách

### Đầu trang
- [ ] Tiêu đề 30px (24px trên điện thoại), mô tả xám tối đa ~620px rồi xuống dòng
- [ ] Cụm nút bên phải (Xem trên web / Xuất Excel / Nhập bảng tính / Tải nhiều ảnh / + Thêm mới) — khi hẹp xuống dòng gọn gàng, nút "+ Thêm mới" vẫn nổi bật
- [ ] Điện thoại: nút ☰, tiêu đề và cụm nút không đè nhau

### Thanh lọc
- [ ] **1280px**: nhóm ô lọc nằm trọn một hàng; nhóm phụ (lọc nhanh, số đếm, Xoá lọc) xuống hàng dưới **nguyên cụm**, không có ô chọn nào nằm trơ một mình
- [ ] **1440px**: hai nhóm cùng một hàng
- [ ] Kiểm tra riêng **Tin tức** và **Lịch diễn** (nhiều bộ lọc nhất) ở 1280px
- [ ] Ô chọn dài (VD "Chương trình nghệ thuật", "Nhận đặt chỗ: tất cả") bị cắt bằng "…" tối đa 205px, mở ra thì đọc đủ
- [ ] Ô ngày 126px, có mũi tên → ở giữa; rê chuột hiện tooltip "… từ ngày / đến ngày"
- [ ] **≤ 860px**: mỗi ô chọn và cặp ô ngày chiếm trọn một hàng; nhóm phụ rộng hết khung
- [ ] Nút lọc nhanh dạng viên thuốc; đang bật → nền đỏ chữ trắng
- [ ] Số đếm "X / Y mục" nằm cuối hàng, không xuống dòng giữa chừng

### Thanh chọn nhiều
- [ ] Nền hồng nhạt, viền trái đỏ; "Đã chọn N mục" bên trái, 3 nút bên phải
- [ ] Điện thoại: các nút xuống dòng gọn, vẫn bấm được

### Bảng
- [ ] Khung trắng bo góc 10px, viền nhạt
- [ ] Tiêu đề cột chữ in hoa nhỏ, xám, **dính trên cùng** khi cuộn bảng dài
- [ ] Rê chuột hàng → nền sáng nhẹ; hàng đã tích → nền hồng
- [ ] Ảnh nhỏ 52×40px bo góc, cắt vừa khung không méo; không có ảnh → ô gạch "—"
- [ ] Ảnh Drive / ảnh Storage hiện được ở ảnh nhỏ (không vỡ)
- [ ] Chip trạng thái: Hiện (xanh), Ẩn (xám); đơn đặt chỗ: Mới (vàng), Đã liên hệ (xám), Đã xác nhận (xanh), Đã huỷ (đỏ)
- [ ] Nút Sửa / Xoá luôn nằm sát phải, không xuống dòng
- [ ] Tiêu đề rất dài → xuống dòng trong ô, không đẩy nút ra ngoài
- [ ] Bảng rộng hơn màn (≥ 640px) → cuộn ngang **trong khung bảng**
- [ ] **Lịch diễn** (bảng tính): kẻ ô đủ 4 cạnh, cột chia đều, hàng chẵn/lẻ khác màu, chữ dài bị cắt "…", cột thao tác 152px và **nút Xoá không bị cắt**
- [ ] Ô tích 16×16 màu đỏ, căn giữa cột

### Trạng thái
- [ ] Đang tải: vòng xoay đỏ + "Đang tải…" ở giữa
- [ ] Trống / Không khớp lọc / Lỗi quyền: tiêu đề phông có chân + đoạn giải thích căn giữa, tối đa 460px

## 7. Hộp thoại

- [ ] Lớp nền tối xanh mờ, hộp trắng bo 14px ở giữa; hiện/ẩn mờ dần 0,18 giây
- [ ] Hộp thường rộng tối đa 620px; hộp xoá một mục hẹp 430px
- [ ] Hộp cao tối đa 92% màn hình: phần thân **cuộn riêng**, đầu (tiêu đề) và chân (Huỷ / nút chính) luôn thấy
- [ ] Biểu mẫu dài (Nhân sự, Vở diễn, Ảnh bìa) trên điện thoại 375px: cuộn được tới ô cuối, nút Lưu luôn ở chân
- [ ] Bàn phím điện thoại bật lên không che mất ô đang gõ
- [ ] Nút chân hộp căn phải, Huỷ trước nút chính
- [ ] Hộp Xoá nhiều: khung đỏ cảnh báo, danh sách tên cuộn riêng (tối đa 190px), ô gõ XOA rõ ràng

### Ô nhập trong biểu mẫu
- [ ] Nhãn đậm 13.5px phía trên, dấu * đỏ cho ô bắt buộc
- [ ] Mọi ô cao 44px, rộng hết khung; ô nhiều dòng tối thiểu 108px, kéo giãn theo chiều dọc
- [ ] Đang chọn ô: viền đỏ + quầng đỏ nhạt
- [ ] Ô lỗi: viền đỏ + dòng "Bắt buộc điền." đỏ đậm ngay dưới
- [ ] Gợi ý (`goiY`) xám nhỏ dưới ô, không lẫn với lỗi
- [ ] Công tắc (checkbox) 18px màu đỏ, chữ bên phải, bấm vào chữ cũng bật/tắt
- [ ] Ô ẩn/hiện theo phụ thuộc không làm giật bố cục khó chịu
- [ ] Ô chọn có dòng "— chọn —" đầu tiên
- [ ] Datalist gợi ý (Vở diễn, Chủ đề) hiện dưới ô đúng kiểu trình duyệt

### Ô ảnh
- [ ] Khung xem trước 132×100px viền gạch; ảnh cắt vừa khung
- [ ] Các nút Chọn ảnh / Bỏ ảnh xếp dọc cạnh khung; chữ trạng thái "Đang tải lên… / Đã tải lên" xám nhỏ
- [ ] Hàng dán link Drive bên dưới: ô co giãn + nút "Lấy ảnh" cùng hàng, không tràn trên 375px

### Khung chỉ xem (Đơn đặt chỗ)
- [ ] Nền kem, 2 cột (nhãn 148px | giá trị); **≤ 900px** thành 1 cột
- [ ] Email / ghi chú dài tự xuống dòng không tràn

## 8. Tải nhiều ảnh

- [ ] Vùng kéo thả viền gạch 2px; kéo tệp qua → viền đỏ nền hồng
- [ ] Ô dán link Drive + gợi ý + nút "Thêm ảnh từ Drive" rõ ràng
- [ ] Lưới ảnh tự chia cột (tối thiểu 150px), ảnh tỉ lệ 4:3 cắt vừa
- [ ] Nút × tròn ở góc phải trên mỗi ảnh, rê chuột thành đỏ
- [ ] Nhãn "Drive" ở góc trái trên ảnh từ Drive
- [ ] Ô chú thích dưới từng ảnh; dòng lỗi đỏ dưới ô khi tấm đó lỗi
- [ ] Dòng tiến độ "Đang tải lên x / N ảnh…" nền kem, chữ đậm
- [ ] Chọn 30–50 ảnh → hộp thoại vẫn cuộn mượt, các ô điền chung ở dưới vẫn tới được

## 9. Nhập bảng tính & Lấy bài báo (hộp thoại)

- [ ] Chip tóm tắt: thêm mới (xanh), cập nhật (vàng), lỗi (đỏ) trên cùng một hàng
- [ ] Danh sách lỗi nền hồng, cuộn riêng khi dài
- [ ] Khung xem bài báo: ảnh 140px bên trái + chữ bên phải; **≤ 560px** xếp dọc, ảnh rộng hết
- [ ] Không có ảnh → ô "Không tìm thấy ảnh" cùng kích thước
- [ ] Khung cảnh báo trùng bài màu đỏ

## 10. Trang soạn bài

### Màn chọn lối
- [ ] Tiêu đề "Bài viết mới" 32px giữa màn, 2 thẻ to cạnh nhau
- [ ] Rê chuột thẻ: viền đỏ, bóng, nhích lên 2px
- [ ] **≤ 720px**: 2 thẻ xếp dọc
- [ ] Biểu tượng ✍ 🔗 hiện được trên Windows / Mac / điện thoại (emoji)

### Thanh trên cùng
- [ ] Dính trên cùng khi cuộn; trái: "← Danh sách tin" + tiêu đề trang; phải: trạng thái + Xem thử + Lưu bài
- [ ] Hẹp: hai cụm xuống dòng gọn, nút Lưu bài không bị đẩy khuất
- [ ] Chữ trạng thái ("Chưa lưu", "Đã lưu") đủ rõ, không nhảy bố cục khi đổi độ dài

### Bố cục 2 cột
- [ ] > 900px: cột chính co giãn + cột phải 296px; cột phải **dính** khi cuộn bài dài
- [ ] ≤ 900px: 1 cột, cột phải xuống dưới, hết dính
- [ ] Dải "Nhà hát tự soạn / Biên soạn từ bài báo" + nút đổi lối ở trên cùng; ≤ 720px nút xuống dòng
- [ ] Ô dán link báo một hàng + nút "Lấy về"
- [ ] Ô tiêu đề bài to (22px, phông có chân, cao 52px)
- [ ] Dải khôi phục nháp: chữ bên trái, 2 nút bên phải; hẹp thì xuống dòng

### Thanh công cụ
- [ ] Dính ngay dưới thanh trên cùng khi cuộn (> 900px); ≤ 900px không dính
- [ ] Các nhóm nút cách nhau bằng vạch đứng; khi hẹp xuống dòng gọn, không tràn
- [ ] Nút 34×32px, rê chuột nền kem, bấm nền xám
- [ ] Nút ↶ ↷ mờ khi không dùng được
- [ ] Ô chọn Phông (≤130px) và Cỡ (≤66px) không bị cắt chữ khó đọc
- [ ] Bảng màu thả xuống: lưới 5 ô 26px, nổi trên ô soạn (không bị ô soạn che), ô ✕ bỏ màu
- [ ] Bộ đếm chữ sát phải; ≤ 900px xuống dòng riêng
- [ ] Biểu tượng (B, I, H2, H3, ¶, ❝, •—, 1—, 🔗, ⛓, 🖼, Tx) hiển thị đúng trên mọi máy

### Ô soạn
- [ ] Cao tối thiểu 460px, nối liền thanh công cụ (bo góc dưới)
- [ ] Rỗng → chữ mờ "Nội dung bài viết"
- [ ] Đang soạn: viền đỏ 2px
- [ ] Đoạn văn cách nhau 14px; H2/H3 nổi bật hơn chữ thường; trích dẫn có vạch vàng bên trái
- [ ] Ảnh trong bài bo góc, không tràn khung; chú thích ảnh nghiêng xám nhỏ
- [ ] Bảng dán từ báo có kẻ ô
- [ ] Cỡ chữ 8–14pt, 3 phông, 4 màu chữ, 4 màu nền, 4 kiểu căn lề hiện **giống hệt** trên trang web
- [ ] 4 màu chữ đều đọc rõ trên nền trắng/kem; chữ đen đọc rõ trên 4 màu nền

### Xem thử
- [ ] Cửa sổ xem thử: khổ 760px giữa màn, tiêu đề 36px Playfair, tóm tắt có vạch vàng, khung nguồn có vạch đỏ
- [ ] So với trang Tin bài thật trên web: cỡ chữ, khoảng cách dòng, màu, ảnh — khớp

## 11. Thông báo (toast)

- [ ] Hiện góc phải dưới, nối nhau từ dưới lên khi có nhiều
- [ ] 3 màu: thường (xanh quân đội), thành công (xanh lá), lỗi (đỏ đậm)
- [ ] Rộng tối đa 380px, chữ dài tự xuống dòng
- [ ] ≤ 900px: rộng gần hết màn (cách mép 12px)
- [ ] Không che mất nút Lưu / nút chính của hộp thoại ở góc phải dưới (đặc biệt trên điện thoại)
- [ ] Hiện lên có hiệu ứng trượt nhẹ

## 12. Trang Nạp dữ liệu & Gộp nhân sự

- [ ] Nội dung giữa màn, rộng tối đa 820px (nạp) / 980px (gộp), không có menu trái
- [ ] Khung đỏ cảnh báo "Nạp là thêm mới…" và khung đỏ "Xoá sạch…" nổi bật đúng mức nguy hiểm
- [ ] Bảng đối chiếu: chip màu đúng nghĩa; dòng chi tiết nền kem, chữ kỹ thuật nhỏ xám, cuộn được
- [ ] Dòng tiến độ đỏ đậm khi đang xoá / nạp
- [ ] Nút "← Về trang quản lý" ở cuối
- [ ] Điện thoại: bảng cuộn ngang, nút không tràn

## 13. Trợ năng (accessibility) & bàn phím

- [ ] Đi hết một luồng (đăng nhập → thêm lịch diễn → lưu) **chỉ bằng bàn phím** (Tab, Shift+Tab, Enter, Space, Esc)
- [ ] Mọi phần tử có thể bấm đều thấy được viền khi được chọn bằng Tab (đặc biệt nút trong menu trái, chip lọc, ô tích, thẻ Tổng quan, nút thanh công cụ soạn bài)
- [ ] Esc đóng hộp thoại
- [ ] Ô tìm, ô lọc, ô tích có `aria-label` — đọc thử bằng trình đọc màn hình (NVDA / Narrator / VoiceOver)
- [ ] Hộp thoại được đọc là "dialog" với đúng tiêu đề
- [ ] Nút ☰ đọc là "Mở menu"; nút × trên ảnh đọc là "Bỏ ảnh này"
- [ ] Ảnh nhỏ trong bảng có `alt=""` (trang trí) — chấp nhận được
- [ ] Độ tương phản: chữ xám `#6b6459` trên nền kem, chữ menu `#cfd8cb` trên nền xanh, chữ trên chip — đạt tối thiểu 4.5:1 (kiểm bằng DevTools → Contrast)
- [ ] Phóng to trình duyệt 200% → không mất chữ, không chồng chéo, vẫn dùng được
- [ ] Bật "giảm chuyển động" → vòng xoay và hiệu ứng gần như tắt

## 14. Trình duyệt & thiết bị

| | Chrome | Edge | Firefox | Safari Mac | Safari iPhone | Chrome Android |
|---|---|---|---|---|---|---|
| Đăng nhập | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Menu + danh sách | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Thanh lọc | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Hộp thoại + biểu mẫu | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Ô ngày / giờ | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Tải ảnh / kéo thả | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Soạn bài + thanh công cụ | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Bảng màu `<details>` | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Toast | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

Chú ý riêng:
- [ ] Safari: ô `type="date"` / `type="time"` hiện và chọn được
- [ ] Safari iPhone: thanh địa chỉ co giãn không làm menu trượt / trang đăng nhập bị hụt (đã dùng `100dvh`)
- [ ] Firefox: dấu tam giác của `<details>` đã ẩn trên thanh công cụ soạn bài
- [ ] Màn hình độ phân giải cao (Retina, 150% Windows): logo và ảnh không mờ, đường viền 1px không nhòe

## 15. Đối chiếu với trang web công khai

- [ ] Ảnh, chữ, thứ tự sửa trong CMS hiện ra web **đúng như kỳ vọng** cho từng mục (xem mục 4 checklist tính năng)
- [ ] Ảnh khổ Cao / Rộng trong Thư viện ảnh trông cân trên lưới web
- [ ] Ảnh bìa trang chủ: chữ tiêu đề + phần tô vàng + 2 nút đọc rõ trên mọi ảnh (ảnh sáng lẫn tối)
- [ ] Bài viết dài với định dạng đủ kiểu trông giống bản Xem thử
