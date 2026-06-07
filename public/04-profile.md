# Profile — Hồ sơ cá nhân

[← Mục lục](../README.md)

## URL & file

**Layout:** `app/routes/profile.tsx` — **`requireUser`** toàn bộ `/profile/*`

| Tab | URL | File |
|-----|-----|------|
| Tổng quan | `/profile` | `profile._index.tsx` |
| Cài đặt | `/profile/setting` | `profile.setting.tsx` |
| Thẻ ID | `/profile/id-card` | `profile.id-card.tsx` |
| Deck của tôi | `/profile/decks` | `profile.decks.tsx` |
| Nhóm | `/profile/groups` | Redirect → `/profile/decks` |
| Thành tích | `/profile/achievements` | `profile.achievements.tsx` |
| Yêu cầu D.O.A | `/profile/doa-challenges` | `profile.doa-challenges.tsx` |

## Quy trình BE — Layout loader

```
requireUser
Stats: COUNT matches, tournament_registrations
Rank: rank_levels JOIN users.current_elo
Equipped achievement badge
→ LegacyProfileHeader context
```

## Tab Cài đặt

```
Loader: user fields (bio, social, avatar, …)

Action:
- UPDATE users (full_name, bio_html, social links, …)
- changeUserPassword — verify old, hash new
- Avatar: client upload POST /api/upload → UPDATE avatar_url
```

## Tab Thẻ ID

```
Loader: user + id_card_template JSON

Action:
UPDATE users.id_card_template (layout, colors, stickers)
Export PNG: client id-card-export.ts (html-to-image)
```

## Tab Deck của tôi

```
Loader: SELECT user_decks WHERE user_id + quota info

FE: grid deck cards, link edit/view, quota bar
Khác /decks public — chỉ deck của mình (kể cả private)
```

## Tab Thành tích

```
Loader: loadAchievementsRouteData (earned + catalog)

Action intents:
- equip / unequip → UPDATE user achievement display
```

## Tab Yêu cầu D.O.A

```
Loader: list user's doa_challenge_requests (pending/…)

Action:
- create → createDoaChallengeRequest (opponent VPTC, message)
- cancel → cancelDoaChallengeRequest

FE: search opponent → GET /api/profile/doa-opponents?q=
Admin xử lý queue → [../admin/20-competition-doa.md](../admin/20-competition-doa.md)
```

## Quy trình FE

```
LegacyProfileHeader + LegacyProfileTab (segment nav)
Outlet render từng tab
ProfileRankProgressCard — tiến độ rank PPoints
FormFeedbackDialog trên các form
RichTextEditor bio (setting)
```

## Lib

- `app/lib/user-account.server.ts`
- `app/lib/user-decks-list.server.ts`
- `app/lib/achievements/` — server + load route
- `app/lib/doa-challenge-requests.server.ts`
- `app/lib/id-card-export.ts`
- `app/components/profile/*`

## Liên kết

- Hồ sơ public: [05-players.md](./05-players.md)
- D.O.A: [11-doa.md](./11-doa.md)
