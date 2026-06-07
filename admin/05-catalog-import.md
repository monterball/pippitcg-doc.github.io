# Catalog — Import

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — dùng khi cần **nạp hàng loạt** eras, sets và cards từ file JSON (định dạng Pokémon TCG API) thay vì nhập tay từng mục.

## Hướng dẫn sử dụng

1. Vào `/admin/catalog/import` (URL cũ `/admin/catalog/cards/import` tự chuyển về đây).
2. Xem **số liệu catalog hiện tại** (eras, sets, cards) ở đầu trang.
3. Chọn **một trong các form import** tương ứng nhu cầu:
   - **Import sets từ public** — đọc `public/sets.json` có sẵn trên server.
   - **Upload file sets** — chọn file JSON sets từ máy.
   - **Import cards từ thư mục public** — đọc `public/cards/*.json`.
   - **Import cards một set** — nhập mã set hoặc upload JSON một bộ.
   - **Import full (sets + cards)** — chạy pipeline đầy đủ từ public.
4. Bấm nút import tương ứng và **đợi** — trang hiện thông báo thành công/lỗi (`AdminAlert`).
5. Kiểm tra lại số liệu và vào [Sets](./03-catalog-sets.md) / [Cards](./04-catalog-cards.md) để rà soát.

## Quy trình thao tác

1. **Chuẩn bị dữ liệu**: đặt `sets.json` và/hoặc thư mục `public/cards/` trên môi trường target (local trước, production sau).
2. **Local trước**: chạy import trên máy dev, kiểm tra deck builder tìm được thẻ.
3. **Import sets** trước nếu chưa có era/set tương ứng.
4. **Import cards** theo set hoặc full thư mục.
5. Sửa tay các thẻ thiếu ảnh / sai regulation sau import.

## Lưu ý & câu hỏi thường gặp

**Import full mất bao lâu?**  
Có thể **rất lâu** — phụ thuộc số file và timeout Workers. Ưu tiên import từng set hoặc chạy local rồi sync D1.

**Import ghi đè dữ liệu cũ không?**  
Logic UPSERT — cùng mã set/card sẽ cập nhật, không trùng thì thêm mới.

**Import báo lỗi giữa chừng?**  
Ghi nhận set/card đã vào; sửa file lỗi và import lại phần còn thiếu.

**BTC có dùng được không?**  
Không — chỉ admin.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL chính | `/admin/catalog/import` → `admin.catalog.import.tsx` |
| Redirect | `/admin/catalog/cards/import` → redirect về import |
| Quyền | `requireAdmin` |

### Mục đích

Import hàng loạt **sets** và **cards** từ file public hoặc upload JSON (Pokémon TCG API format).

### Quy trình BE

#### Loader

```
- COUNT eras, sets, cards hiện có
- Đếm sets trong public/sets.json (nếu có)
```

#### Action intents

| Intent | BE | Nguồn dữ liệu |
|--------|-----|----------------|
| `sets-public` | `importPokemonSetsToCatalog` | `public/sets.json` |
| `sets-upload` | Cùng hàm | File upload |
| `cards-public-dir` | `importPokemonCardsFromPublicDir` | `public/cards/*.json` |
| `cards-single` | `importPokemonCardsSetFile` | 1 set code |
| `cards-upload` | Upload JSON 1 set | Form file |
| `full-public` | sets-public rồi cards-public-dir | Full pipeline |

**DB:** UPSERT `card_eras`, `card_sets`, `tcg_cards` (theo logic import từng lib).

### Quy trình FE

```
1. AdminPageHeader mô tả từng loại import
2. Nhiều Form POST độc lập, mỗi form 1 intent hidden
3. Hiển thị số liệu catalog trước/sau (loader stats)
4. AdminAlert hiển thị lỗi/thành công từ actionData
```

### Lib

- `app/lib/import-sets.server.ts`
- `app/lib/import-cards.server.ts`
- `app/lib/catalog-public.server.ts`

### Lưu ý vận hành

- Import full có thể chạy lâu — phù hợp môi trường Workers với timeout.
- Chạy local trước khi import remote D1.

## Liên kết

- [02-catalog-eras.md](./02-catalog-eras.md)
- [03-catalog-sets.md](./03-catalog-sets.md)
- [04-catalog-cards.md](./04-catalog-cards.md)
