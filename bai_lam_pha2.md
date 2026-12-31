# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:*Hồ Gia Bảo*
- **Lớp:*CNTT 1*
- **Link repository:*https://github.com/hgb2007-hcm/HCM-K26-CNTT1_GDWeb_H01*
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ảnh bị cố định chiều cao, có thể méo hình hoặc cắt tỷ lệ ở mọi bề rộng. | Đặt `width: 100%; height: auto;` và dùng `object-fit` nếu cần cắt. |
| 2 | `@media (min-width: 768) { ... }` | Thiếu đơn vị `px` nên media query không hợp lệ ở 768px trở lên. | Viết `@media (min-width: 768px)`. |
| 3 | `.header-inner { flex-direction: column; }` đặt mặc định trong AI CSS | Trên 768px phải chuyển sang một hàng, nhưng breakpoint sai nên header vẫn xếp dọc hoặc không theo ý muốn. | Đặt header mặc định theo ý mobile, sau đó ghi đè `flex-direction: row` trong media query hợp lệ. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 358px | Không |
| 768px | 2 | 360px | Không |
| 1280px | 3 | 373px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không phát sinh sai số khác; CSS dùng 1 thẻ ở dưới 768px, 2 thẻ từ 768px và 3 thẻ từ 1024px.
