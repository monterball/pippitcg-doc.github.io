# Phân quyền & kiến trúc Admin

[← Mục lục](../README.md)

## Dành cho ai

Tài liệu này dành cho **BTC (organizer)** và **quản trị viên nền tảng (admin)** — giúp hiểu ai vào được khu vực `/admin`, thấy menu gì, và vì sao đôi khi bị từ chối truy cập.

## Hướng dẫn sử dụng

1. Đăng nhập tài khoản có vai trò **BTC** hoặc **Quản trị** trên website.
2. Mở menu hoặc truy cập trực tiếp `/admin`.
3. Quan sát **sidebar bên trái** — đây là danh sách chức năng bạn được phép dùng.
4. Nếu bạn là **BTC**: chỉ thấy **Dashboard** và **Điều hành giải** (tạo/xử lý giải của mình).
5. Nếu bạn là **Quản trị**: thấy thêm Catalog, Cộng đồng, toàn bộ Giải đấu, Competition, FAQ, Blog, v.v.
6. Bấm vào mục menu để vào module tương ứng. Nếu gõ URL module không có trong menu → có thể bị **403 Forbidden**.

## Quy trình thao tác

1. **Người chơi thường** không vào được `/admin` — sẽ bị chuyển về trang profile với thông báo cấm.
2. **Chưa đăng nhập** → hệ thống chuyển về `/login` và quay lại trang admin sau khi đăng nhập.
3. **BTC** chỉ quản lý giải do chính mình tạo (duyệt đăng ký, pairing, kết quả…).
4. **Quản trị** có quyền trên mọi giải và toàn bộ cấu hình nền tảng.
5. Menu ẩn link không có quyền — **không có nghĩa** URL đó an toàn; hệ thống vẫn chặn ở phía server nếu ai đó gõ trực tiếp.

## Lưu ý & câu hỏi thường gặp

**Tôi là BTC nhưng không thấy mục Catalog / Users?**  
Đúng thiết kế — các mục đó chỉ dành cho quản trị viên. Liên hệ admin nền tảng nếu cần thay đổi dữ liệu catalog hoặc tài khoản.

**Tôi gõ URL `/admin/users` nhưng bị 403?**  
Bạn không có quyền admin. Dùng các mục hiển thị trong sidebar.

**Làm sao biết mình là BTC hay admin?**  
Vào **Profile** hoặc xem mô tả trên Dashboard — admin thấy nhiều thẻ thống kê và menu hơn BTC.

**BTC có xem được giải của BTC khác không?**  
Không — chỉ admin mới thấy và điều hành mọi giải.

---

## Thông tin kỹ thuật (Developer)

### Mục đích

Xác định ai vào được `/admin`, menu hiển thị gì, và guard BE trên từng route.

### File liên quan

| Layer | File |
|-------|------|
| Layout | `app/routes/admin.tsx` |
| Sidebar | `app/components/admin/AdminShell.tsx` |
| Auth | `app/lib/auth.server.ts`, `app/lib/roles.ts` |
| Route map | `app/routes.ts` |

### Role

| Role | Mô tả |
|------|--------|
| `player` | Người chơi thường — không vào admin |
| `organizer` | BTC — tạo/điều hành giải của mình |
| `admin` | Quản trị nền tảng — full quyền |

### Quy trình BE — vào admin

```
1. User truy cập /admin/*
2. admin.tsx loader gọi requireOrganizerOrAdmin(request, env)
3. Nếu chưa login → redirect /login?returnTo=...
4. Nếu role = player → redirect /profile?admin=forbidden
5. Trả user → AdminShell render Outlet
```

### Quy trình FE — menu sidebar

```
1. AdminShell nhận user từ loader
2. showAll = isAdmin(user.role)
3. NAV_GROUPS lọc:
   - group.adminOnly → ẩn nếu !showAll
   - item.adminOnly → ẩn nếu !showAll
4. Organizer chỉ thấy: Dashboard, Điều hành giải
5. Admin thấy: Catalog, Cộng đồng, toàn bộ Giải đấu, Competition
```

### Helper BE

| Hàm | Điều kiện | Dùng khi |
|-----|-----------|----------|
| `requireOrganizerOrAdmin` | role ∈ {organizer, admin} | Layout admin, dashboard, tournaments |
| `requireAdmin` | role = admin | Catalog, users, FAQ, … |
| `canManageTournament(user, organizerId)` | admin HOẶC user.id = organizerId | Chi tiết giải `/admin/tournaments/:id` |

### Lưu ý bảo mật

- Nav `adminOnly` **chỉ ẩn link** — route vẫn phải gọi `requireAdmin` hoặc check `isAdmin` trong loader/action.
- Organizer gõ trực tiếp URL admin-only → **403 Forbidden**.

## Liên kết

- [01-dashboard.md](./01-dashboard.md) — Trang tổng quan sau khi vào admin
- [12-tournaments-list.md](./12-tournaments-list.md) — BTC tạo và quản lý giải
