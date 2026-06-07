# Hub giải đấu

[← Mục lục](../README.md)

## URL & file

| URL | File | Nguồn dữ liệu |
|-----|------|----------------|
| `/tournaments` | `tournaments._index.tsx` | `getHubEventsList(db, "all")` |
| `/tournaments-tcg` | `tournaments-tcg.tsx` | `getHubEventsList(db, "tcg")` + filter client |
| `/tournaments-vcg` | `tournaments-vcg.tsx` | `"vcg"` *(gate product)* |
| `/tournaments-pocket` | `tournaments-pocket.tsx` | `"pocket"` *(gate product)* |

## Mục đích

Danh sách giải Pokémon TCG (+ D.O.A trên hub TCG/all), lọc tier/mùa/trạng thái.

## Quy trình BE

```
getHubEventsList:
1. Query tournaments (filter format theo hub)
2. Merge doa challenges (hub tcg/all) từ listDoaForHub
3. Mỗi row: kind (tournament|doa), href, metadata hiển thị

tournaments._index thêm:
- listSeasons — filter ?season=
- ?tier= gym_challenge | u_league | master | community
```

## Quy trình FE

```
LegacyTournamentHubShell — banner, breadcrumb
LegacyTournamentGrid:
- Thumbnail theo event_tier / kind
- Link href → /tournaments/:id hoặc /doa/:id
- Status, ngày, số người tham gia

tournaments-tcg: thêm search q, sort, filter status/tier (client)
```

## Lib

- `app/lib/tournaments-hub.server.ts`
- `app/lib/doa.server.ts` — hub rows
- `app/lib/tournament-display.ts` — labels
- `app/lib/tournament-thumbnail.ts`
- `app/config/product-lines.ts`

## Liên kết

- Chi tiết giải: [09-tournament-detail.md](./09-tournament-detail.md)
- Admin tạo giải: [../admin/12-tournaments-list.md](../admin/12-tournaments-list.md)
