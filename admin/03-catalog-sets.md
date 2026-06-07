# Catalog — Sets

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| List | `/admin/catalog/sets` → `admin.catalog.sets._index.tsx` |
| Edit | `/admin/catalog/sets/:setId` → `admin.catalog.sets.$setId.tsx` |
| Quyền | `requireAdmin` |

## Mục đích

Quản lý **booster set** (mã set, tên, era, mã PTCGO, tổng số thẻ, …).

## Quy trình BE

### Loader

```
- listCardEras + listCardSets (join era)
- Edit: getCardSet(setId) + danh sách eras cho dropdown
```

### Action — tạo

```
POST: name, code, era_id, ptcgo_code, printed_total, ...
→ createCardSet → INSERT card_sets
```

### Action — sửa / xóa

| Intent | BE |
|--------|-----|
| update | `updateCardSet` → UPDATE card_sets |
| `delete` | `deleteCardSet` → DELETE card_sets |

## Quy trình FE

```
1. Form tạo set + chọn era
2. Bảng sets: mã, tên, era, link chi tiết
3. Trang edit: thumbnail preview (AdminCatalogThumb/Preview)
4. Upload/paste URL ảnh set nếu có field image
```

## Lib

- `app/lib/catalog-admin.server.ts`
- `app/lib/cards.server.ts`
