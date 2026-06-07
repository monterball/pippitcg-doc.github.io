# Decks (moderation)

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — xem và kiểm duyệt **deck cá nhân** người chơi lưu trên hệ thống (không phải decklist đăng ký giải).

## Hướng dẫn sử dụng

1. Vào `/admin/decks`.
2. **Tìm deck**: gõ tên deck hoặc username vào ô tìm kiếm.
3. Bấm deck trong bảng để mở **chi tiết** `/admin/decks/:deckId`.
4. **Trên trang chi tiết**:
   - Xem danh sách thẻ theo loại (DeckViewPanel).
   - Xem **DeckCheckPanel** — cảnh báo nếu không đủ 60 lá hoặc sai format.
   - Sửa **Tên deck**, bật/tắt **Public**, hoặc chỉnh JSON thẻ nếu cần → **Lưu**.
   - **Xóa deck** nếu vi phạm hoặc theo yêu cầu user.

## Quy trình thao tác

1. Nhận báo cáo deck public có vấn đề → tìm theo username.
2. Mở chi tiết → đọc DeckCheckPanel và nội dung thẻ.
3. Yêu cầu user sửa hoặc admin **ẩn public** / **xóa** tùy mức độ.
4. Không nhầm với deck giải — deck giải xem trên tab **Điều hành giải** hoặc trang đăng ký.

## Lưu ý & câu hỏi thường gặp

**Deck private admin có xem được không?**  
Có — admin xem mọi deck qua trang này.

**Sửa JSON có rủi ro không?**  
Có — sai format có thể làm deck không load; ưu tiên bảo user sửa trên deck builder.

**DeckCheckPanel báo lỗi nhưng user vẫn lưu được?**  
Check client-side trên admin; validation đăng ký giải có thể chặt hơn.

**BTC có duyệt deck không?**  
Không — chỉ admin.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| List | `/admin/decks` → `admin.decks._index.tsx` |
| Detail | `/admin/decks/:deckId` → `admin.decks.$deckId.tsx` |
| Quyền | `requireAdmin` |

### Mục đích

Xem và kiểm duyệt deck người chơi lưu trong hệ thống (không phải deck giải đấu).

### Quy trình BE

#### Loader — list

```
listAdminDecks(DB, { q })
→ SELECT user_decks JOIN users
```

#### Loader — detail

```
getAdminDeck(deckId)
resolveDeckFromJson(card_list_json) — join tcg_cards
+ archetype name nếu có
```

#### Action

| Intent | BE |
|--------|-----|
| `delete` | `deleteAdminDeck` → DELETE user_decks |
| (default) update | Normalize JSON + UPDATE name, card_list_json, is_public |

### Quy trình FE

```
List:
1. Search theo tên deck / username
2. Bảng → link chi tiết

Detail:
1. DeckViewPanel — hiển thị danh sách thẻ theo supertype
2. DeckCheckPanel — validate 60 lá / format (client-side check)
3. Form sửa tên, public/private, JSON
4. Nút xóa deck
```

### Lib

- `app/lib/admin.server.ts`
- `app/lib/deck-view.server.ts`
- `app/lib/cards.server.ts`

## Liên kết

- [17-deck-change-requests.md](./17-deck-change-requests.md) — Deck trong giải đang khóa
