# BÀI LÀM PHA 2 – HACKATHON 01
 
- **Mã đề:** 07
- **Họ tên:** Bui Hai Dang
- **Lớp:** CNTT2
- **Link repository:** https://github.com/1802nightfury1802-beep/HN-KS26-CNTT2_GDWeb_HACKATHON01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/d6203fc0-889b-4908-b5f9-1ca1d1973657
 
## 4.7. Responsive mobile-first
 
> Chấm trực tiếp trên file tochanh/css/style.css.
 
- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
 
## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)
 
| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng, ảnh bị ép cao 300px nên méo, sai tỉ lệ 3:2 (ảnh trong thẻ và ảnh hero bị kéo dãn hoặc bóp lại). | `img { max-width: 100%; height: auto; }` |
| 2 | `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` | Từ 1024px, quy tắc `.card { flex-basis: 48%; }` viết sau ghi đè, mỗi hàng chỉ có 2 thẻ thay vì 3. | Đặt khối 768px trước, khối 1024px sau. |
| 3 | `.card { flex-basis: 33.33%; }` | Từ 1024px, dù đã sửa thứ tự, 3 thẻ cộng 2 khoảng `gap` 16px vượt 100%, thẻ thứ 3 rớt xuống dòng. | `.card { flex-basis: 31%; }` |
 
## 4.9. Kiểm chứng bằng DevTools
 
### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)
 
| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 390 | Không |
| 768px | 2 | 368.6 | Không |
| 1280px | 3 | 396.8 | Không |
 
Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:
 
Số thẻ mỗi hàng và việc không cuộn ngang đúng yêu cầu Mục 4.7. Thẻ rộng hơn ảnh thiết kế vì quy tắc `.container` (Mục 4.5) chưa được viết.