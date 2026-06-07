# API & tiện ích

[← Mục lục](../README.md)

## Resource routes (ngoài layout HTML)

| URL | File | Auth | Mục đích |
|-----|------|------|----------|
| `/api/deck-cards` | `api.deck-cards.tsx` | Public | Resolve import JSON/codes → catalog lines |
| `/api/deck-catalog` | `api.deck-catalog.tsx` | `requireUser` | Search thẻ trong deck builder |
| `/api/tournaments/:tid/players/:uid/deck-preview` | `api.tournaments...deck-preview.tsx` | Public | JSON deck snapshot giải |
| `/api/doa/:cid/players/:uid/deck-preview` | `api.doa...deck-preview.tsx` | Public | JSON deck D.O.A |
| `/api/profile/doa-opponents` | `api.profile.doa-opponents.tsx` | `requireUser` | Search user cho form D.O.A |
| `/api/admin/doa/player-decks` | `api.admin.doa.player-decks.tsx` | Admin | Deck list theo VPTC (admin form) |
| `/api/asset/*` | `api.asset.$.tsx` | Public | Proxy/serve R2 assets |
| `/avatars/*` | `avatars.$.tsx` | Public | Avatar URLs |

## Routes trong layout

| URL | File | Auth | Mục đích |
|-----|------|------|----------|
| `/api/theme` | `api.theme.tsx` | Public | POST dark/light → cookie |
| `/api/upload` | `api.upload.tsx` | Session | Upload avatar → R2 + UPDATE users |

## Quy trình BE — `/api/deck-cards`

```
GET ?json=... hoặc ?codes=code1,code2
→ resolveDeckImportJson / parse codes
→ JOIN tcg_cards
→ JSON { lines, missing[] }
```

Dùng bởi deck builder import paste.

## Quy trình BE — `/api/deck-catalog`

```
requireUser
GET set_id, era_id, q, page, supertype
→ listCatalogCardsPage
→ JSON paginated cards
```

## Quy trình BE — deck-preview

```
Load tournament or DOA deck snapshot for player
→ JSON rows for DeckViewPanel client fetch (nếu dùng)
```

## Quy trình BE — `/api/upload`

```
1. requireUser (session)
2. Validate file type/size
3. Put R2 ASSETS_BUCKET
4. UPDATE users.avatar_url
→ JSON { url }
```

Profile setting tab gọi từ client.

## Quy trình BE — `/api/theme`

```
POST theme=dark|light
→ Set cookie theme preference
→ used by root loader
```

## Quy trình FE

```
Deck builder: fetcher → /api/deck-catalog khi search
Import modal: fetch → /api/deck-cards
Profile avatar: FormData POST /api/upload
NavBar theme toggle: POST /api/theme
```

## Lib

- `app/lib/deck-import.server.ts`
- `app/lib/cards.server.ts`
- `app/lib/tournament-deck-preview.server.ts`
- `app/lib/media-url.ts`

## Liên kết

- Deck builder: [03-deck-builder.md](./03-deck-builder.md)
- Profile setting: [04-profile.md](./04-profile.md)
