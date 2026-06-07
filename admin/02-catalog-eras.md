# Catalog — Eras

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| List | `/admin/catalog/eras` → `admin.catalog.eras._index.tsx` |
| Edit | `/admin/catalog/eras/:eraId` → `admin.catalog.eras.$eraId.tsx` |
| Quyền | `requireAdmin` |

## Mục đích

Quản lý **kỷ nguyên** (era) Pokémon TCG trong catalog — nhóm các set theo thời kỳ.

## Quy trình BE

### Loader — danh sách

```
listCardEras(DB) → SELECT card_eras ORDER BY ...
```

### Action — tạo (index)

```
POST form: name, image_url
→ createCardEra → INSERT card_eras
→ redirect hoặc revalidate list
```

### Loader — sửa

```
getCardEra(DB, eraId) → SELECT * FROM card_eras WHERE id = ?
```

### Action — sửa / xóa

| Intent | BE |
|--------|-----|
| (default) update | `updateCardEra` → UPDATE card_eras |
| `delete` | `deleteCardEra` → DELETE card_eras (nếu không bị FK chặn) |

## Quy trình FE

```
1. Split layout: form tạo bên trái, bảng eras bên phải
2. Bảng: tên, link Sửa → /admin/catalog/eras/:id
3. Trang edit: form name + image_url, nút Lưu / Xóa (confirm)
4. AdminUi: AdminTable, AdminField, AdminInput
```

## Lib

- `app/lib/catalog-admin.server.ts`
- `app/lib/cards.server.ts`
