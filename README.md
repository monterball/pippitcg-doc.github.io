# PITCG — Tài liệu hệ thống

Tài liệu mô tả cách **sử dụng** và **vận hành** PIPPI TCG, kèm chi tiết kỹ thuật cho developer.

> Mỗi file đều có **hai phần**: hướng dẫn cho người dùng cuối **ở trên**, thông tin kỹ thuật **ở dưới** (sau dòng `---`).

---

## Cách đọc tài liệu

| Phần | Ai nên đọc | Nội dung |
|------|------------|----------|
| **Dành cho ai** · **Hướng dẫn sử dụng** · **Quy trình thao tác** | Người chơi, BTC, quản trị viên | Làm gì trên website, từng bước bấm/chọn |
| **Lưu ý & FAQ** | Mọi người | Mẹo, lỗi thường gặp, giới hạn |
| **Thông tin kỹ thuật (Developer)** | Lập trình viên | URL, file code, loader/action, DB, component |

---

## Phân quyền tổng quan (Admin)

| Role | Vào `/admin` | Ghi chú |
|------|--------------|---------|
| Người chơi (`player`) | Không | Dùng trang public + profile |
| BTC (`organizer`) | Có | Tạo & điều hành giải của mình |
| Quản trị (`admin`) | Có | Toàn bộ nền tảng |

Chi tiết: [admin/00-access-control.md](./admin/00-access-control.md)

---

## Mục lục — Admin (`/admin`)

### Tổng quan

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 0 | Phân quyền | — | [00-access-control.md](./admin/00-access-control.md) |
| 1 | Dashboard | `/admin` | [01-dashboard.md](./admin/01-dashboard.md) |

### Catalog *(chỉ quản trị viên)*

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 2 | Eras | `/admin/catalog/eras` | [02-catalog-eras.md](./admin/02-catalog-eras.md) |
| 3 | Sets | `/admin/catalog/sets` | [03-catalog-sets.md](./admin/03-catalog-sets.md) |
| 4 | Thẻ bài | `/admin/catalog/cards` | [04-catalog-cards.md](./admin/04-catalog-cards.md) |
| 5 | Import catalog | `/admin/catalog/import` | [05-catalog-import.md](./admin/05-catalog-import.md) |

### Cộng đồng *(chỉ quản trị viên)*

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 6 | Người dùng | `/admin/users` | [06-users.md](./admin/06-users.md) |
| 7 | Rank PPoints | `/admin/rank-levels` | [07-rank-ppoints.md](./admin/07-rank-ppoints.md) |
| 8 | Decks | `/admin/decks` | [08-decks.md](./admin/08-decks.md) |

### Nội dung *(chỉ quản trị viên)*

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 9 | Videos | `/admin/videos` | [09-videos.md](./admin/09-videos.md) |
| 10 | Blog | `/admin/blogs` | [10-blogs.md](./admin/10-blogs.md) |
| 11 | FAQ | `/admin/faq` | [11-faq.md](./admin/11-faq.md) |

### Giải đấu

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 12 | Danh sách & tạo giải | `/admin/tournaments` | [12-tournaments-list.md](./admin/12-tournaments-list.md) |
| 13 | Điều hành giải | `/admin/tournaments/:id` | [13-tournament-operate.md](./admin/13-tournament-operate.md) |
| 14 | Lịch sử vòng loại | `.../matches` | [14-tournament-matches.md](./admin/14-tournament-matches.md) |
| 15 | Lịch sử chung kết | `.../brackets` | [15-tournament-brackets.md](./admin/15-tournament-brackets.md) |
| 16 | Bảng điểm | `.../standings` | [16-tournament-standings.md](./admin/16-tournament-standings.md) |
| 17 | Yêu cầu đổi deck | `/admin/deck-change-requests` | [17-deck-change-requests.md](./admin/17-deck-change-requests.md) |

### Cấu hình giải *(chỉ quản trị viên)*

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 18 | Config giải | `/admin/competition/settings` | [18-competition-settings.md](./admin/18-competition-settings.md) |
| 19 | Mùa giải | `/admin/competition/seasons` | [19-competition-seasons.md](./admin/19-competition-seasons.md) |
| 20 | D.O.A | `/admin/competition/doa` | [20-competition-doa.md](./admin/20-competition-doa.md) |

---

## Mục lục — Trang công khai

| # | Chức năng | URL | Tài liệu |
|---|-----------|-----|----------|
| 0 | Kiến trúc & layout | — | [00-architecture.md](./public/00-architecture.md) |
| 1 | Đăng nhập / Đăng ký | `/login`, `/register` | [01-auth.md](./public/01-auth.md) |
| 2 | Trang chủ | `/` | [02-home.md](./public/02-home.md) |
| 3 | Deck Builder | `/decks/*` | [03-deck-builder.md](./public/03-deck-builder.md) |
| 4 | Profile | `/profile/*` | [04-profile.md](./public/04-profile.md) |
| 5 | Hồ sơ player | `/players/:username` | [05-players.md](./public/05-players.md) |
| 6 | Bảng xếp hạng | `/leaderboard/:type` | [06-leaderboard.md](./public/06-leaderboard.md) |
| 7 | Groups | `/groups/*` | [07-groups.md](./public/07-groups.md) |
| 8 | Hub giải | `/tournaments*` | [08-tournaments-hub.md](./public/08-tournaments-hub.md) |
| 9 | Chi tiết giải | `/tournaments/:id/*` | [09-tournament-detail.md](./public/09-tournament-detail.md) |
| 10 | Đăng ký giải | `.../register` | [10-tournament-register.md](./public/10-tournament-register.md) |
| 11 | D.O.A | `/doa/:id` | [11-doa.md](./public/11-doa.md) |
| 12 | Blog, FAQ, … | nhiều URL | [12-content.md](./public/12-content.md) |
| 13 | API | `/api/*` | [13-api-routes.md](./public/13-api-routes.md) |

---

## Luồng quan trọng (đọc theo vai trò)

### Người chơi — tham gia giải

1. [Tạo deck](./public/03-deck-builder.md) → 2. [Đăng ký giải](./public/10-tournament-register.md) → 3. Chờ BTC duyệt → 4. Thi đấu → 5. (Nếu cần) [Xin đổi deck](./public/10-tournament-register.md)

### BTC — điều hành giải

1. [Tạo giải](./admin/12-tournaments-list.md) → 2. [Duyệt đăng ký & bắt đầu giải](./admin/13-tournament-operate.md) → 3. [Pairing & nhập kết quả](./admin/13-tournament-operate.md) → 4. [Kết thúc + PPoints](./admin/13-tournament-operate.md)

### Quản trị viên — nền tảng

Catalog → Users → Config giải → D.O.A / FAQ / Blog (các mục admin trong bảng trên)

---

## Cấu trúc thư mục

```
document/
├── README.md          ← Bạn đang ở đây
├── admin/             ← 21 file spec admin
└── public/            ← 14 file spec trang công khai
```
