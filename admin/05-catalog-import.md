# Catalog — Import

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL chính | `/admin/catalog/import` → `admin.catalog.import.tsx` |
| Redirect | `/admin/catalog/cards/import` → redirect về import |
| Quyền | `requireAdmin` |

## Mục đích

Import hàng loạt **sets** và **cards** từ file public hoặc upload JSON (Pokémon TCG API format).

## Quy trình BE

### Loader

```
- COUNT eras, sets, cards hiện có
- Đếm sets trong public/sets.json (nếu có)
```

### Action intents

| Intent | BE | Nguồn dữ liệu |
|--------|-----|----------------|
| `sets-public` | `importPokemonSetsToCatalog` | `public/sets.json` |
| `sets-upload` | Cùng hàm | File upload |
| `cards-public-dir` | `importPokemonCardsFromPublicDir` | `public/cards/*.json` |
| `cards-single` | `importPokemonCardsSetFile` | 1 set code |
| `cards-upload` | Upload JSON 1 set | Form file |
| `full-public` | sets-public rồi cards-public-dir | Full pipeline |

**DB:** UPSERT `card_eras`, `card_sets`, `tcg_cards` (theo logic import từng lib).

## Quy trình FE

```
1. AdminPageHeader mô tả từng loại import
2. Nhiều Form POST độc lập, mỗi form 1 intent hidden
3. Hiển thị số liệu catalog trước/sau (loader stats)
4. AdminAlert hiển thị lỗi/thành công từ actionData
```

## Lib

- `app/lib/import-sets.server.ts`
- `app/lib/import-cards.server.ts`
- `app/lib/catalog-public.server.ts`

## Lưu ý vận hành

- Import full có thể chạy lâu — phù hợp môi trường Workers với timeout.
- Chạy local trước khi import remote D1.
