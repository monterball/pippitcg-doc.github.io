# Catalog — Thẻ bài

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| List | `/admin/catalog/cards` → `admin.catalog.cards._index.tsx` |
| Edit | `/admin/catalog/cards/:cardCode` → `admin.catalog.cards.$cardCode.tsx` |
| Quyền | `requireAdmin` |

## Mục đích

CRUD thẻ `tcg_cards`: tên, set, regulation mark, legalities, ảnh, active/inactive.

## Quy trình BE

### Loader — list

```
listCatalogCardsPage(DB, { q, set_id, page, limit })
→ paginated SELECT tcg_cards JOIN card_sets
+ list sets cho filter dropdown
```

### Action — tạo nhanh (index)

```
POST quick create: card_code, name, set_id, ...
→ createTcgCard → INSERT tcg_cards
```

### Loader — edit

```
getCatalogCardByCode(cardCode) + list sets
```

### Action — edit

| Intent | BE |
|--------|-----|
| update | UPDATE tcg_cards (name, type, stage, hp, legalities_json, regulation_mark, is_active, image_url, …) |
| `delete` | DELETE FROM tcg_cards WHERE card_code = ? |

## Quy trình FE

```
1. Ô tìm kiếm + filter set + phân trang (AdminPagination)
2. Bảng: mã thẻ, tên, set, trạng thái active
3. Form tạo nhanh hoặc link sang trang chi tiết
4. Trang edit: form đầy đủ field + toggle is_active
5. AdminCatalogThumb hiển thị ảnh thẻ
```

## Lib

- `app/lib/catalog-admin.server.ts`
- `app/lib/cards.server.ts`
- `app/lib/card.types.ts`
