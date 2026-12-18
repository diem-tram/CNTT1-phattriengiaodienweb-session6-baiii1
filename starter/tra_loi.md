# Kết quả kiểm tra - N3 (Lịch ngày hội khu phố Cầu Tre)

- `h1, h2`: khớp 1 `h1` và các `h2` trên trang; không dùng bộ chọn rộng hơn để tránh đổi màu và phông của nội dung thường.
- `main > section > ul > li`: khớp các mốc giờ cấp 1 của lịch; không dùng `ul > li` rộng hơn để tránh làm đậm và đổi màu danh sách Giải thưởng và Lưu ý.
- `main > section > ul > li > ul > li`: khớp các trận cấp 2 của lịch; không dùng bộ chọn rộng hơn để giữ độ đậm và màu riêng cho cấp 2.
- Computed kiểm tra:
  - "7 giờ 30: Kéo co": `font-weight: 700`, `color: rgb(27, 79, 114)`
  - "Tổ 1 gặp Tổ 2": `font-weight: 400`, `color: rgb(61, 61, 61)`
  - "Đội nhất kéo co...": `font-weight: 400`, `color: rgb(0, 0, 0)`