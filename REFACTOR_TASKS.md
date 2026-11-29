# Refactor – Danh sách công việc

Phạm vi hiện tại: **luồng MVP** = Đăng nhập → Sảnh → Chọn tank → Phòng PvP → Trận → Kết quả.
Các chức năng khác (PvE, guild, thư, shop, ranked, world boss, bạn đồng hành, xếp hạng, quân hàm) **tạm đóng**: không sửa UI, chỉ ẩn lối vào khi cần.

Nguyên tắc: mỗi bước một thay đổi nhỏ, có sao lưu, không đổi gameplay/giao thức.

## Công việc 1 – Đồng nhất UI/UX (font, button, dropdown, input...)

### 1.1 Rà soát (xong)
- [x] Thống kê font-family / font-size / class nút / select trong CSS, HTML, JS
- [x] Xác định gốc lỗi: hai phong cách giao diện (web-panel Inter vs native Tahoma) cùng tồn tại
- [x] Xác định phần không đụng tới: nút ảnh sprite (`m8-native-button`, `m84-native-button`, `m8-image-button`...)

### 1.2 Viết bộ common (xong)
- [x] `www/html5/ui_common.css`: token `--bb-*`, `.bb-btn`, `.bb-select`, `.bb-input`, `.bb-field`, class chữ

### 1.3 Áp dụng cho luồng MVP
- [ ] Sao lưu `index.html`, `m8_ui_helpers.js`, `m813_runtime_manifest.json` vào `.work/backup_ui_common/`
- [ ] Thêm `<link ui_common.css>` vào `index.html` (sau `m8.css`, trước các file theo màn)
- [ ] `index.html`: gắn `bb-btn` cho `<button>`, `bb-select` cho `<select>`, `bb-input` cho `<input>` của form đăng nhập, form bot/phòng, thanh công cụ trận, cài đặt trận
- [ ] `m8_ui_helpers.js`: `actionButton` → thêm `bb-btn`, `selectInput` → thêm `bb-select`, `textInput` → thêm `bb-input`, `field` → thêm `bb-field`
- [ ] `style.css`: bỏ `font-family: Inter...`, dùng `var(--bb-font)`
- [ ] Gom các luật select rời rạc (`m8.css` dòng 28–36, `m81_settings.css`, `m81345_shop.css`) về `.bb-select`
- [ ] Thay font lẻ (Arial, Verdana, Georgia) trong CSS luồng MVP bằng `var(--bb-font)`

### 1.4 Toàn vẹn tài nguyên (bắt buộc sau mọi chỉnh sửa CSS/JS)
- [ ] Tìm cách tính `bundleSha256` trong `m813_runtime_manifest.json`
- [ ] Viết `tools/rebuild_manifest.py`: tính lại hash từng file, `bundleSha256`, mã build
- [ ] Cập nhật mã build trong `index.html` (meta, importmap, các `?v=`)
- [ ] Kiểm tra khớp với manifest trước khi giao

### 1.5 Kiểm thử (làm trên máy bạn)
- [ ] Mở game, đi hết luồng MVP, so sánh với bản trước
- [ ] Ctrl+F5 để xoá cache, xác nhận không có lỗi "thiếu tài nguyên"
- [ ] Kiểm tra: nút (hover/disabled/focus), dropdown (popup đọc được), font đồng nhất

## Công việc tiếp theo (chờ bạn giao)
- [ ] (sẽ bổ sung theo từng công việc bạn nêu)

## Tạm đóng (ngoài MVP)
PvE, guild, thư, shop, ranked, world boss, bạn đồng hành, bảng xếp hạng, quân hàm, gara nâng cao.
