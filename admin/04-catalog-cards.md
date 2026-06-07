# Catalog — Thẻ bài

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — quản lý từng lá bài trong catalog (`tcg_cards`): tên, set, regulation mark, legalities, ảnh, bật/tắt hiển thị.

## Hướng dẫn sử dụng

1. Vào `/admin/catalog/cards`.
2. **Tìm thẻ**: gõ tên/mã vào ô tìm kiếm; lọc theo **Set**; dùng phân trang nếu danh sách dài.
3. **Tạo nhanh**: điền mã thẻ, tên, chọn set ở form trên trang list → **Tạo**.
4. **Sửa chi tiết**: bấm vào thẻ (hoặc mã thẻ) → mở `/admin/catalog/cards/:cardCode`.
5. Trên trang sửa: chỉnh tên, loại, stage, HP, regulation mark, legalities, URL ảnh, toggle **Active/Inactive** → **Lưu**.
6. **Ẩn thẻ** khỏi deck builder: tắt **is_active** thay vì xóa (giữ lịch sử deck cũ).
7. **Xóa thẻ**: nút Xóa trên trang edit — chỉ khi chắc chắn không còn deck tham chiếu.

## Quy trình thao tác

1. Set đã có trong catalog ([03-catalog-sets.md](./03-catalog-sets.md)).
2. Import hàng loạt qua [Import](./05-catalog-import.md) cho set mới; sửa tay các thẻ lỗi/thiếu ảnh.
3. Sau ban list chính thức: cập nhật **regulation mark** và **legalities** cho đúng format giải.
4. Tắt **inactive** các bản in không còn legal thay vì xóa hẳn.

## Lưu ý & câu hỏi thường gặp

**Thẻ inactive còn trong deck cũ không?**  
Có — deck đã lưu vẫn giữ JSON; inactive chỉ ẩn khi **tìm/thêm thẻ mới**.

**Mã thẻ (card_code) có đổi được không?**  
Mã là khóa chính — đổi = tạo thẻ mới và xóa cũ; tránh nếu đã có nhiều deck dùng.

**Ảnh thẻ không hiện?**  
Kiểm tra **image_url** hợp lệ; preview dùng `AdminCatalogThumb`.

**Import xong thiếu vài lá?**  
Tìm theo set + sửa tay hoặc import lại file JSON của set đó.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| List | `/admin/catalog/cards` → `admin.catalog.cards._index.tsx` |
| Edit | `/admin/catalog/cards/:cardCode` → `admin.catalog.cards.$cardCode.tsx` |
| Quyền | `requireAdmin` |

### Mục đích

CRUD thẻ `tcg_cards`: tên, set, regulation mark, legalities, ảnh, active/inactive.

### Quy trình BE

#### Loader — list

```
listCatalogCardsPage(DB, { q, set_id, page, limit })
→ paginated SELECT tcg_cards JOIN card_sets
+ list sets cho filter dropdown
```

#### Action — tạo nhanh (index)

```
POST quick create: card_code, name, set_id, ...
→ createTcgCard → INSERT tcg_cards
```

#### Loader — edit

```
getCatalogCardByCode(cardCode) + list sets
```

#### Action — edit

| Intent | BE |
|--------|-----|
| update | UPDATE tcg_cards (name, type, stage, hp, legalities_json, regulation_mark, is_active, image_url, …) |
| `delete` | DELETE FROM tcg_cards WHERE card_code = ? |

### Quy trình FE

```
1. Ô tìm kiếm + filter set + phân trang (AdminPagination)
2. Bảng: mã thẻ, tên, set, trạng thái active
3. Form tạo nhanh hoặc link sang trang chi tiết
4. Trang edit: form đầy đủ field + toggle is_active
5. AdminCatalogThumb hiển thị ảnh thẻ
```

### Lib

- `app/lib/catalog-admin.server.ts`
- `app/lib/cards.server.ts`
- `app/lib/card.types.ts`

## Liên kết

- [03-catalog-sets.md](./03-catalog-sets.md) — Set chứa thẻ
- [05-catalog-import.md](./05-catalog-import.md) — Import cards hàng loạt
