# Mùa giải (Seasons)

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL | `/admin/competition/seasons` |
| Route | `admin.competition.seasons.tsx` |
| Quyền | `requireOrganizerOrAdmin` + **`isAdmin`** → 403 nếu organizer |

## Mục đích

Tạo **mùa giải** (season), gắn giải Master, snapshot top PPoints cuối mùa.

## Quy trình BE

### Loader

```
listSeasons → SELECT seasons ORDER BY starts_at DESC
```

### Action

| Intent | BE |
|--------|-----|
| `create` | INSERT seasons (name, starts_at, ends_at, …) |
| `snapshot` | `snapshotSeasonTopElo` — lưu top 10 PPoints vào bảng snapshot mùa |

## Quy trình FE

```
1. Form tạo mùa: tên, ngày bắt đầu/kết thúc
2. Bảng các mùa đã tạo
3. Nút snapshot top PPoints (confirm)
4. Dropdown mùa dùng khi tạo giải Master — [12-tournaments-list.md](./12-tournaments-list.md)
```

## Lib

- `app/lib/season.server.ts` — `listSeasons`, `snapshotSeasonTopElo`, `applyPenaltyElo`

## Liên kết

- Reset rank theo mùa: [07-rank-ppoints.md](./07-rank-ppoints.md) (`season_reset`)
