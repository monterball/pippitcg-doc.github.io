# Người dùng

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — quản lý tài khoản người chơi/BTC: vai trò, PPoints, rank, khóa/mở tài khoản, đặt lại mật khẩu, xóa user.

## Hướng dẫn sử dụng

1. Vào `/admin/users`.
2. **Tìm user**: gõ username, email hoặc VPTC ID vào ô tìm kiếm.
3. Bấm vào user trong bảng để mở **trang chi tiết** `/admin/users/:userId`.
4. **Trên trang chi tiết**:
   - Sửa **Họ tên**, **Vai trò** (player / organizer / admin), **PPoints (ELO)** → **Lưu**.
   - **Đặt mật khẩu mới** — form riêng; user sẽ bị đăng xuất mọi phiên.
   - **Khóa tài khoản** (Disable) hoặc **Mở khóa** (Enable).
   - **Xóa user** — chỉ khi chắc chắn; thao tác không hoàn tác dễ dàng.
5. **Xóa nhanh từ list**: nút xóa trên bảng (có hộp xác nhận).

## Quy trình thao tác

1. **Cấp quyền BTC**: tìm user → đổi role thành **organizer** → Lưu.
2. **Xử lý khiếu nại PPoints**: chỉnh `current_elo` trên trang chi tiết — hệ thống ghi `elo_history` và sync rank.
3. **Tài khoản bị hack / quên mật khẩu**: đặt mật khẩu mới + khuyên user đổi lại sau khi đăng nhập.
4. **Vi phạm**: Disable trước; xóa chỉ khi cần gỡ hoàn toàn khỏi hệ thống.

## Lưu ý & câu hỏi thường gặp

**Đổi PPoints có ảnh hưởng rank không?**  
Có — hệ thống tự sync rank theo bậc đã cấu hình ([07-rank-ppoints.md](./07-rank-ppoints.md)).

**Xóa user có xóa deck/giải không?**  
Xóa user dọn registrations, decks, sessions… và NULL ref trong matches — **cẩn trọng** với lịch sử giải.

**Ai được set role admin?**  
Chỉ admin hiện tại — không tự phong qua UI public.

**Disable vs xóa?**  
Disable giữ dữ liệu, chặn đăng nhập; xóa gỡ vĩnh viễn.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| List | `/admin/users` → `admin.users._index.tsx` |
| Detail | `/admin/users/:userId` → `admin.users.$userId.tsx` |
| Quyền | `requireAdmin` |

### Mục đích

Quản lý tài khoản: role, PPoints, rank, khóa/mở, đặt lại mật khẩu, xóa user.

### Quy trình BE

#### Loader — list

```
listAdminUsers(DB, { q, page, limit })
→ SELECT users + rank_levels, COUNT total
```

#### Action — list: xóa

```
intent = delete, user_id
→ deleteAdminUser:
  - DELETE registrations, standings, snapshots, elo_history, decks, sessions
  - NULL refs trong matches
  - DELETE users
```

#### Loader — detail

```
getAdminUser(DB, userId)
```

#### Action — detail

| Intent / default | BE |
|------------------|-----|
| `update` | `updateAdminUser` — full_name, role, current_elo; đổi ELO → INSERT elo_history + syncUserRank |
| `set_password` | `adminSetUserPassword` — hash password, xóa sessions |
| `disable` / `enable` | `setUserDisabled` — is_disabled |
| `delete` | `deleteAdminUser` |

**Role hợp lệ:** `player`, `organizer`, `admin`

### Quy trình FE

```
List:
1. Ô search username/email/vptc_id
2. Bảng user + phân trang
3. Link chi tiết, nút xóa (useConfirmSubmit)

Detail:
1. Form sửa thông tin + dropdown role
2. Form đặt mật khẩu mới
3. Nút disable/enable, xóa
4. AdminAlert popup lỗi/thành công
```

### Lib

- `app/lib/admin.server.ts`
- `app/lib/user-account.server.ts`
- `app/lib/rank.server.ts`

## Liên kết

- [07-rank-ppoints.md](./07-rank-ppoints.md) — Cấu hình bậc rank
- [00-access-control.md](./00-access-control.md) — Vai trò organizer vs admin
