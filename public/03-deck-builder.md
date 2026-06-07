# Deck Builder & Decks

[← Mục lục](../README.md)

## Dành cho ai

- **Người chơi đã đăng nhập** — tạo, sửa, lưu deck 60 lá; bắt buộc đăng nhập cho `/decks/new` và chỉnh sửa deck riêng.
- **Khách và mọi người** — xem danh sách deck công khai tại `/decks`, xem chi tiết deck `is_public=1`.
- **Người chơi** — clone deck công khai về tài khoản để tùy biến.

## Hướng dẫn sử dụng

### Xem deck công khai (`/decks`)

1. Vào menu hoặc `/decks` — danh sách deck người chơi chia sẻ.
2. Dùng ô tìm kiếm hoặc lọc archetype (phía client) để thu hẹp.
3. Bấm một deck → `/decks/:deckId` xem đầy đủ Pokémon / Trainer / Energy.

### Tạo deck mới (`/decks/new`)

1. Đăng nhập → **Tạo deck** hoặc `/decks/new` (`/deck-builder` chuyển hướng về đây).
2. Đặt **tên deck** và chọn **format** (Standard / Expanded).
3. Ở **Catalog** (trái): lọc theo set/era, gõ tên thẻ, bấm **+** để thêm vào deck.
4. Ở **Deck list** (phải): chỉnh số lượng từng lá; tối đa 60 lá, tuân copy limit.
5. Bấm **Kiểm tra format** — popup báo lỗi nếu chưa hợp lệ.
6. Bấm **Lưu** — deck lưu vào tài khoản (kiểm tra quota số deck tối đa).

### Sửa / xóa deck (`/decks/:deckId/edit`)

1. Từ Hồ sơ → **Deck của tôi** hoặc mở deck của bạn → **Chỉnh sửa**.
2. Thay đổi thẻ, tên, archetype như khi tạo mới → **Lưu**.
3. **Xóa deck** — nút xóa trên trang edit (chỉ chủ sở hữu).

### Import / Export

1. Trên toolbar builder, chọn **Import** — dán JSON hoặc list PTCGL.
2. Hệ thống resolve thẻ qua catalog; thẻ không tìm thấy hiện trong danh sách thiếu.
3. **Export** — sao chép JSON deck để backup hoặc chia sẻ.

### Clone & In

1. Trên deck công khai → **Clone** (cần đăng nhập) → mở flow tạo deck với nội dung đã copy.
2. **In** (`/decks/:deckId/print`) — bảng in SET/SỐ/REG cho nộp giấy tại giải.

### Chia sẻ công khai

1. Khi lưu deck, bật tùy chọn **Công khai** (nếu có trên form) — deck xuất hiện tại `/decks` và Trang chủ.

## Quy trình thao tác

1. Đăng nhập → tạo deck 60 lá Standard → kiểm tra format → lưu.
2. (Tùy chọn) Đặt deck công khai để cộng đồng xem.
3. Khi có giải → chọn deck đã lưu lúc đăng ký ([10-tournament-register.md](./10-tournament-register.md)).
4. Thấy deck hay trên `/decks` → clone → chỉnh → lưu bản riêng.
5. Trước giải → mở **In** để in decklist nộp BTC.

## Lưu ý & câu hỏi thường gặp

**Không lưu được — đã đủ số deck tối đa?**  
Mỗi tài khoản có quota deck; xóa deck cũ hoặc liên hệ quản trị nếu cần nâng hạn mức.

**Kiểm tra format báo lỗi?**  
Deck giải chính thức cần đúng 60 lá, đúng format Standard/Expanded và giới hạn 4 lá cùng tên (trừ Basic Energy).

**Import không nhận một số thẻ?**  
Mã thẻ chưa có trong catalog PIPPI — kiểm tra set/phiên bản hoặc thay thẻ tương đương.

**Deck riêng tư — người khác có xem được không?**  
Không; chỉ bạn và admin (moderation) thấy deck `is_public=0`. URL trực tiếp trả 404 với khách.

**Tôi chưa đăng nhập có dùng builder được không?**  
Chỉ xem `/decks` công khai; tạo/sửa bắt buộc đăng nhập.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| URL | File | Auth |
|-----|------|------|
| `/deck-builder` | `deck-builder.tsx` | Redirect → `/decks/new` |
| `/decks` | `decks._index.tsx` | Public |
| `/decks/new` | `decks.new.tsx` | `requireUser` |
| `/decks/:deckId` | `decks.$deckId.tsx` | Xem public hoặc owner |
| `/decks/:deckId/edit` | `decks.$deckId.edit.tsx` | Owner |
| `/decks/:deckId/clone` | `decks.$deckId.clone.tsx` | `requireUser` (nguồn public) |
| `/decks/:deckId/print` | `decks.$deckId.print.tsx` | Owner hoặc public |
| `/api/deck-cards` | `api.deck-cards.tsx` | Public JSON |
| `/api/deck-catalog` | `api.deck-catalog.tsx` | `requireUser` |

### Mục đích

Xây dựng decklist 60 lá, lưu hồ sơ, chia sẻ public, in form, import/export.

### Quy trình BE — Danh sách public `/decks`

```
Loader:
SELECT user_decks WHERE is_public = 1 JOIN users
→ enrichUserDeckSummaries (archetype, card count)
Filter/sort phía client (q, archetype)
```

### Quy trình BE — Tạo / Sửa deck

```
Loader: loadDeckBuilderPageData
- eras, sets cho filter catalog
- deck hiện tại (edit) hoặc empty (new)
- deck quota (max decks per user)

Action save:
1. Validate tên, card_list_json, archetype
2. checkDeckQuota
3. INSERT hoặc UPDATE user_decks
4. resolve/create deck_archetypes nếu cần

Action import:
- Paste JSON / PTCGL → resolveDeckImportJson → merge vào state

Action delete (edit):
DELETE user_decks WHERE id AND user_id
```

### Quy trình BE — Xem / Clone / In

```
View loader: owner OR is_public=1 → 404 nếu private
Clone: copy card_list_json → decks/new flow
Print: load deck rows cho DeckPrintForm (ptcgo SET/SỐ)
```

### Quy trình BE — API

| API | Input | Output |
|-----|-------|--------|
| `/api/deck-cards?json=` hoặc `?codes=` | JSON hoặc mã thẻ | Resolved lines từ catalog |
| `/api/deck-catalog` | set_id, era, q, page | Paginated tcg_cards (builder search) |

### Quy trình FE — LegacyDeckBuilder

```
Layout 3 vùng:
1. Toolbar — format select, import/export, check format (popup), save
2. Catalog — filter set/era, search, thêm thẻ
3. Deck list — Pokémon / Trainer / Energy, +/- qty

Check deck format:
→ validateDeckLines (60 lá, copy limit, Standard/Expanded)
→ popup AppDialogProvider

Save:
→ hidden form POST action route
```

### Quy trình FE — In deck

```
DeckPrintForm:
- Bảng Pokémon / Trainer (SET, SỐ, REG)
- Không cột +/- SL
- Không bảng tuổi Junior/Senior
```

### Lib

- `app/lib/deck-builder/load-builder.server.ts`
- `app/lib/deck-builder/validation.ts`
- `app/lib/deck-import.server.ts`
- `app/lib/deck-view.server.ts`
- `app/lib/deck-print-rows.ts`
- `app/lib/deck-quota.ts`
- `app/lib/cards.server.ts`
- `app/components/deck-builder/LegacyDeckBuilder.tsx`

## Liên kết

- Đăng ký giải dùng deck đã lưu: [10-tournament-register.md](./10-tournament-register.md)
- API deck: [13-api-routes.md](./13-api-routes.md)
- Admin moderation deck: [../admin/08-decks.md](../admin/08-decks.md)
