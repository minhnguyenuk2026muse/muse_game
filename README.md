# Muse Game

Các game web mini chạy thẳng trong trình duyệt — không cần cài đặt hay build.

- **🏯 Tam Quốc Chí — Aria vs Marlowe** (`tamquoc.html`): bản đồ Trung Quốc thời Tam Quốc (Tương Dương, Hứa Xương, Lạc Dương, Trường An, Thành Đô, Kiến Nghiệp…), mỗi người 1 thành khởi đầu ngang nhau, xây phủ thành/nông trường/chợ/doanh trại/lò rèn/chiêu hiền quán/tường thành, huấn luyện bộ binh/cung binh/kỵ binh/máy bắn đá, chiêu mộ 16 danh tướng (Quan Vũ, Lữ Bố, Triệu Vân, Gia Cát Lượng…) với kỹ năng riêng và lên cấp qua trận mạc, đem quân cướp bóc/chiếm thành chư hầu và cướp đất của nhau. Marlowe cũng chiêu mộ tướng, mở rộng và tấn công bạn.
- **🏛️ Đế Chế Đảo — Aria vs Marlowe** (`ikariam.html`): game chiến thuật kiểu Ikariam chơi cùng Marlowe: xây thành, khai thác gỗ/đá/rượu/pha lê/lưu huỳnh, nghiên cứu, huấn luyện quân, đóng thuyền đi cướp bóc và chiếm đảo. Marlowe có đế chế riêng, tự mở rộng, nhắn tin ngoại giao và đem quân cướp đất của bạn. Chiếm được thủ đô Marlowe Polis là thắng!
- **🔫 Contra — Jungle** (`contra.html`): game run-and-gun màn rừng rậm kiểu Contra gốc: chạy bắn 8 hướng, nhảy lộn, 1 phát chết, nhặt súng M/S/L/F/B/R, qua cầu, phá tường căn cứ cuối màn. Điều khiển: phím mũi tên chạy/ngắm, `Z` bắn, `X` nhảy, `Enter` bắt đầu. Thử mã huyền thoại ↑↑↓↓←→←→BA ở màn hình chính nhé!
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
