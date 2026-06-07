# D.O.A — Death or Alive (public)

[← Mục lục](../README.md)

## Dành cho ai

- **Khách và người chơi** — xem trận thách đấu 1v1 D.O.A: hai người chơi, deck snapshot, mức cược PPoints, kết quả.
- **Người chơi muốn tạo trận** — gửi yêu cầu tại `/profile/doa-challenges`, chờ BTC/quản trị duyệt; trang `/doa/:id` chỉ để **xem** trận đã tạo.

## Hướng dẫn sử dụng

### Xem trận D.O.A (`/doa/:challengeId`)

1. Tìm trận trên hub **Giải TCG** (thẻ loại D.O.A) hoặc mở link trực tiếp.
2. Header: tên trận, mùa giải, trạng thái (chờ, đang diễn ra, đã kết thúc), stake PPoints.
3. Hai cột **Người chơi 1 / 2** — avatar, username, link hồ sơ.
4. Bấm **Xem deck** bên mỗi người → `/doa/:id/players/:uid/deck` (read-only).
5. Nếu trận đã kết thúc — hiển thị người thắng và thay đổi PPoints (nếu có).

### Xem & in deck D.O.A

1. Trên trang deck người chơi — danh sách Pokémon / Trainer / Energy tại thời điểm trận.
2. **In** (`.../deck/print`) — bảng SET/SỐ giống deck giải thông thường.

### Gửi yêu cầu thách đấu (người chơi)

1. Đăng nhập → **Hồ sơ** → tab **Yêu cầu D.O.A** ([04-profile.md](./04-profile.md)).
2. Tìm đối thủ theo VPTC/username.
3. Gửi lời nhắn → chờ admin/BTC xử lý queue.
4. Khi được duyệt — trận xuất hiện công khai tại `/doa/:id` và có thể lên hub giải.

## Quy trình thao tác

1. **Người chơi A** gửi yêu cầu thách đấu đối thủ B.
2. **BTC/Admin** duyệt hoặc tạo challenge từ queue ([../admin/20-competition-doa.md](../admin/20-competition-doa.md)).
3. Trận hiển thị trên hub và `/doa/:id` — cộng đồng theo dõi.
4. Sau khi thi đấu — admin nhập/duyệt kết quả → PPoints cập nhật theo stake/bonus/tax đã cấu hình.
5. Người xem mở trang trận để xem deck và kết quả làm meta/reference.

## Lưu ý & câu hỏi thường gặp

**Tôi có tự tạo trận trên `/doa/:id` không?**  
Không — trang public chỉ xem. Tạo trận qua Profile → Yêu cầu D.O.A hoặc admin tạo trực tiếp.

**Stake PPoints là gì?**  
Số điểm đặt cược theo cấu hình giải (`doa_*` trong competition settings) — người thua mất/thắng theo quy tắc BTC.

**Trận chưa có kết quả?**  
Trạng thái chờ duyệt hoặc chưa thi — theo dõi lại sau khi BTC cập nhật.

**Deck khác deck trong builder?**  
Hiển thị **snapshot** tại thời điểm trận, không đồng bộ với deck đang sửa trong Profile.

**Tìm trận ở đâu ngoài link trực tiếp?**  
Hub `/tournaments-tcg` hoặc `/tournaments` — lọc thẻ kind D.O.A.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| URL | File | Auth |
|-----|------|------|
| `/doa/:challengeId` | `doa.$challengeId.tsx` | Public |
| `/doa/:cid/players/:uid/deck` | `doa....deck.tsx` | Public |
| `.../deck/print` | `doa....deck.print.tsx` | Public |
| `/api/doa/:cid/players/:uid/deck-preview` | API | Public JSON |

### Mục đích

Trang công khai xem trận **D.O.A 1v1**: 2 người, deck snapshot, kết quả, PPoints stake.

### Quy trình BE — Loader

```
getDoaChallengeDetail(challengeId):
- Challenge meta, season, stake, status
- Player 1 / Player 2 info
- Winner, ELO changes nếu đã kết thúc

loadDoaDeckSnapshot — deck mỗi bên tại thời điểm trận
Optional: Swiss-style match card nếu có cấu trúc trận
```

### Quy trình FE

```
Layout tương tự giải đấu:
- Header overview (LegacyTournamentOverview pattern)
- 2 cột player + deck link
- Kết quả / trạng thái chờ duyệt
- Link deck: /doa/:id/players/:uid/deck
```

### Luồng tạo trận (end-to-end)

```mermaid
sequenceDiagram
  participant P as Player A
  participant Prof as /profile/doa-challenges
  participant Adm as /admin/competition/doa
  participant Pub as /doa/:id

  P->>Prof: Gửi yêu cầu thách đấu
  Adm->>Adm: Duyệt / tạo challenge từ queue
  Adm->>Pub: Trận hiển thị công khai
  Adm->>Adm: approve result → ELO
```

| Bước | Trang | Doc |
|------|-------|-----|
| Gửi yêu cầu | `/profile/doa-challenges` | [04-profile.md](./04-profile.md) |
| Admin tạo/duyệt | `/admin/competition/doa` | [../admin/20-competition-doa.md](../admin/20-competition-doa.md) |
| Hub listing | `/tournaments-tcg` (kind=doa) | [08-tournaments-hub.md](./08-tournaments-hub.md) |

### Lib

- `app/lib/doa.server.ts`
- `app/lib/doa-routes.ts`
- `app/lib/doa-challenge-requests.server.ts`
- `app/lib/deck-view.server.ts`

### Config

Stake/bonus/tax: `competition_settings` keys `doa_*` — [../admin/18-competition-settings.md](../admin/18-competition-settings.md)

## Liên kết

- Gửi yêu cầu D.O.A: [04-profile.md](./04-profile.md)
- Hub giải: [08-tournaments-hub.md](./08-tournaments-hub.md)
- Admin D.O.A: [../admin/20-competition-doa.md](../admin/20-competition-doa.md)
