# Bài N3. Lịch thi đấu ngày hội thể thao khu phố

- Họ và tên: Thi Thành Đạt
- Lớp: D26TXCN03-N

## Các quy tắc CSS trong css/style.css

| Quy tắc | Bộ chọn | Số phần tử khớp trên trang | Vì sao không dùng bộ chọn rộng hơn |
|---|---|---|---|
| 1 | `h1, h2` | 4 (1 thẻ `h1` và 3 thẻ `h2`) | Đề yêu cầu viết chung một quy tắc nhóm cho `h1` và `h2`; nếu dùng bộ chọn rộng hơn như `body` hay `*` thì mọi chữ trên trang, kể cả danh sách giải thưởng và lưu ý, đều đổi phông và màu. |
| 2 | `.schedule > li` | 4 (các mốc giờ: "7 giờ", "7 giờ 30", "9 giờ", "10 giờ 30") | Nếu dùng `li` thì mọi mục của menu, giải thưởng và lưu ý cũng bị in đậm, đổi màu; nếu dùng `.schedule li` thì các trận ở cấp 2 cũng bị chọn vì chúng cũng là `li` nằm trong `.schedule`. |
| 3 | `.schedule > li > ul > li` | 4 (các trận: "Tổ 1 gặp Tổ 2", "Tổ 3 gặp Tổ 4", "Nhóm thiếu nhi", "Nhóm người lớn") | Nếu dùng `li` hay `ul li` thì các mục của danh sách giải thưởng và lưu ý cũng bị đổi màu, trong khi đề yêu cầu giữ nguyên hai danh sách đó. |

## Kiểm ở ngăn Computed

| Phần tử | font-weight | color |
|---|---|---|
| "7 giờ 30: Kéo co" | 700 | rgb(27, 79, 114) |
| "Tổ 1 gặp Tổ 2" | 400 | rgb(61, 61, 61) |
| "Đội nhất kéo co..." | 400 | rgb(0, 0, 0) |
