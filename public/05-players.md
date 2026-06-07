# Hồ sơ công khai Player

[← Mục lục](../README.md)

## URL & file

| URL | File | Auth |
|-----|------|------|
| `/players/:username` | `players.$username.tsx` + `_index.tsx` | Public |
| `/players/:username/achievements` | `players.$username.achievements.tsx` | Public |

## Mục đích

Xem hồ sơ người chơi khác (bio, rank, stats, deck public). Chủ tài khoản vào URL này → redirect `/profile`.

## Quy trình BE

```
Loader layout:
getUserProfileByUsername(username) → 404 nếu không tồn tại
Nếu session user.username === param → redirect /profile

loadUserProfileStats — wins, tournaments, …

Tab achievements:
loadAchievementsRouteData (read-only, không equip)
Owner redirect → /profile/achievements
```

## Quy trình FE

```
LegacyProfileHeader mode="public"
PublicProfileTab — nav Tổng quan / Thành tích
Không hiện tab cài đặt / DOA requests
Deck public của user (nếu có)
```

## Lib

- `app/lib/user-public.server.ts`
- `app/lib/player-routes.constants.ts`
- `app/lib/achievements/load-achievements-route.server.ts`

## Liên kết

- Profile owner: [04-profile.md](./04-profile.md)
- Leaderboard link tới player: [06-leaderboard.md](./06-leaderboard.md)
