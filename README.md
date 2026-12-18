# YouTube Premium cho Shadowrocket

Bản self-host module YouTube Premium, toàn bộ script nằm trong repo này. Không còn phụ thuộc `update-url` của NightmarketServer (link cũ hiện trả về 404).

## Module

```
https://raw.githubusercontent.com/tdzinz/YouTube-Premium-Shadowrocket/refs/heads/main/YouTubePremium.module
```

Cài trực tiếp:

```
shadowrocket://install?module=https://raw.githubusercontent.com/tdzinz/YouTube-Premium-Shadowrocket/refs/heads/main/YouTubePremium.module
```

## Đã cập nhật 2026-12-19

Bản trước chỉ có `youtube.response.js` của Maasea nên có thể lọt quảng cáo/không ổn định với UMP. Bản này dùng đúng bộ script chính thức của Maasea hiện tại:

- `youtube.response.js` — response handler cho `browse/next/player/search/reel/guide/account/get_setting/get_watch/log_event/config`.
- `youtube.request.js` — request handler cho `initplayback` (UMP, qua worker `init-stream.maasea.workers.dev`) và `log_event`.
- Bỏ `[Map Local]` initplayback `&oad` cũ để tránh chồng với request script.
- Giữ `[Rule]` chặn QUIC cho `googlevideo.com` / `youtubei.googleapis.com` để buộc đi qua TCP/MITM.
- **Bản 1.2:** `youtube.response.js` thêm field protobuf `playabilityStatus.playableInBackground = true` (bên cạnh `backgroundPlayerRender`) giống cách các script YouTube mới đang làm để mở khóa phát trong nền.

> Sau khi cập nhật, **xóa module YouTube cũ** rồi thêm lại bằng link trên để nhận đủ 3 script entry mới.

## Module hay Config?

**Chỉ cần module.** Config trong đoạn bạn gửi thực chất là một profile đầy đủ chứa nội dung module (Rule, Map Local, Script, MITM) cộng thêm `update-url` và CA `.p12`. Nếu import nguyên bản Config đó, bạn có nguy cơ ghi đè cấu hình/nodes hiện tại và mang theo một CA không cần thiết.

Module của repo này:

- chỉ chứa Rule, Script, MITM;
- không chứa CA, không có `update-url`;
- dùng `%APPEND%` cho hostname MITM;
- chạy chồng lên config hiện tại của bạn;
- phần response không gọi mạng ngoài; request `initplayback` gọi worker của Maasea.

## Cài đặt

> Nếu đang cài module YouTube/NMS cũ, hãy tắt hoặc xoá trước để tránh trùng Rule/Script/MITM.

1. Thêm module bằng raw link ở trên và bật nó.
2. Trong **Cấu hình → HTTPS Decryption**, bật giải mã HTTPS; tạo CA riêng nếu chưa có và cài + tin cậy nó trong iOS.
3. Chọn Global Routing = **Config**.
4. Tắt hẳn YouTube rồi mở lại.
5. Thử phát video rồi khóa màn hình. Nếu vẫn dừng: vào YouTube → **Cài đặt** → **Phát trong nền và tải xuống** → **Phát trong nền** → **Luôn bật**.
6. Nếu muốn cửa sổ nổi: **Cài đặt → Chung → Hình trong hình** → bật.

## Tham số

Mở module → **Edit Parameters**:

- `captionLang`: mã ngôn ngữ Google Translate (`vi`, `en`, ...) hoặc `off`.
- `blockUpload`, `blockImmersive`, `blockShorts`, `debug`: `true` / `false`.

## Giới hạn và ghi công

- Script là của **Maasea/sgmodule**, giấy phép **Apache-2.0**; xem `LICENSE` và `NOTICE.md`. Không thể biến code Apache-2.0 thành độc quyền riêng; bản này chỉ là self-host dưới tài khoản của bạn.
- `youtube.request.js` dùng worker `https://init-stream.maasea.workers.dev/` của Maasea (không tự host); nếu worker này ngừng hoạt động, UMP/initplayback có thể lỗi. Script request vẫn file trong repo; worker URL hard-code trong script.
- Bản trước chỉ có response script; nay đã thêm request script để bám sát module chính thức Maasea.
- Script cập nhật theo thời gian; bản này là snapshot 2026-07. Khi Maasea cập nhật, cần tự cập nhật file `scripts/youtube.response.js` và `scripts/youtube.request.js`.
