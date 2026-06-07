# Phân quyền & kiến trúc Admin

[← Mục lục](../README.md)

## Mục đích

Xác định ai vào được `/admin`, menu hiển thị gì, và guard BE trên từng route.

## File liên quan

| Layer | File |
|-------|------|
| Layout | `app/routes/admin.tsx` |
| Sidebar | `app/components/admin/AdminShell.tsx` |
| Auth | `app/lib/auth.server.ts`, `app/lib/roles.ts` |
| Route map | `app/routes.ts` |

## Role

| Role | Mô tả |
|------|--------|
| `player` | Người chơi thường — không vào admin |
| `organizer` | BTC — tạo/điều hành giải của mình |
| `admin` | Quản trị nền tảng — full quyền |

## Quy trình BE — vào admin

```
1. User truy cập /admin/*
2. admin.tsx loader gọi requireOrganizerOrAdmin(request, env)
3. Nếu chưa login → redirect /login?returnTo=...
4. Nếu role = player → redirect /profile?admin=forbidden
5. Trả user → AdminShell render Outlet
```

## Quy trình FE — menu sidebar

```
1. AdminShell nhận user từ loader
2. showAll = isAdmin(user.role)
3. NAV_GROUPS lọc:
   - group.adminOnly → ẩn nếu !showAll
   - item.adminOnly → ẩn nếu !showAll
4. Organizer chỉ thấy: Dashboard, Điều hành giải
5. Admin thấy: Catalog, Cộng đồng, toàn bộ Giải đấu, Competition
```

## Helper BE

| Hàm | Điều kiện | Dùng khi |
|-----|-----------|----------|
| `requireOrganizerOrAdmin` | role ∈ {organizer, admin} | Layout admin, dashboard, tournaments |
| `requireAdmin` | role = admin | Catalog, users, FAQ, … |
| `canManageTournament(user, organizerId)` | admin HOẶC user.id = organizerId | Chi tiết giải `/admin/tournaments/:id` |

## Lưu ý bảo mật

- Nav `adminOnly` **chỉ ẩn link** — route vẫn phải gọi `requireAdmin` hoặc check `isAdmin` trong loader/action.
- Organizer gõ trực tiếp URL admin-only → **403 Forbidden**.
