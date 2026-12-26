# Bản đồ khai cuộc

Bàn cờ 3D với quân cờ là tượng đá chiến binh. Đấu với máy, hoặc gửi một link để đấu với bạn. Không ai cần tài khoản.

**Vào chơi:** https://anhquan123k3.github.io/ban-do-khai-cuoc/

## Đấu với bạn

1. Mở trang, bấm **Đấu với bạn**, rồi **Tạo phòng và lấy link**.
2. Bấm **Chép link**, gửi cho bạn của bạn.
3. Người đó mở link và bấm **Vào đấu**.

Ai lỡ đóng trang thì mở lại đúng link đó trên cùng trình duyệt là vào lại ván. Ai có link cũng vào được phòng khi phòng còn trống, nên chỉ gửi link cho người bạn muốn đấu.

## Nước đi truyền thế nào

GitHub chỉ phát trang web. Nước đi đi qua các trạm chuyển tin MQTT công cộng, miễn phí (EMQX, HiveMQ, Eclipse, Mosquitto). Trang nối nhiều trạm cùng lúc, một trạm hỏng thì trạm khác vẫn chạy. Nội dung được mã hóa bằng khóa nằm trong link, nên người khác ở trạm không đọc được.

Các trạm này không cam kết luôn hoạt động. Khi khó kết nối, mở https://anhquan123k3.github.io/ban-do-khai-cuoc/kiem-tra.html để xem mạng của bạn dùng được trạm nào. Muốn đổi trạm, sửa dòng bắt đầu bằng `const HUBS=` trong `index.html`.

## Nguồn

- Bàn cờ và bản đồ khai cuộc gốc "Opening Atlas" của [Andre Spencer](https://www.linkedin.com/in/andredspencer). Xin giữ dòng ghi tên tác giả trên trang.
- three.js (MIT), chess.js (BSD-2-Clause), pako (MIT), phông Newsreader và Be Vietnam Pro (SIL OFL 1.1).
