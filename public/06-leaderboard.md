# Bảng xếp hạng PPoints

[← Mục lục](../README.md)

## URL & file

| URL | File | Auth |
|-----|------|------|
| `/leaderboard` | `leaderboard.tsx` | Redirect → `/leaderboard/tcg` |
| `/leaderboard/:type` | `leaderboard.$type.tsx` | Public |

**Types:** `tcg` (luôn có); `vcg`, `pocket` nếu `VCG_POCKET_ENABLED`.

## Mục đích

Top 100 người chơi theo PPoints (`users.current_elo`), kèm stats trận/giải.

## Quy trình BE — Loader

```
Validate type ∈ {tcg, vcg, pocket}

Complex query:
- JOIN users, rank_levels, match stats
- Filter theo format giải (tcg/vcg/pocket) qua tournament.format
- COUNT registrations
ORDER BY current_elo DESC LIMIT 100
```

## Quy trình FE

```
LegacyPageBanner — tiêu đề theo type
LegacyLeaderboardBoard:
- Hạng, avatar, username → /players/:username
- Rank badge, PPoints, W-L-D, giải đã chơi
Tab/link chuyển tcg / vcg / pocket
```

## Lib

- `app/routes/config/leaderboard-ui.ts`
- `app/config/product-lines.ts` — `VCG_POCKET_ENABLED`
- `app/components/legacy-marketing/LegacyLeaderboardBoard.tsx`

## Liên kết admin

- Cấu hình rank: [../admin/07-rank-ppoints.md](../admin/07-rank-ppoints.md)
- Cộng PPoints sau giải: [../admin/13-tournament-operate.md](../admin/13-tournament-operate.md) (`finish`)
