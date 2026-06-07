# Deck Builder & Decks

[← Mục lục](../README.md)

## URL & file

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

## Mục đích

Xây dựng decklist 60 lá, lưu hồ sơ, chia sẻ public, in form, import/export.

## Quy trình BE — Danh sách public `/decks`

```
Loader:
SELECT user_decks WHERE is_public = 1 JOIN users
→ enrichUserDeckSummaries (archetype, card count)
Filter/sort phía client (q, archetype)
```

## Quy trình BE — Tạo / Sửa deck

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

## Quy trình BE — Xem / Clone / In

```
View loader: owner OR is_public=1 → 404 nếu private
Clone: copy card_list_json → decks/new flow
Print: load deck rows cho DeckPrintForm (ptcgo SET/SỐ)
```

## Quy trình BE — API

| API | Input | Output |
|-----|-------|--------|
| `/api/deck-cards?json=` hoặc `?codes=` | JSON hoặc mã thẻ | Resolved lines từ catalog |
| `/api/deck-catalog` | set_id, era, q, page | Paginated tcg_cards (builder search) |

## Quy trình FE — LegacyDeckBuilder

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

## Quy trình FE — In deck

```
DeckPrintForm:
- Bảng Pokémon / Trainer (SET, SỐ, REG)
- Không cột +/- SL
- Không bảng tuổi Junior/Senior
```

## Lib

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
- Admin moderation deck: [../admin/08-decks.md](../admin/08-decks.md)
