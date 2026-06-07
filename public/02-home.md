# Trang chủ

[← Mục lục](../README.md)

## URL & file

| URL | File | Auth |
|-----|------|------|
| `/` | `app/routes/home.tsx` | Public (user optional) |

## Mục đích

Landing page: giải sắp tới / vừa xong, deck public nổi bật, top PPoints, video highlight.

## Quy trình BE — Loader

```
Parallel fetch:
1. getHubEventsList(DB, "tcg") — upcoming + recent
2. Public decks — user_decks WHERE is_public + join users/archetype
3. Top 3 users ORDER BY current_elo
4. listVideos — highlights
→ mapHubEvent cho LegacyHome format
```

## Quy trình FE

```
LegacyHome sections:
- Hero / CTA giải đấu, deck builder
- Grid giải sắp diễn ra (link /tournaments/:id)
- Deck public cards
- Top players snippet → /leaderboard/tcg
- Video carousel → /highlights
```

## Lib

- `app/lib/tournaments-hub.server.ts`
- `app/lib/user-decks-list.server.ts`
- `app/lib/video.server.ts`
- `app/components/legacy-home/LegacyHome.tsx`

## Liên kết

- Hub giải: [08-tournaments-hub.md](./08-tournaments-hub.md)
- Deck public: [03-deck-builder.md](./03-deck-builder.md)
