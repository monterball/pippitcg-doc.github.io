# Hồ sơ công khai Player

[← Mục lục](../README.md)

## Dành cho ai

- **Khách và người chơi** — xem hồ sơ công khai của bất kỳ người chơi nào qua `/players/:username`.
- **Chủ tài khoản** — vào URL này sẽ tự chuyển về `/profile` (bản quản lý riêng).

## Hướng dẫn sử dụng

1. Từ **Bảng xếp hạng**, Trang chủ hoặc danh sách giải — bấm tên/username người chơi.
2. Hoặc truy cập trực tiếp `/players/{username}` (username chính xác, phân biệt hoa thường theo hệ thống).
3. Header hiển thị avatar, rank, huy hiệu đang trang bị, bio (nếu có).
4. Tab **Tổng quan** — thống kê trận/giải, deck công khai của người đó.
5. Tab **Thành tích** — huy hiệu đã đạt (chỉ xem, không chỉnh được).
6. Bấm một deck công khai → xem chi tiết; nếu đã đăng nhập có thể **Clone**.

## Quy trình thao tác

1. Tìm người chơi trên bảng xếp hạng → mở hồ sơ công khai.
2. Xem archetype và deck họ chia sẻ → tham khảo hoặc clone.
3. Kiểm tra thành tích giải đấu trước khi ghép trận tại shop/event.
4. Chia sẻ link hồ sơ của bạn: `/players/{username}` cho bạn bè (không dùng `/profile`).

## Lưu ý & câu hỏi thường gặp

**Vào `/players/tên-tôi` nhưng bị chuyển `/profile`?**  
Đúng hành vi — chủ tài khoản luôn dùng khu Profile để quản lý.

**Không thấy deck trên hồ sơ người khác?**  
Họ chưa đặt deck **công khai** (`is_public=0` chỉ hiện trong Profile của họ).

**Username không tồn tại?**  
Trang trả lỗi 404 — kiểm tra chính tả username.

**Tôi có sửa bio/avatar trên trang này không?**  
Không; chỉ xem. Chỉnh tại `/profile/setting`.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| URL | File | Auth |
|-----|------|------|
| `/players/:username` | `players.$username.tsx` + `_index.tsx` | Public |
| `/players/:username/achievements` | `players.$username.achievements.tsx` | Public |

### Mục đích

Xem hồ sơ người chơi khác (bio, rank, stats, deck public). Chủ tài khoản vào URL này → redirect `/profile`.

### Quy trình BE

```
Loader layout:
getUserProfileByUsername(username) → 404 nếu không tồn tại
Nếu session user.username === param → redirect /profile

loadUserProfileStats — wins, tournaments, …

Tab achievements:
loadAchievementsRouteData (read-only, không equip)
Owner redirect → /profile/achievements
```

### Quy trình FE

```
LegacyProfileHeader mode="public"
PublicProfileTab — nav Tổng quan / Thành tích
Không hiện tab cài đặt / DOA requests
Deck public của user (nếu có)
```

### Lib

- `app/lib/user-public.server.ts`
- `app/lib/player-routes.constants.ts`
- `app/lib/achievements/load-achievements-route.server.ts`

## Liên kết

- Profile owner: [04-profile.md](./04-profile.md)
- Leaderboard link tới player: [06-leaderboard.md](./06-leaderboard.md)
- Deck công khai: [03-deck-builder.md](./03-deck-builder.md)
