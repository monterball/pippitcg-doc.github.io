# Decks (moderation)

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| List | `/admin/decks` → `admin.decks._index.tsx` |
| Detail | `/admin/decks/:deckId` → `admin.decks.$deckId.tsx` |
| Quyền | `requireAdmin` |

## Mục đích

Xem và kiểm duyệt deck người chơi lưu trong hệ thống (không phải deck giải đấu).

## Quy trình BE

### Loader — list

```
listAdminDecks(DB, { q })
→ SELECT user_decks JOIN users
```

### Loader — detail

```
getAdminDeck(deckId)
resolveDeckFromJson(card_list_json) — join tcg_cards
+ archetype name nếu có
```

### Action

| Intent | BE |
|--------|-----|
| `delete` | `deleteAdminDeck` → DELETE user_decks |
| (default) update | Normalize JSON + UPDATE name, card_list_json, is_public |

## Quy trình FE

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

## Lib

- `app/lib/admin.server.ts`
- `app/lib/deck-view.server.ts`
- `app/lib/cards.server.ts`
