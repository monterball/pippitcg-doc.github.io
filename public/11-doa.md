# D.O.A — Death or Alive (public)

[← Mục lục](../README.md)

## URL & file

| URL | File | Auth |
|-----|------|------|
| `/doa/:challengeId` | `doa.$challengeId.tsx` | Public |
| `/doa/:cid/players/:uid/deck` | `doa....deck.tsx` | Public |
| `.../deck/print` | `doa....deck.print.tsx` | Public |
| `/api/doa/:cid/players/:uid/deck-preview` | API | Public JSON |

## Mục đích

Trang công khai xem trận **D.O.A 1v1**: 2 người, deck snapshot, kết quả, PPoints stake.

## Quy trình BE — Loader

```
getDoaChallengeDetail(challengeId):
- Challenge meta, season, stake, status
- Player 1 / Player 2 info
- Winner, ELO changes nếu đã kết thúc

loadDoaDeckSnapshot — deck mỗi bên tại thời điểm trận
Optional: Swiss-style match card nếu có cấu trúc trận
```

## Quy trình FE

```
Layout tương tự giải đấu:
- Header overview (LegacyTournamentOverview pattern)
- 2 cột player + deck link
- Kết quả / trạng thái chờ duyệt
- Link deck: /doa/:id/players/:uid/deck
```

## Luồng tạo trận (end-to-end)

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

## Lib

- `app/lib/doa.server.ts`
- `app/lib/doa-routes.ts`
- `app/lib/doa-challenge-requests.server.ts`
- `app/lib/deck-view.server.ts`

## Config

Stake/bonus/tax: `competition_settings` keys `doa_*` — [../admin/18-competition-settings.md](../admin/18-competition-settings.md)
