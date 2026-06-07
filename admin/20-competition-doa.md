# D.O.A (Death or Alive)

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL | `/admin/competition/doa` |
| Route | `admin.competition.doa.tsx` |
| API phụ | `GET /api/admin/doa/player-decks?vptc_id=` → `api.admin.doa.player-decks.tsx` |
| Quyền | `requireOrganizerOrAdmin` + **`isAdmin`** |

## Mục đích

Quản lý thử thách **D.O.A 1v1**: tạo trận, duyệt kết quả, xử lý hàng đợi yêu cầu từ profile, cấu hình hiển thị hub.

## Quy trình BE

### Loader

```
listDoaChallengesAdmin
listSeasons
listPendingDoaChallengeRequestsAdmin
Optional: ?from_request= — prefill form tạo từ request
```

### Action intents

| Intent | BE |
|--------|-----|
| `create` | `createDoaChallenge` — INSERT doa_challenges + participants; optional `markDoaChallengeRequestConverted` |
| `reject_request` | `rejectDoaChallengeRequest` |
| `approve` | `approveDoaResult` — cập nhật winner, ELO, achievements |
| `delete` | `deleteDoaChallenge` — hoàn tác nếu đã approved |

### API player-decks

```
requireAdmin
→ listUserDecksByVptcId(vptc_id)
→ JSON decks cho form chọn deck 2 bên
```

## Quy trình FE

```
1. Section hàng đợi yêu cầu D.O.A (profile gửi)
   - Duyệt → prefill form create
   - Từ chối → reject_request
2. Form tạo challenge:
   - VPTC ID 2 bên, chọn deck (PlayerDeckLoader fetch API)
   - RichTextEditor mô tả, season, stake
3. Bảng challenges: trạng thái, nút approve result / delete
4. Link trang public /doa/:challengeId
```

## Quy trình public (tham chiếu)

| Bước | Trang | Role |
|------|-------|------|
| Gửi yêu cầu | `/profile/doa-challenges` | Player |
| Xem trận | `/doa/:challengeId` | Public |
| Hub listing | `/tournaments-tcg` (DOA rows) | Public |

## Lib

- `app/lib/doa.server.ts`
- `app/lib/doa-challenge-requests.server.ts`
- `app/lib/doa-routes.ts`

## Migration liên quan

- `0021_doa_challenge_display.sql`
- `0023_doa_challenge_requests.sql`

## Config

Điểm/stake D.O.A: [18-competition-settings.md](./18-competition-settings.md)
