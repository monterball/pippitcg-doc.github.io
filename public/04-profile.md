# Profile — Hồ sơ cá nhân

[← Mục lục](../README.md)

## Dành cho ai

- **Người chơi đã đăng nhập** — toàn bộ `/profile/*` yêu cầu tài khoản; đây là trung tâm quản lý hồ sơ, deck, thành tích và yêu cầu D.O.A.
- Khách hoặc người khác xem bạn qua `/players/:username` ([05-players.md](./05-players.md)), không qua `/profile`.

## Hướng dẫn sử dụng

### Vào Hồ sơ

1. Đăng nhập → bấm **Hồ sơ** trên menu hoặc vào `/profile`.
2. Header hiển thị avatar, tên, rank PPoints, số trận/giải đã tham gia.
3. Dùng **tab ngang** để chuyển giữa các mục bên dưới.

### Tab Tổng quan (`/profile`)

1. Xem thống kê nhanh, tiến độ rank PPoints.
2. Lối tắt tới deck, thành tích hoặc cài đặt.

### Tab Cài đặt (`/profile/setting`)

1. Cập nhật **họ tên**, **bio**, link mạng xã hội.
2. **Đổi mật khẩu** — nhập mật khẩu cũ và mật khẩu mới.
3. **Ảnh đại diện** — chọn file → upload tự động → lưu URL mới.
4. Bấm **Lưu** — thông báo thành công/lỗi hiện trong hộp thoại.

### Tab Thẻ ID (`/profile/id-card`)

1. Tùy chỉnh layout, màu, sticker trên thẻ ID ảo.
2. Xem trước trực tiếp trên trang.
3. **Xuất PNG** — tải ảnh thẻ về máy (client-side).

### Tab Deck của tôi (`/profile/decks`)

1. Lưới tất cả deck của bạn (kể cả riêng tư).
2. Thanh **quota** — số deck đã dùng / tối đa.
3. Bấm deck → **Xem** / **Sửa** / tạo mới qua **Tạo deck**.

### Tab Thành tích (`/profile/achievements`)

1. Xem huy hiệu đã đạt và danh mục chưa mở khóa.
2. **Trang bị** (equip) một huy hiệu — hiển thị trên header hồ sơ công khai.
3. **Gỡ trang bị** khi muốn đổi huy hiệu khác.

### Tab Yêu cầu D.O.A (`/profile/doa-challenges`)

1. Gửi yêu cầu thách đấu: gõ VPTC đối thủ (tìm kiếm gợi ý), thêm lời nhắn.
2. Theo dõi trạng thái: chờ duyệt, đã chấp nhận, đã hủy.
3. **Hủy** yêu cầu đang chờ nếu chưa được BTC xử lý.

## Quy trình thao tác

1. Đăng ký tài khoản → hoàn thiện Cài đặt (avatar, bio).
2. Tạo deck tại **Deck của tôi** → dùng khi đăng ký giải.
3. Sau giải → xem Thành tích, trang bị huy hiệu mới.
4. Muốn trận D.O.A 1v1 → tab **Yêu cầu D.O.A** → chờ admin/BTC duyệt → xem trận tại `/doa/:id`.
5. Chia sẻ hồ sơ — gửi link `/players/:username` cho bạn bè (không phải `/profile`).

## Lưu ý & câu hỏi thường gặp

**Tab Nhóm trong profile đâu?**  
`/profile/groups` chuyển hướng về **Deck của tôi** — module nhóm chưa triển khai ([07-groups.md](./07-groups.md)).

**Upload avatar thất bại?**  
Kiểm tra định dạng và dung lượng file; chỉ ảnh hợp lệ được chấp nhận.

**Tìm đối thủ D.O.A không ra?**  
Gõ đúng VPTC/username; đối thủ phải có tài khoản trên hệ thống.

**Hồ sơ công khai khác gì Profile?**  
Profile là bản quản lý (có cài đặt, deck riêng); `/players/:username` chỉ hiện thông tin và deck public.

---

## Thông tin kỹ thuật (Developer)

### URL & file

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

### Quy trình BE — Layout loader

```
requireUser
Stats: COUNT matches, tournament_registrations
Rank: rank_levels JOIN users.current_elo
Equipped achievement badge
→ LegacyProfileHeader context
```

### Tab Cài đặt

```
Loader: user fields (bio, social, avatar, …)

Action:
- UPDATE users (full_name, bio_html, social links, …)
- changeUserPassword — verify old, hash new
- Avatar: client upload POST /api/upload → UPDATE avatar_url
```

### Tab Thẻ ID

```
Loader: user + id_card_template JSON

Action:
UPDATE users.id_card_template (layout, colors, stickers)
Export PNG: client id-card-export.ts (html-to-image)
```

### Tab Deck của tôi

```
Loader: SELECT user_decks WHERE user_id + quota info

FE: grid deck cards, link edit/view, quota bar
Khác /decks public — chỉ deck của mình (kể cả private)
```

### Tab Thành tích

```
Loader: loadAchievementsRouteData (earned + catalog)

Action intents:
- equip / unequip → UPDATE user achievement display
```

### Tab Yêu cầu D.O.A

```
Loader: list user's doa_challenge_requests (pending/…)

Action:
- create → createDoaChallengeRequest (opponent VPTC, message)
- cancel → cancelDoaChallengeRequest

FE: search opponent → GET /api/profile/doa-opponents?q=
Admin xử lý queue → [../admin/20-competition-doa.md](../admin/20-competition-doa.md)
```

### Quy trình FE

```
LegacyProfileHeader + LegacyProfileTab (segment nav)
Outlet render từng tab
ProfileRankProgressCard — tiến độ rank PPoints
FormFeedbackDialog trên các form
RichTextEditor bio (setting)
```

### Lib

- `app/lib/user-account.server.ts`
- `app/lib/user-decks-list.server.ts`
- `app/lib/achievements/` — server + load route
- `app/lib/doa-challenge-requests.server.ts`
- `app/lib/id-card-export.ts`
- `app/components/profile/*`

## Liên kết

- Hồ sơ public: [05-players.md](./05-players.md)
- D.O.A: [11-doa.md](./11-doa.md)
- API upload / DOA opponents: [13-api-routes.md](./13-api-routes.md)
