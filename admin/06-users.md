# Người dùng

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| List | `/admin/users` → `admin.users._index.tsx` |
| Detail | `/admin/users/:userId` → `admin.users.$userId.tsx` |
| Quyền | `requireAdmin` |

## Mục đích

Quản lý tài khoản: role, PPoints, rank, khóa/mở, đặt lại mật khẩu, xóa user.

## Quy trình BE

### Loader — list

```
listAdminUsers(DB, { q, page, limit })
→ SELECT users + rank_levels, COUNT total
```

### Action — list: xóa

```
intent = delete, user_id
→ deleteAdminUser:
  - DELETE registrations, standings, snapshots, elo_history, decks, sessions
  - NULL refs trong matches
  - DELETE users
```

### Loader — detail

```
getAdminUser(DB, userId)
```

### Action — detail

| Intent / default | BE |
|------------------|-----|
| `update` | `updateAdminUser` — full_name, role, current_elo; đổi ELO → INSERT elo_history + syncUserRank |
| `set_password` | `adminSetUserPassword` — hash password, xóa sessions |
| `disable` / `enable` | `setUserDisabled` — is_disabled |
| `delete` | `deleteAdminUser` |

**Role hợp lệ:** `player`, `organizer`, `admin`

## Quy trình FE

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

## Lib

- `app/lib/admin.server.ts`
- `app/lib/user-account.server.ts`
- `app/lib/rank.server.ts`
