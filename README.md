# PITCG — Public Site Specification

Tài liệu mô tả **quy trình Frontend (FE) và Backend (BE)** cho trang công khai (ngoài `/admin`).

> **Cập nhật:** theo `app/routes/*`, `app/components/*`, `app/lib/*.server.ts`, `app/routes.ts`.

**Admin tương ứng:** [README.md](../README.md) (mục admin)

---

## Kiến trúc chung

| Thành phần | File | Vai trò |
|------------|------|---------|
| Layout site | `app/routes/_layout.tsx` | NavBar, Footer, loader `user` optional |
| Route map | `app/routes.ts` | URL → file |
| Auth | `app/lib/auth.server.ts` | `requireUser`, `getOptionalUser` |

Chi tiết: [public/00-architecture.md](./public/00-architecture.md)

---

## Mục lục chức năng

### Xác thực & trang chủ

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 0 | Kiến trúc layout & auth | — | [00-architecture.md](./public/00-architecture.md) |
| 1 | Đăng nhập / Đăng ký / Đăng xuất | `/login`, `/register`, `/logout` | [01-auth.md](./public/01-auth.md) |
| 2 | Trang chủ | `/` | [02-home.md](./public/02-home.md) |

### Deck Builder

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 3 | Deck Builder (tạo/sửa/xem/in) | `/decks/*`, `/deck-builder` | [03-deck-builder.md](./public/03-deck-builder.md) |

### Hồ sơ & cộng đồng

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 4 | Profile (các tab) | `/profile/*` | [04-profile.md](./public/04-profile.md) |
| 5 | Hồ sơ công khai player | `/players/:username` | [05-players.md](./public/05-players.md) |
| 6 | Bảng xếp hạng PPoints | `/leaderboard/:type` | [06-leaderboard.md](./public/06-leaderboard.md) |
| 7 | Groups *(stub legacy)* | `/groups/*` | [07-groups.md](./public/07-groups.md) |

### Giải đấu & D.O.A

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 8 | Hub giải (TCG/VGC/Pocket) | `/tournaments`, `/tournaments-tcg`, … | [08-tournaments-hub.md](./public/08-tournaments-hub.md) |
| 9 | Chi tiết giải (tabs) | `/tournaments/:id/*` | [09-tournament-detail.md](./public/09-tournament-detail.md) |
| 10 | Đăng ký & đổi deck giải | `/tournaments/:id/register` | [10-tournament-register.md](./public/10-tournament-register.md) |
| 11 | D.O.A công khai | `/doa/:challengeId` | [11-doa.md](./public/11-doa.md) |

### Nội dung & tiện ích

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 12 | Blog, FAQ, Highlights, PDF, Meta | `/blogs`, `/faq`, … | [12-content.md](./public/12-content.md) |
| 13 | API & upload | `/api/*` | [13-api-routes.md](./public/13-api-routes.md) |

---

## Liên kết admin ↔ public

| Luồng | Public | Admin |
|-------|--------|-------|
| Đăng ký giải | [10-tournament-register.md](./public/10-tournament-register.md) | [13-tournament-operate.md](./admin/13-tournament-operate.md) |
| Đổi deck giải | [10-tournament-register.md](./public/10-tournament-register.md) | [17-deck-change-requests.md](./admin/17-deck-change-requests.md) |
| Tạo D.O.A | [04-profile.md](./public/04-profile.md) (tab yêu cầu) | [20-competition-doa.md](./admin/20-competition-doa.md) |
| Quản lý FAQ/Blog | [12-content.md](./public/12-content.md) | [10-blogs.md](./admin/10-blogs.md), [11-faq.md](./admin/11-faq.md) |
| Catalog thẻ | [03-deck-builder.md](./public/03-deck-builder.md) | [02–05](./admin/02-catalog-eras.md) |

---

## Cấu trúc code tham chiếu

```
app/
├── routes/_layout.tsx           # Shell public
├── routes/*.tsx                 # Trang & API
├── components/
│   ├── layout/LegacyNavBar.tsx
│   ├── deck-builder/
│   ├── tournament/
│   ├── profile/
│   └── legacy-marketing/
└── lib/
    ├── auth.server.ts
    ├── session.server.ts
    └── *.server.ts
```
