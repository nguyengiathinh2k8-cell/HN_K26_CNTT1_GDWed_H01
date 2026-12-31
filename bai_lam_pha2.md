# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 13
- **Họ tên:Nguyễn Gia Thịnh**
- **Lớp:CNTT1**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file xuyenviet/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

### Lỗi 1
- Dòng code gây lỗi: (ghi dòng code sai).
- Hậu quả: (ghi lỗi hiển thị trên trang và kích thước màn hình xảy ra lỗi).
- Cách sửa: (ghi đoạn CSS đúng).

### Lỗi 2
- Dòng code gây lỗi: (ghi dòng code sai).
- Hậu quả: (ghi lỗi hiển thị trên trang và kích thước màn hình xảy ra lỗi).
- Cách sửa: (ghi đoạn CSS đúng).

### Lỗi 3
- Dòng code gây lỗi: (ghi dòng code sai).
- Hậu quả: (ghi lỗi hiển thị trên trang và kích thước màn hình xảy ra lỗi).
- Cách sửa: (ghi đoạn CSS đúng).

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

Sử dụng DevTools (F12 → Toggle device toolbar) để kiểm tra giao diện ở 3 kích thước màn hình:

| Chiều rộng màn hình | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên | Cuộn ngang |
|---|---|---|---|
| 390px | 1 | Đo bằng DevTools | Không |
| 768px | 2 | Đo bằng DevTools | Không |
| 1280px | 2 | Đo bằng DevTools | Không |

### Nhận xét

- **390px:** Có 1 thẻ trên mỗi hàng, Header và Footer xếp theo chiều dọc.
- **768px:** Có 2 thẻ trên mỗi hàng, Header xếp ngang, Footer xếp dọc.
- **1280px:** Có 2 thẻ trên mỗi hàng, Header và Footer đều xếp ngang.
- Hình ảnh tự động co giãn theo khung chứa và giữ nguyên tỉ lệ.
- Trang không xuất hiện thanh cuộn ngang ở cả 3 kích thước.
- Giao diện đáp ứng yêu cầu Responsive Mobile-first.