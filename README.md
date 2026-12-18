# YouTube Premium cho Shadowrocket

Bản self-host module YouTube Premium, toàn bộ script nằm trong repo này. Không phụ thuộc `update-url` của NightmarketServer (link cũ đã 404) và **không dùng Cloudflare Worker bên ngoài** — phần giải mã luồng UMP (`initplayback`) được xử lý ngay trên máy.

## Module

```
https://raw.githubusercontent.com/tdzinz/YouTube-Premium-Shadowrocket/refs/heads/main/YouTubePremium.module
```

Cài trực tiếp:

```
shadowrocket://install?module=https://raw.githubusercontent.com/tdzinz/YouTube-Premium-Shadowrocket/refs/heads/main/YouTubePremium.module
```

## Có gì mới ở v2.0 (2026-12-19)

- **Sửa lỗi phát nền khi tắt màn hình:** chuyển sang bộ script của [Siu-Leung/surge-youtube-enhance](https://github.com/Siu-Leung/surge-youtube-enhance) (fork từ Maasea/sgmodule). Bộ script này xử lý được luồng **UMP/onesie `initplayback`** — luồng mã hoá mà YouTube dùng để gửi response player thật và trước đây lọt qua script response-only:
  - request script: chặn `player/ad_break`, xử lý `log_event`, thương lượng khoá cho `initplayback`, Auto HD cho `videoplayback`;
  - response script: lấy khoá `clientKey`/`encryptKey` từ response `config`/`log_event`, **giải mã AES-128-CTR + kiểm tra HMAC-SHA256 → sửa response → mã hoá và ký lại** ngay trên máy;
  - response `player`/`get_watch`/`next`/`browse`/... cũng như phần player nằm trong gói UMP đều được bật `pictureInPictureAbility.active = true` và `backgroundPlayerRender.backgroundAbility.active = true` → phát nền/PiP hoạt động như Premium.
- Thêm **4x speed**, **Jump Ahead** (bỏ qua đoạn quảng cáo/video), **Auto HD**, ẩn **Playables** và gợi ý livestream dọc.
- **Không cần worker:** khoá `clientKey`/`encryptKey` được lấy từ response `config`/`log_event` và lưu trong `$persistentStore` của Shadowrocket; nếu khoá chưa khớp, script trả gói rỗng để app quay về luồng `/player` thường (đã được script sửa PiP/background).
- **Bỏ `captionLang` (dịch phụ đề), `blockImmersive` và `debug`:** bộ script mới không hỗ trợ các tham số này. Nếu bạn cần dịch phụ đề, có thể quay lại bản cũ trong lịch sử git của repo (nhưng bản cũ không xử lý được UMP nên phát nền sẽ kém ổn định hơn).

## Module hay Config?

**Chỉ cần module.** Config trong đoạn cũ thực chất là một profile đầy đủ (Rule, Map Local, Script, MITM) cộng thêm `update-url` và CA `.p12`. Import nguyên bản Config đó có thể ghi đè cấu hình/nodes hiện tại và mang theo CA không cần thiết.

Module của repo này chỉ chứa Rule, Map Local, Script, MITM; không chứa CA, không có `update-url`; dùng `%APPEND%` cho hostname MITM; chạy chồng lên config hiện tại của bạn.

## Thành phần trong module

- `[Rule]`: chặn QUIC (`UDP`) cho `googlevideo.com` và `youtubei.googleapis.com` để traffic đi qua TCP và được MITM xử lý.
- `[Map Local]`: trả rỗng `200` cho `initplayback...+&oad` (chặn luồng quảng cáo OAD).
- `[Script]`:
  - `youtube.ad-break`, `youtube.log-event`, `youtube.init`, `youtube.auto-hd` → `scripts/youtube.request.js` (request script);
  - `youtube.response` → `scripts/youtube.response.js` (response của Innertube: `browse`, `next`, `player`, `search`, `resolve_url`, `reel_watch_sequence`, `guide`, `get_setting`, `get_watch`, `log_event`, `config`);
  - `youtube.ump` → `scripts/youtube.response.js` (response UMP `initplayback`).
- `[MITM]`: `%APPEND% *.googlevideo.com, youtubei.googleapis.com`.

## Cài đặt / nâng cấp

> Nếu đang cài bản cũ (YouTube Premium v1.x, NMS hoặc Maasea gốc), hãy **tắt hoặc xoá** trước để tránh trùng Rule/Script/MITM.

1. Xoá module cũ (nếu có), thêm module bằng raw link ở trên và bật nó. Nếu Shadowrocket đã cache module cũ, xoá rồi thêm lại; script có `?v=2.0` để tránh cache script.
2. Trong **Cấu hình → HTTPS Decryption**: bật giải mã HTTPS; tạo CA riêng nếu chưa có và cài + tin cậy CA trong iOS (Cài đặt → Cài đặt chung → Giới thiệu → Chứng chỉ tin cậy).
3. Chọn Global Routing = **Config**.
4. **Tắt hẳn YouTube** (vuốt khỏi đa nhiệm) rồi mở lại.
5. Mở một video **chưa từng xem/cache** (video mới sẽ buộc app thương lượng lại phiên bản phát và lấy khoá `config`/`log_event`). Nếu vẫn chưa ăn: xoá video khỏi lịch sử xem gần đây hoặc đăng xuất/đăng nhập lại, sau đó thử lại.

## Cách kiểm tra phát nền

1. Trong YouTube: **Cài đặt → Phát nền** (mục do script chèn vào) — kiểm tra đã bật. Mục này chỉ xuất hiện sau khi module + MITM hoạt động.
2. Mở video, phát bình thường vài giây, rồi khoá màn hình. Âm thanh phải tiếp tục phát.
3. Nếu khoá màn hình vẫn dừng: thử vuốt Control Center và bấm Play; nếu vẫn không được, xoá app YouTube khỏi đa nhiệm hoàn toàn rồi mở lại video mới để app lấy lại cấu hình.

## Tham số

Mở module → **Edit Parameters**:

- `blockUpload` (`true`/`false`): ẩn nút Upload.
- `blockShorts` (`true`/`false`): ẩn Shorts.
- `blockGames` (`true`/`false`): ẩn tab Playables (mặc định `true`).
- `blockVerticalLive` (`true`/`false`): ẩn gợi ý livestream dọc.
- `jumpAhead` (`true`/`false`): mở khoá Jump Ahead.
- `autoHd` (`true`/`false`): ép chất lượng video cao nhất (mặc định `true`).

> Các giá trị phải là `true`/`false` (không có dấu ngoặc kép). Nếu Shadowrocket không thay thế placeholder `{{{...}}}`, script tự dùng giá trị mặc định an toàn.

## Kích thước cửa sổ PiP

Kích thước cửa sổ PiP do **iOS và app YouTube quyết định**, script không thay đổi được. Bạn có thể **chụm 2 ngón tay trên cửa sổ PiP để thu nhỏ/phóng to**; ngoài ra không có tham số script nào chỉnh được kích thước này.

## Giới hạn và ghi công

- Script lấy từ **Siu-Leung/surge-youtube-enhance** (commit `9f0689d415b7da88d1e10e673fa6ad74e5d7c03c`), fork từ **gholts/surge** và **Maasea/sgmodule**, giấy phép **Apache-2.0**; xem `LICENSE` và `NOTICE.md`. Các thành phần đi kèm **fflate**, **@noble/ciphers**, **@noble/hashes** dùng giấy phép **MIT** (giữ nguyên thông báo trong file script).
- Script trong repo **không gọi mạng ngoài** (không worker, không `$httpClient`/`fetch`); mọi thứ chạy cục bộ bằng `$request`, `$response`, `$persistentStore`, `$done`.
- UMP là định dạng riêng của YouTube; nếu YouTube đổi cấu trúc gói, phần UMP có thể ngừng hoạt động (script sẽ tự trả gói rỗng để app quay về `/player`). Khi đó cần cập nhật `scripts/youtube.request.js` và `scripts/youtube.response.js` từ upstream.
- Nếu gặp lỗi phát/tải video sau khi bật module, thử tạm tắt `autoHd` trước (đây là tính năng can thiệp sâu nhất vào `/videoplayback`).
