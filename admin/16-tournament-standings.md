# Giải đấu — Bảng điểm

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL | `/admin/tournaments/:tournamentId/standings` |
| Route | `admin.tournaments.$tournamentId.standings.tsx` |
| Quyền | Kế thừa layout — `canManageTournament` |

## Mục đích

Xem **bảng xếp hạng Swiss** (rank, điểm, OPW%, GW%, …) — read-only.

## Quy trình BE

```
Parent loader:
  SELECT tournament_standings JOIN users
  ORDER BY rank
→ standings[]

hasStandings = có row HOẶC giải ongoing/finished
```

Cập nhật bảng điểm xảy ra ở layout action `report` → `recomputeStandings`.

## Quy trình FE

```
1. AdminTournamentTabs — tab「Bảng điểm」
2. Bảng AdminTable: hạng, tên, điểm, streak, OPW%, GW%
3. Tab hiện khi hasStandings
```

## Lib

- `app/lib/standings.server.ts` — `recomputeStandings`
- `app/lib/swiss.server.ts` — logic pairing liên quan

## Liên kết

Nhập kết quả → cập nhật standings: [13-tournament-operate.md](./13-tournament-operate.md)
