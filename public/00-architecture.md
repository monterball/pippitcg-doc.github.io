# Kiến trúc trang công khai

[← Mục lục public](../README.md)

## Layout

**File:** `app/routes/_layout.tsx`

```
Mọi route trong layout("routes/_layout.tsx", [...]) share:
- LegacyNavBar (user optional, link Quản trị nếu organizer/admin)
- Footer
- Outlet (trang con)
```

**Loader layout:**
```
getUserFromSession(DB, request) → user | null
+ theme preference (cookie)
→ truyền xuống NavBar và các trang con
```

## Route ngoài layout

| Route | Lý do |
|-------|--------|
| `api/asset/*`, `avatars/*` | Trả binary, không HTML |
| `api/deck-cards` | JSON import deck |
| `api/.../deck-preview` | JSON preview deck giải/DOA |
| `robots.txt`, `sitemap.xml` | SEO |
| `maintenance` | Trang bảo trì độc lập |
| `/admin/*` | Layout admin riêng |

## Auth helpers

| Hàm | Hành vi |
|-----|---------|
| `getOptionalUser` | Trả user hoặc null — dùng loader public |
| `requireUser` | Chưa login → redirect `/login?returnTo=...` |
| `requireAdmin` | Chỉ admin — không dùng trên public thường |

## FE dùng chung

- `LegacyNavBar` — menu, đăng nhập, link admin
- `LegacyPageBanner` — banner nhiều trang marketing
- `FormFeedbackDialog` — popup lỗi/thành công form
- `AppDialogProvider` — bọc ở `root.tsx`

## Lib nền

- `app/lib/session.server.ts` — cookie session
- `app/lib/auth.server.ts`
- `app/lib/seo.ts` — meta tags
