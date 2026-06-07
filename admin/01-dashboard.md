# Dashboard Admin

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL | `/admin` |
| Route | `app/routes/admin._index.tsx` |
| Quyền | `requireOrganizerOrAdmin` |

## Mục đích

Trang tổng quan số liệu nhanh; admin thấy toàn nền tảng, organizer thấy khu vực BTC.

## Quy trình BE

### Loader

```
1. requireOrganizerOrAdmin
2. getAdminDashboardStats(DB) — query COUNT:
   - users, tcg_cards (active), tournaments, ongoing tournaments
   - user_decks, pending registrations, pending deck_change_request
3. Trả { user, stats }
```

### Action

Không có.

## Quy trình FE

```
1. AdminPageHeader — mô tả khác theo isAdmin(user.role)
2. Nếu admin:
   - AdminStatGrid 7 ô: Users, Thẻ, Giải, Decks, Giải đang chạy,
     Đăng ký chờ duyệt, Yêu cầu đổi deck
   - Mỗi ô có link tới module tương ứng
3. Nếu organizer:
   - Chỉ 2 ô: Giải của bạn, Giải đang chạy → link /admin/tournaments
```

## Lib

- `app/lib/admin.server.ts` — `getAdminDashboardStats`
- `app/lib/roles.ts` — `isAdmin`

## Ghi chú

Stats `totalTournaments` / `activeTournaments` hiện đếm **toàn hệ thống**, kể cả khi UI organizer ghi「Giải của bạn」.
