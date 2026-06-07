# Catalog — Sets

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — quản lý **booster set** (mã set, tên, era, mã PTCGO, tổng số thẻ in…) phục vụ deck builder và catalog.

## Hướng dẫn sử dụng

1. Vào `/admin/catalog/sets`.
2. **Tạo set mới** ở form bên trái:
   - Nhập **Tên set**, **Mã set** (code), chọn **Era**.
   - Điền thêm mã PTCGO, tổng số thẻ in, URL ảnh nếu có.
   - Bấm **Tạo**.
3. **Xem danh sách** ở bảng bên phải — cột mã, tên, era, link chi tiết.
4. **Sửa set**: bấm vào set → chỉnh thông tin → **Lưu**. Xem preview thumbnail ảnh set nếu đã có URL.
5. **Xóa set**: trên trang sửa → **Xóa** (xác nhận) — lưu ý set đang có thẻ sẽ không xóa được.

## Quy trình thao tác

1. Đảm bảo **Era** đã tồn tại ([02-catalog-eras.md](./02-catalog-eras.md)).
2. Tạo set thủ công cho bộ mới phát hành, hoặc import hàng loạt qua [Import](./05-catalog-import.md).
3. Sau khi có set, thêm/sửa **Thẻ bài** trong set đó ([04-catalog-cards.md](./04-catalog-cards.md)).
4. Kiểm tra mã set khớp với file import JSON (nếu dùng import).

## Lưu ý & câu hỏi thường gặp

**Mã set khác mã PTCGO — dùng cái nào?**  
**Code** là khóa nội bộ catalog; **ptcgo_code** là mã tương thích Pokémon TCG Live/PTCGO khi cần.

**Import set rồi còn sửa tay không?**  
Có — import UPSERT, có thể chỉnh tên/ảnh sau trên trang edit.

**Người chơi không tìm thấy thẻ của set mới?**  
Kiểm tra đã import/thêm **cards** cho set và thẻ đang **active**.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| List | `/admin/catalog/sets` → `admin.catalog.sets._index.tsx` |
| Edit | `/admin/catalog/sets/:setId` → `admin.catalog.sets.$setId.tsx` |
| Quyền | `requireAdmin` |

### Mục đích

Quản lý **booster set** (mã set, tên, era, mã PTCGO, tổng số thẻ, …).

### Quy trình BE

#### Loader

```
- listCardEras + listCardSets (join era)
- Edit: getCardSet(setId) + danh sách eras cho dropdown
```

#### Action — tạo

```
POST: name, code, era_id, ptcgo_code, printed_total, ...
→ createCardSet → INSERT card_sets
```

#### Action — sửa / xóa

| Intent | BE |
|--------|-----|
| update | `updateCardSet` → UPDATE card_sets |
| `delete` | `deleteCardSet` → DELETE card_sets |

### Quy trình FE

```
1. Form tạo set + chọn era
2. Bảng sets: mã, tên, era, link chi tiết
3. Trang edit: thumbnail preview (AdminCatalogThumb/Preview)
4. Upload/paste URL ảnh set nếu có field image
```

### Lib

- `app/lib/catalog-admin.server.ts`
- `app/lib/cards.server.ts`

## Liên kết

- [02-catalog-eras.md](./02-catalog-eras.md) — Kỷ nguyên
- [04-catalog-cards.md](./04-catalog-cards.md) — Thẻ trong set
- [05-catalog-import.md](./05-catalog-import.md) — Import sets/cards
