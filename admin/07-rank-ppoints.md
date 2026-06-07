# Rank PPoints

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| List | `/admin/rank-levels` → `admin.rank-levels._index.tsx` |
| Edit | `/admin/rank-levels/:levelId` → `admin.rank-levels.$levelId.tsx` |
| Quyền | `requireAdmin` |

## Mục đích

Cấu hình **bậc rank** theo ngưỡng PPoints (ELO) và thao tác reset rank theo mùa.

## Quy trình BE

### Loader

```
listRankLevels → SELECT rank_levels + COUNT users mỗi level
getRankLevel(levelId) — trang edit
```

### Action — index

| Intent | BE |
|--------|-----|
| (default) create | `createRankLevel` → INSERT rank_levels (name, min_elo, max_elo, …) |
| `season_reset` | `applySeasonRankReset` — giảm rank + PPoints toàn player theo quy tắc mùa |

### Action — edit

| Intent | BE |
|--------|-----|
| update | `updateRankLevel` + `resyncAllUserRanks` |
| `delete` | `deleteRankLevel` (nếu không còn user gắn) |
| `resync` | Chỉ `resyncAllUserRanks` |

## Quy trình FE

```
1. Form tạo rank mới (tên, min/max PPoints)
2. Bảng ranks + số user mỗi bậc
3. Trang edit: sửa ngưỡng, nút resync, xóa
4. Nút「Reset mùa」— useConfirmSubmit cảnh báo
5. formatRankRange hiển thị khoảng điểm
```

## Lib

- `app/lib/rank.server.ts`
- `app/lib/rank.utils.ts`
