# Catalog — Eras

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — dùng để quản lý **kỷ nguyên (era)** trong catalog thẻ bài, là cấp nhóm cao nhất trước khi gắn set.

## Hướng dẫn sử dụng

1. Vào `/admin` → sidebar **Catalog** → **Eras** (hoặc mở trực tiếp `/admin/catalog/eras`).
2. **Tạo era mới**: điền **Tên kỷ nguyên** và **URL ảnh** (nếu có) ở form bên trái → bấm **Tạo**.
3. **Xem danh sách**: bảng bên phải liệt kê các era đã có, kèm link **Sửa**.
4. **Sửa era**: bấm **Sửa** → chỉnh tên/ảnh → **Lưu**.
5. **Xóa era**: trên trang sửa, bấm **Xóa** và xác nhận — chỉ xóa được khi không còn set gắn vào era đó.

## Quy trình thao tác

1. Lập kế hoạch cấu trúc catalog: mỗi era đại diện một giai đoạn phát hành (ví dụ: Scarlet & Violet, Sword & Shield…).
2. Tạo era trước khi thêm **Sets** — set bắt buộc chọn era khi tạo.
3. Cập nhật ảnh era nếu cần hiển thị đẹp trên trang deck builder / catalog public.
4. Không xóa era đang có set — xóa hoặc chuyển set sang era khác trước.

## Lưu ý & câu hỏi thường gặp

**BTC có vào được trang này không?**  
Không — menu Catalog chỉ hiện với admin.

**Xóa era báo lỗi?**  
Thường do còn **set** thuộc era đó. Vào [Sets](./03-catalog-sets.md) để chuyển hoặc xóa set trước.

**Có thể import era hàng loạt không?**  
Có — qua [Import catalog](./05-catalog-import.md); import sets/cards thường tự tạo era nếu chưa có.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| List | `/admin/catalog/eras` → `admin.catalog.eras._index.tsx` |
| Edit | `/admin/catalog/eras/:eraId` → `admin.catalog.eras.$eraId.tsx` |
| Quyền | `requireAdmin` |

### Mục đích

Quản lý **kỷ nguyên** (era) Pokémon TCG trong catalog — nhóm các set theo thời kỳ.

### Quy trình BE

#### Loader — danh sách

```
listCardEras(DB) → SELECT card_eras ORDER BY ...
```

#### Action — tạo (index)

```
POST form: name, image_url
→ createCardEra → INSERT card_eras
→ redirect hoặc revalidate list
```

#### Loader — sửa

```
getCardEra(DB, eraId) → SELECT * FROM card_eras WHERE id = ?
```

#### Action — sửa / xóa

| Intent | BE |
|--------|-----|
| (default) update | `updateCardEra` → UPDATE card_eras |
| `delete` | `deleteCardEra` → DELETE card_eras (nếu không bị FK chặn) |

### Quy trình FE

```
1. Split layout: form tạo bên trái, bảng eras bên phải
2. Bảng: tên, link Sửa → /admin/catalog/eras/:id
3. Trang edit: form name + image_url, nút Lưu / Xóa (confirm)
4. AdminUi: AdminTable, AdminField, AdminInput
```

### Lib

- `app/lib/catalog-admin.server.ts`
- `app/lib/cards.server.ts`

## Liên kết

- [03-catalog-sets.md](./03-catalog-sets.md) — Quản lý set trong era
- [05-catalog-import.md](./05-catalog-import.md) — Import hàng loạt
