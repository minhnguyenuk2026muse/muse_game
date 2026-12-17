# Muse Game

Hai game web mini chạy thẳng trong trình duyệt — không cần cài đặt hay build.

- **🌻 Nông Trại Vui Vẻ** (`farm.html`): trồng cây, tưới nước, nuôi thú, thu hoạch và bán nông sản kiếm tiền mua giống mới. Cây và thú đều bắt đầu từ nhỏ, phải chăm sóc và chờ thời gian mới lớn lên được. Game tự lưu tiến trình.
- **Thao Thiết — Đấu Trường Đồng** (`index.html`): game đấu boss Thao Thiết (Taotie).

## Chơi thử

Mở `index.html` bằng trình duyệt, hoặc bật **GitHub Pages** cho repo (Settings → Pages → Deploy from a branch → `main` / root) rồi mở link Pages.

## Điều khiển

| Phím | Hành động |
|---|---|
| `WASD` / phím mũi tên | Di chuyển |
| `J` | Chém thường |
| `K` | Chém nặng (hồi chiêu lâu hơn) |
| `Shift` / `Space` | Lăn né (miễn nhiễm sát thương khi lăn) |
| `R` | Chơi lại |

Trên điện thoại: kéo trên màn hình để di chuyển, dùng các nút Chém / Chém nặng / Lăn né.

## Boss

Thao Thiết có vuốt cận chiến (có vòng cảnh báo đỏ), vồ lao khi bạn đứng xa, gầm sóng xung kích, và **nổi điên khi còn dưới 40% máu**: nhanh hơn, đánh mạnh hơn, mắt vàng dưới nách cháy rực. Mẹo: dụ nó lao hụt rồi chém nặng khi nó choáng.

## Cấu trúc

Toàn bộ game nằm trong một file `index.html` (HTML + CSS + JavaScript, vẽ bằng Canvas). Muốn sửa cân bằng game, tìm các số `hp`, `speed`, `dmg` trong phần `<script>`.
