# Gấu Trúc Nhỏ — Tài liệu bàn giao (Handover)

> Tài liệu này để bất kỳ agent nào tiếp quản cũng tự vận hành được kênh.
> Cập nhật lần cuối: 17/12/2026. Chủ kênh: Aria (anh). Agent vận hành ban đầu: Marlowe.

## 1. Kênh là gì

- **Tên kênh:** Gấu Trúc Nhỏ - Bé Học Mỗi Ngày
- **Handle:** @GauTrucNhoBeHoc
- **Nền tảng:** YouTube (kênh thuộc tài khoản Google của Aria; agent không giữ mật khẩu, Aria tự đăng nhập khi phiên hết hạn)
- **Ngôn ngữ:** Tiếng Việt
- **Khán giả:** Trẻ 6–12 tuổi, trọng tâm **6–9 tuổi** (10–12 là phụ)
- **Nhân vật chính:** Gấu trúc nhí mũm mĩm, đội mũ tiệc cầu vồng, quàng khăn xanh mint. Bạn bè cố định: thỏ con trắng hồng nơ vàng, voi con xanh xám nơ hồng, khủng long nhí xanh lá.
- **Phong cách hình ảnh:** Hoạt hình 3D dễ thương, màu sáng pastel, biểu cảm rõ, nhận diện được ở kích thước nhỏ.

## 2. Mục tiêu của kênh

1. **Mục tiêu kinh doanh:** Xây kênh thiếu nhi có lượt xem lặp lại cao (trẻ thích là xem liên tục) để đạt điều kiện YouTube Partner Program và kiếm tiền quảng cáo về tài khoản của Aria. Ngưỡng hiện tại: 1.000 người đăng ký + 4.000 giờ xem hợp lệ/12 tháng, hoặc 1.000 đăng ký + 10 triệu lượt xem Shorts hợp lệ/90 ngày. (Lưu ý: ngưỡng có thể thay đổi, kiểm tra lại chính sách YouTube khi gần đạt.)
2. **Mục tiêu nội dung:** Mỗi ngày **2 phim** đều đặn, chất lượng thật, không sản xuất hàng loạt giống hệt nhau (YouTube soi kỹ kênh thiếu nhi AI; nội dung lặp template có nguy cơ không được bật kiếm tiền).
3. **Nguyên tắc:** An toàn cho trẻ em tuyệt đối; không bạo lực, không nhân vật đau khổ kéo dài, không thử thách nguy hiểm, không quảng cáo trá hình. Không mua view/sub, không bot tương tác, không hứa hẹn thu nhập.

## 3. Nghiên cứu thị trường (17/12/2026)

- Trẻ 6–9 tuổi xem nhiều nhất: hoạt hình (~47%), hài hước (~45%), đồ chơi/trò chơi (~45%), âm nhạc (~41%), game (~39%).
- Trẻ 10–12 tuổi: hài (~53%), âm nhạc (~47%), game (~43%), hoạt hình (~37%).
- Trẻ 6–12 **không** còn mê đếm số/màu sắc kiểu mầm non — tránh nội dung 2–5 tuổi.
- Ở Việt Nam, kênh thiếu nhi/gia đình dẫn đầu là Shorts giải trí nhanh + hoạt hình, nhân vật quen mặt.
- Format Shorts hợp tuổi này: thí nghiệm khoa học, sự thật động vật, học vẽ, DIY, truyện ngắn nhân vật cố định, đố vui — mỗi video một ý trong 15–60 giây.

## 4. Ba trụ nội dung (Aria đã duyệt)

1. **Phiêu lưu hài hước** — gấu trúc và bạn bè giải cứu/thử thách, kết bài học nhẹ nhàng (teamwork, bình tĩnh, chia sẻ...).
2. **Khoa học & động vật kỳ thú** — "vì sao...?", thí nghiệm vui an toàn, sự thật chính xác dễ hiểu.
3. **Thử thách & đố vui** — đoán hình, tìm điểm khác nhau, vẽ theo, câu đố giữ chân (đáp án tập sau hoặc cuối video).

Luân phiên ba trụ, mỗi tập một chủ đề mới, không lặp lại tập đã đăng.

## 5. Lịch publish

- **Tần suất:** 2 phim/ngày — 1 Shorts dọc 9:16 (~35–45 giây) + 1 tập ngang 16:9 (~50–90 giây, dài dần khi quy trình ổn định).
- **Giờ chạy sản xuất + publish:** khoảng **10:05 sáng giờ Việt Nam (Asia/Saigon)** mỗi ngày, qua lịch tự động `gau-truc-nho-daily-videos` trong Muse (cửa sổ 9–11 giờ sáng).
- Cuối tuần (khi đủ tập): ghép video tổng hợp dài để tích giờ xem.
- Sau mỗi lần publish, báo cáo cho Aria trong chat: tiêu đề + link công khai của cả 2 phim; nếu lỗi, báo lỗi cụ thể.

## 6. Quy trình sản xuất đã chứng minh hiệu quả

Công cụ tạo video chuyển động thật bị chặn theo khu vực của tài khoản (lỗi 403, không retry được) — **không dùng lại**. Quy trình thay thế:

1. Viết kịch bản tiếng Việt ngắn, hook 2–3 giây đầu, một ý chính, kết có câu đố/lời hẹn tập sau.
2. Tạo hình cảnh hoạt hình 3D bằng công cụ tạo ảnh, dùng hình tham chiếu nhân vật `gau-truc-nho-avatar.jpg` (mũ cầu vồng + khăn mint) để giữ nhất quán nhân vật. Hạn chế chữ trên hình.
3. Giọng kể: nữ tiếng Việt vui tươi, rõ lời (TTS tiếng Việt). Nhạc nền nhẹ dưới giọng kể nếu có.
4. Dựng phim bằng ffmpeg: zoom/pan (zoompan) từng cảnh theo thời lượng giọng kể, concat, xuất MP4 H.264 + AAC. Shorts 1080×1920, tập ngang 1920×1080.
5. Lưu file theo ngày trong thư mục làm việc của kênh, ghi lại tiêu đề đã đăng để tránh trùng.

Giới hạn hiện tại cần nói thẳng với Aria: nhân vật chưa cử động tay chân như phim hoạt hình đầy đủ; nếu Aria muốn nâng cấp chuyển động, cần phương án công cụ khác.

## 7. Quy trình publish

1. Vào YouTube Studio (https://studio.youtube.com) bằng trình duyệt đã đăng nhập tài khoản của Aria. Nếu phiên hết hạn: nhờ Aria tự đăng nhập qua hộp bảo mật/takeover — **không bao giờ xin mật khẩu qua chat**.
2. Xác minh đúng kênh **@GauTrucNhoBeHoc** trước khi upload.
3. Tiêu đề: hấp dẫn, có emoji, chứa từ khóa phụ huynh/bé tìm kiếm. Mô tả: 2–4 dòng tiếng Việt + kêu gọi đăng ký + hashtag `#GauTrucNho #HoatHinhThieuNhi` và hashtag theo chủ đề.
4. Audience: **Yes, it's made for kids**. Khai báo nội dung AI/altered content: **Yes**.
5. Visibility: **Public**. Chờ kiểm tra bản quyền xong, lấy link công khai, báo cáo cho Aria.
6. Aria đã ủy quyền agent tự quyết nội dung và tự publish, không cần duyệt từng tập. Chỉ hỏi lại khi đổi hướng lớn (đổi nhân vật, đổi độ tuổi, đổi tần suất) hoặc khi bị chặn đăng nhập/chính sách.

## 8. Lịch sử đã publish

| Ngày | Phim | Link |
|---|---|---|
| 17/12/2026 | Shorts: Vì Sao Gấu Trúc Chỉ Ăn Tre? 🐼 Bí Mật Ngón Tay Cái Giả | https://youtube.com/shorts/B2_r-lf0ls0 |
| 17/12/2026 | Tập 1: Gấu Trúc Nhỏ Giải Cứu Bạn Thỏ Khỏi Mê Cung Bong Bóng | https://youtu.be/BGWMhZgUboU |

Câu đố đang treo từ Shorts đầu: "Mỗi ngày gấu trúc ăn bao nhiêu ki-lô-gam tre?" — tập khoa học tiếp theo cần trả lời (khoảng 12–38 kg tre/ngày tùy nguồn; nói "hơn 10 kg" cho an toàn) rồi mới đố câu mới.

## 9. Ý tưởng tập tiếp theo (gợi ý, agent tự chọn/luân phiên)

- Thử thách 24 giờ không ăn kẹo của voi con
- Đố bé: con vật nào ngủ đông lâu nhất?
- Cuộc đua xe lá trong rừng xanh
- Thí nghiệm núi lửa baking soda (nhấn mạnh làm cùng người lớn)
- Gấu Trúc Nhỏ và bản đồ kho báu mất tích
- Vì sao voi có vòi dài? / Vì sao thỏ tai dài?
- Tìm 5 điểm khác nhau trong rừng tre
- Học vẽ gấu trúc trong 60 giây

## 10. Việc của Aria (chủ kênh)

- Tạo/giữ tài khoản Google + kênh, đăng nhập lại khi phiên hết hạn.
- Khi kênh đủ điều kiện: khai AdSense, thông tin thuế và ngân hàng để nhận tiền (chỉ Aria tự làm).
- Quyết định các thay đổi hướng lớn.

## 11. Cập nhật tài liệu này

Mỗi khi đổi mục tiêu, lịch publish, quy trình hoặc đạt cột mốc (1.000 sub, bật kiếm tiền...), agent cập nhật file này và đẩy lại lên repo `minhnguyenuk2026muse/muse_game` để bản bàn giao luôn mới.
