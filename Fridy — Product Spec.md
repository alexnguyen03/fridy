# Fridy — Product Spec

Nov 27, 2026 · @Alex Nguyen

## Tổng quan

Fridy biến điện thoại thành bảng điều khiển livestream: bấm một lần để đổi scene, tắt mic, phát hiệu ứng âm thanh, quản lý chat. App mã nguồn mở, mở rộng bằng extension, bản đầu tiên tập trung vào OBS.

- **Tên:** Fridy, đọc là /ˈfraɪ.di/, giống "Friday". Thứ Sáu là ngày để chơi game và nghỉ ngơi sau một tuần làm việc.
- **Tagline:** *Fridy — every stream feels like Friday.*
- **Giấy phép:** mã nguồn mở, mô hình freemium (xem phần Freemium).

## Mục tiêu và ngoài phạm vi

V1 thắng đối thủ ở ba điểm người dùng quan tâm nhất: không rớt kết nối, phím phản ánh đúng trạng thái, bản free rộng rãi.

**Mục tiêu**

1. Dùng điện thoại hoặc tablet sẵn có làm bảng điều khiển, không cần mua thiết bị.
2. Điều khiển OBS đầy đủ ngay từ v1.
3. Kiến trúc extension có từ đầu, để mở rộng không giới hạn về sau.
4. Chạy được trên Windows, macOS và Linux.

**Ngoài phạm vi**

- Không hỗ trợ phần cứng vật lý (Stream Deck, Loupedeck, MIDI). Fridy chỉ tận dụng điện thoại.
- Không phải phần mềm stream: Fridy điều khiển OBS, không thay OBS.
- Không phải trợ lý AI hay chatbot.

## Người dùng và vấn đề của họ

Người dùng chính là streamer dùng OBS, không muốn chi \~$150 cho phần cứng Stream Deck và đang có sẵn điện thoại hoặc tablet cũ.

| Vấn đề ở đối thủ | Ai gặp | Fridy xử lý |
| --- | --- | --- |
| Rớt kết nối Wi-Fi, app reload khi đang live | Elgato Stream Deck Mobile, Deckboard | USB + Wi-Fi tự chuyển, hàng đợi lệnh, báo trạng thái rõ |
| Bản free chỉ 6 phím, Pro thu phí hàng tháng | Elgato | Free không giới hạn số phím |
| Bán lẻ từng add-on (nhiều thiết bị, icon editor, theme) | Touch Portal | Không khóa tính năng cốt lõi |
| Đổi tên scene trong OBS phải restart app | Touch Portal | Đồng bộ hai chiều theo thời gian thực |
| Bản iPad là app iPhone phóng to | Elgato (bản cũ) | Layout riêng cho màn lớn |
| Thiếu thanh trượt âm lượng, chỉ có nút | Touch Portal | Có fader, núm xoay, widget |
| Ít tích hợp, server Windows-only | Macro Deck, MATRIC | Built-in đủ cho OBS, chạy cả 3 OS |

## Kiến trúc

&#91;embedded content: kiến trúc Fridy · app, host, OBS\]

Điện thoại không nói chuyện trực tiếp với OBS: mọi lệnh đi qua Host trên máy tính. Bản thân tính năng OBS cũng là một extension chạy trong Host, nên Twitch hay YouTube sau này được thêm theo đúng cách đó.

## Tính năng v1 (OBS-first)

V1 gồm những gì một streamer dùng OBS cần trong một buổi live, không cần cài thêm extension.

| Nhóm | Tính năng | Ưu tiên |
| --- | --- | --- |
| Kết nối | Quét QR để ghép cặp, tự tìm host trong LAN, USB mode | P0 |
| OBS | Đổi scene, bật/tắt source, mute/unmute, start/stop stream và record | P0 |
| OBS | Mixer âm thanh bằng fader, replay buffer, ảnh xem trước scene | P0 |
| Trạng thái | Phím đồng bộ hai chiều: scene đang live sáng, mic mute đỏ, đổi tên cập nhật ngay | P0 |
| Theo dõi | Bitrate, frame rớt, CPU, thời gian đã live; rung khi frame rớt vượt ngưỡng | P1 |
| Soundboard | Phát file âm thanh, kéo thả file vào phím | P1 |
| Hệ thống | Phím tắt bàn phím, mở app/URL, điều khiển media | P1 |
| Layout | Grid tùy số ô, nhiều page, folder, profile; layout riêng cho iPad/tablet | P0 |
| Onboarding | Tự nhận diện OBS và tạo deck mẫu theo scene có sẵn | P1 |
| Import | Import layout và action OBS từ profile Elgato; action không hỗ trợ được đánh dấu rõ | P2 |
| Dữ liệu | Config lưu dạng file JSON/YAML, export bất kỳ lúc nào, không bắt tạo tài khoản | P0 |

P0 = phải có để phát hành, P1 = nên có trong v1, P2 = có thể lùi sang v1.x.

## Kết nối và độ tin cậy

Mất kết nối khi đang live là lỗi bị phàn nàn nhiều nhất ở cả thể loại, nên đây là yêu cầu số 1 của v1.

1. **Hai đường truyền:** Wi-Fi (LAN) và USB. Rớt đường này thì tự chuyển sang đường kia, người dùng không phải thao tác.
2. **Tự kết nối lại:** client giữ session; kết nối lại xong thì đồng bộ toàn bộ state mà không reload giao diện.
3. **Hàng đợi lệnh:** bấm nút lúc đang mất kết nối thì lệnh được xếp hàng, có thời hạn hết hiệu lực để không chạy lệnh quá cũ.
4. **Xác nhận:** mỗi lệnh có ack từ host; chạy xong thì rung và đổi màu phím, thất bại thì báo lỗi ngay trên phím.
5. **Hiển thị trạng thái:** góc màn hình luôn có chấm trạng thái kết nối và độ trễ; mất kết nối thì rung cảnh báo.
6. **OBS mất kết nối:** host tự kết nối lại obs-websocket và báo riêng trạng thái OBS, tách với trạng thái điện thoại ↔ host.

**Mục tiêu đo được (cần chốt):** độ trễ từ lúc bấm đến lúc OBS chạy lệnh, thời gian tự kết nối lại, và tỉ lệ lệnh bị mất trong một buổi live dài.

## Hệ thống extension

Mọi tính năng built-in, kể cả OBS, được viết bằng chính API extension, giống cách VS Code dùng extension API cho tính năng của nó. Nhờ vậy API được kiểm chứng ngay từ ngày đầu.

**Extension thêm được gì**

| Điểm mở rộng | Ví dụ |
| --- | --- |
| Action | "Ban user", "Bật đèn Hue", "Gọi webhook" |
| Trigger (sự kiện) | Có raid, frame rớt quá ngưỡng, đổi scene |
| State | Biến hiển thị lên phím: số người xem, bài đang phát |
| Widget trên điện thoại | Fader, chat view, đồ thị bitrate |
| Panel trên desktop | Màn hình cài đặt riêng của extension |

**Yêu cầu**

- Cài từ chợ extension trong app bằng một click, không phải restart.
- Manifest khai báo quyền (đọc chat, chạy lệnh hệ thống, truy cập mạng, đọc token nền tảng). Người dùng thấy và duyệt quyền khi cài, như extension trình duyệt.
- Extension chạy tách biệt với host: một extension lỗi hay treo không làm sập Fridy.
- Token của Twitch/YouTube do host giữ; extension chỉ gọi qua API của host, không đọc token trực tiếp.
- Có CLI và template để dev tạo extension mới, kèm tài liệu API.

**Tự động hóa:** trigger → điều kiện → action. Người thường dùng trình kéo thả; dev viết script. V1 chỉ cần trigger từ OBS; trigger từ Twitch đến ở phase sau.

## Freemium

Mọi thứ chạy local đều miễn phí; chỉ thu tiền những thứ tốn chi phí server.

|  | Free | Trả phí |
| --- | --- | --- |
| Số phím, page, profile | Không giới hạn | Không giới hạn |
| Tính năng built-in và extension | Đầy đủ | Đầy đủ |
| Số điện thoại kết nối cùng lúc (LAN) | Không giới hạn | Không giới hạn |
| Đồng bộ và backup config qua cloud | Không | Có |
| Relay qua internet (mod điều khiển từ xa) | Không | Có |
| Theme cao cấp | Không | Có |

Nguyên tắc: không bán lẻ từng add-on, không khóa tính năng cốt lõi sau khi đã cho miễn phí. Giá và hình thức (theo tháng hay trả một lần) chưa chốt.

## Roadmap sau v1

Thứ tự theo giá trị cho người dùng; chưa gắn ngày.

1. **v1 — OBS:** toàn bộ phần Tính năng v1, kết nối ổn định, nền tảng extension.
2. **Twitch:** chat, công cụ mod (ban, timeout, slow mode), event (follow, raid, sub) làm trigger, poll/prediction, chạy quảng cáo.
3. **Chợ extension công khai:** mở cho cộng đồng đăng extension, kèm quy trình review quyền.
4. **YouTube Live:** chat và event (lưu ý quota API chặt hơn Twitch).
5. **Team:** deck riêng cho mod/co-host với quyền giới hạn, điều khiển qua internet (bản trả phí).
6. **Streamlabs Desktop**, sau đó Kick, Facebook, TikTok Live tùy thị trường.

## Câu hỏi mở

- [ ] Tech stack cho host desktop (Electron, Tauri, hay Java/JavaFX) và cho mobile (React Native, Flutter, hay native)?
- [ ] Extension viết bằng ngôn ngữ gì (JS/TS?) và cách cô lập (process riêng, sandbox)?
- [ ] Giao thức giữa điện thoại và host (WebSocket, gRPC) và cách USB mode hoạt động trên iOS lẫn Android?
- [ ] License mã nguồn (MIT, Apache-2.0, GPL)?
- [ ] Giá và hình thức thanh toán của bản trả phí?
- [ ] Ngưỡng cụ thể cho độ trễ và thời gian tự kết nối lại?
- [ ] Có làm tầng tương thích với plugin Elgato không?
- [ ] Giữ domain và handle: fridy.app, getfridy.com, tổ chức GitHub `fridy`.
