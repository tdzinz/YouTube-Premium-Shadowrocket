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

## Module hay Config?

**Chỉ cần module.** Config trong đoạn bạn gửi thực chất là một profile đầy đủ chứa đúng nội dung của module (Rule, Map Local, Script, MITM) cộng thêm `update-url` và CA `.p12`. Nếu import nguyên bản Config đó, bạn có nguy cơ ghi đè cấu hình/nodes hiện tại và mang theo một CA không cần thiết.

Module của repo này:

- chỉ chứa Rule, Map Local, Script, MITM;
- không chứa CA, không có `update-url`;
- dùng `%APPEND%` cho hostname MITM;
- chạy chồng lên config hiện tại của bạn.

## Phân tích bản gốc

- `[Rule]`: chặn QUIC (`UDP`) cho `googlevideo.com` và `youtubei.googleapis.com` để traffic đi qua TCP và bị MITM xử lý.
- `[Map Local]`: trả rỗng `200` cho `initplayback...+&oad`, chặn luồng quảng cáo.
- `[Script]`: `youtube.response.js` sửa response protobuf của Innertube (browse/next/player/search/...), dùng các tham số `captionLang`, `blockUpload`, `blockImmersive`, `blockShorts`, `debug`.
- `[MITM]`: hostname `*.googlevideo.com`, `youtubei.googleapis.com`.
- `[General] update-url` trỏ tới `NightmarketServer/Youtube-Premium` — hiện **404**, không dùng được nữa.
- Bản gốc có tham số `歌词翻译语言` (lyricLang), nhưng script Maasea hiện tại **không đọc** tham số này; mình đã bỏ khỏi module.
- Bản gốc chứa `ca-p12` và `ca-passphrase`. **Đó là private key của CA** (mở được bằng mật khẩu `Shadowrocket`). Không được đưa lên repo công khai hay chia sẻ cho người khác. Module mới không chứa CA; bạn hãy dùng CA do chính Shadowrocket trên máy bạn tạo và tin cậy.

## Cài đặt

> Nếu đang cài module YouTube/NMS cũ, hãy tắt hoặc xoá trước để tránh trùng Rule/Script/MITM.

1. Thêm module bằng raw link ở trên và bật nó.
2. Trong **Cấu hình → HTTPS Decryption**, bật giải mã HTTPS; tạo CA riêng nếu chưa có và cài + tin cậy nó trong iOS.
3. Chọn Global Routing = **Config**.
4. Tắt hẳn YouTube rồi mở lại.

## Tham số

Mở module → **Edit Parameters**:

- `captionLang`: mã ngôn ngữ Google Translate (`vi`, `en`, ...) hoặc `off`.
- `blockUpload`, `blockImmersive`, `blockShorts`, `debug`: `true` / `false`.

## Giới hạn và ghi công

- Script là của **Maasea/sgmodule**, giấy phép **Apache-2.0**; xem `LICENSE` và `NOTICE.md`. Không thể biến code Apache-2.0 thành độc quyền riêng; bản này chỉ là self-host dưới tài khoản của bạn.
- Bản NMS bạn đang dùng chỉ có script response. Module chính thức của Maasea còn có hai request script (`youtube.request.js`): `initplayback` (dùng Cloudflare Worker `init-stream.maasea.workers.dev`) và `log_event`. Mình không đưa hai script này vào để tránh phụ thuộc worker bên ngoài; nếu muốn đầy đủ tính năng, cần thêm chúng và tự host worker.
- Script cập nhật theo thời gian; bản này là snapshot 2026-07-19. Khi Maasea cập nhật, bạn phải tự cập nhật file `scripts/youtube.response.js`.
- Script trong repo không có lệnh gọi mạng ngoài ở phần response (đã kiểm tra), nhưng request script của bản đầy đủ thì có worker nêu trên.
