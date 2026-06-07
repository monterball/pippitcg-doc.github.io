# Dashboard Admin

[← Mục lục](../README.md)

## Dành cho ai

Trang đầu tiên khi vào `/admin`. **BTC** dùng để xem nhanh giải của mình; **quản trị viên** dùng để theo dõi số liệu toàn nền tảng và nhảy nhanh sang module cần xử lý.

## Hướng dẫn sử dụng

1. Sau khi đăng nhập với quyền BTC hoặc admin, mở `/admin` (hoặc bấm **Dashboard** trên sidebar).
2. Đọc phần mô tả ở đầu trang — nội dung khác nhau tùy vai trò.
3. **Nếu bạn là quản trị viên**: xem lưới thống kê gồm Users, Thẻ, Giải, Decks, Giải đang chạy, Đăng ký chờ duyệt, Yêu cầu đổi deck.
4. **Nếu bạn là BTC**: chỉ thấy 2 ô — **Giải của bạn** và **Giải đang chạy**.
5. Bấm vào từng ô thống kê để chuyển thẳng tới module tương ứng (ví dụ: Đăng ký chờ duyệt → danh sách giải / điều hành giải).

## Quy trình thao tác

1. Vào Dashboard mỗi khi cần **tổng quan nhanh** trước khi xử lý việc cụ thể.
2. Quản trị viên: ưu tiên xử lý **Đăng ký chờ duyệt** và **Yêu cầu đổi deck** nếu số > 0.
3. BTC: bấm **Giải của bạn** → `/admin/tournaments` để tạo giải mới hoặc vào giải đang vận hành.
4. BTC: bấm **Giải đang chạy** để tìm giải cần nhập kết quả hoặc pairing vòng tiếp theo.

## Lưu ý & câu hỏi thường gặp

**Số「Giải của bạn」có khớp với giải tôi tạo không?**  
Ô thống kê hiện đếm **toàn hệ thống** (kể cả giải BTC khác) — chỉ là shortcut nhanh. Danh sách chính xác nằm ở `/admin/tournaments`.

**Dashboard có nút thao tác trực tiếp không?**  
Không — đây là trang xem số liệu và điều hướng. Mọi thao tác thực hiện ở module con.

**Tôi không thấy ô「Yêu cầu đổi deck」?**  
Chỉ quản trị viên mới thấy đủ 7 ô. BTC duyệt đổi deck trên tab **Điều hành** của từng giải.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin` |
| Route | `app/routes/admin._index.tsx` |
| Quyền | `requireOrganizerOrAdmin` |

### Mục đích

Trang tổng quan số liệu nhanh; admin thấy toàn nền tảng, organizer thấy khu vực BTC.

### Quy trình BE

#### Loader

```
1. requireOrganizerOrAdmin
2. getAdminDashboardStats(DB) — query COUNT:
   - users, tcg_cards (active), tournaments, ongoing tournaments
   - user_decks, pending registrations, pending deck_change_request
3. Trả { user, stats }
```

#### Action

Không có.

### Quy trình FE

```
1. AdminPageHeader — mô tả khác theo isAdmin(user.role)
2. Nếu admin:
   - AdminStatGrid 7 ô: Users, Thẻ, Giải, Decks, Giải đang chạy,
     Đăng ký chờ duyệt, Yêu cầu đổi deck
   - Mỗi ô có link tới module tương ứng
3. Nếu organizer:
   - Chỉ 2 ô: Giải của bạn, Giải đang chạy → link /admin/tournaments
```

### Lib

- `app/lib/admin.server.ts` — `getAdminDashboardStats`
- `app/lib/roles.ts` — `isAdmin`

### Ghi chú

Stats `totalTournaments` / `activeTournaments` hiện đếm **toàn hệ thống**, kể cả khi UI organizer ghi「Giải của bạn」.

## Liên kết

- [00-access-control.md](./00-access-control.md) — Phân quyền admin
- [12-tournaments-list.md](./12-tournaments-list.md) — Danh sách giải
- [17-deck-change-requests.md](./17-deck-change-requests.md) — Hàng đợi đổi deck (admin)
