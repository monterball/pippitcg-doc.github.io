# Giải đấu — Lịch sử vòng loại

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL | `/admin/tournaments/:tournamentId/matches` |
| Route | `admin.tournaments.$tournamentId.matches.tsx` |
| Quyền | Kế thừa layout — `canManageTournament` |

## Mục đích

Xem **lịch sử trận vòng Thụy Sĩ** đã có kết quả (read-only).

## Quy trình BE

```
Không loader/action riêng.
Dùng useRouteLoaderData("routes/admin.tournaments.$tournamentId"):
  - swissMatchHistory từ parent loader
  - toSwissMatchCards(swiss completed, playerDeckMap)
```

## Quy trình FE

```
1. AdminTournamentTabs — tab active「Lịch sử vòng loại」
2. Nếu swissMatchHistory.length = 0:
   AdminCard thông báo chưa có trận
3. Ngược lại:
   LegacyTournamentSwissMatches — card từng trận:
     vòng, bàn, P1/P2, kết quả, link deck
```

Tab chỉ hiện trên nav khi `hasSwissMatches = true` (parent loader).

## Lib

- `app/lib/tournament-matches.ts` — `toSwissMatchCards`, `splitMatchesByPhase`
- `app/components/tournament/LegacyTournamentSwissMatches.tsx`

## Liên kết

Nhập kết quả trận pending: [13-tournament-operate.md](./13-tournament-operate.md)
