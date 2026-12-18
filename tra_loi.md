# Báo cáo phân tích P3 - Câu lạc bộ thơ Trăng Non

- **Mức mạng giả lập đã chọn:** Slow 4G

## 1 & 2. Bảng tổng hợp dự đoán và số đo thực tế

| Bản | Phông của h1 / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau style.css |
| --- | --- | --- | --- |
| `ban-link` | [Xem Rendered Fonts để điền] | 6 (158 kB, Load: 2.65 s) | Song song với `style.css` |
| `ban-import` | [Chưa có ảnh đo — bạn mở `ban-import` để đo] | [...] | [...] |
| `ban-import-sau` | Georgia / Arial / Arial (nghiêng) | 0 | Không tải (bị bỏ qua do `@import` đặt sau quy tắc `body`) |
| `ban-moi-kieu` | [Xem Rendered Fonts để điền] | 9 (387 kB, Load: 3.97 s) | Song song với `style.css` |

## 3. Giải thích chỗ dự đoán lệch số đo & Thông báo trình kiểm CSS

- **Chỗ lệch giữa dự đoán và thực tế:**
  - `ban-import-sau`: Dòng `@import` nằm sau `body { ... }` nên trình duyệt bỏ qua hoàn toàn, không tải `css2` và rơi về phông dự phòng (`Georgia`, `Arial`).
  - `ban-link` và `ban-moi-kieu`: Đều tải `css2` song song với `style.css`, nhưng `ban-moi-kieu` gọi thêm kiểu nghiêng và nhiều độ đậm hơn nên phải tải tới 9 tệp phông (387 kB) so với 6 tệp (158 kB) của `ban-link`.

- **Thông báo lỗi ở tab Issues (DevTools) cho `ban-import-sau`:**
  > An @import rule was ignored because it wasn’t defined at the top of the stylesheet. Such rules must appear at the top, before any style declaration and any other at-rule with the exception of @charset and @layer.

- **Thông báo của W3C CSS Validator cho `ban-import-sau/css/style.css`:**
  > [Mở https://jigsaw.w3.org/css-validator/ → chọn "by file upload" → tải `ban-import-sau/css/style.css` → chép nguyên văn thông báo lỗi vào đây]

## 4. Chọn một bản cho câu lạc bộ

- **Bản được chọn:** `ban-link`
- **Hai lý do dựa trên số đo:**
  1. **Tải song song:** Trên cột Waterfall, `css2` và `style.css` bắt đầu tải cùng lúc ngay sau `index.html`, giúp rút ngắn thời gian chờ so với cách dùng `@import`.
  2. **Nhẹ hơn cho mạng 3G/Slow 4G:** `ban-link` chỉ tải 6 tệp phông (`158 kB transferred`, xong trong ~2.65 s), nhẹ hơn nhiều so với `ban-moi-kieu` (9 tệp, `387 kB`, ~3.97 s).