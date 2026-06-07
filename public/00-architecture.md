# Kiến trúc trang công khai

[← Mục lục](../README.md)

## Dành cho ai

- **Khách truy cập** — chưa đăng nhập, xem trang chủ, giải đấu, deck công khai, bảng xếp hạng.
- **Người chơi đã đăng nhập** — dùng thêm profile, tạo deck, đăng ký giải, gửi yêu cầu D.O.A.
- **BTC / Quản trị viên** — sau đăng nhập thấy link **Quản trị** trên thanh menu, vào khu vực `/admin`.

## Hướng dẫn sử dụng

1. Mở website PIPPI TCG — mọi trang công khai dùng chung **thanh menu trên** và **chân trang** (footer).
2. Ở góc menu: bấm **Đăng nhập** hoặc **Đăng ký** nếu chưa có tài khoản.
3. Sau khi đăng nhập, menu hiển thị tên/avatar và link **Hồ sơ** (`/profile`).
4. Nếu tài khoản có quyền BTC hoặc quản trị, menu thêm link **Quản trị** → `/admin`.
5. Nội dung chính của từng trang nằm giữa menu và footer — cuộn xuống để xem đầy đủ.
6. Một số trang (đăng ký giải, tạo deck) yêu cầu đăng nhập — hệ thống tự chuyển về trang đăng nhập và quay lại sau khi xong.

## Quy trình thao tác

1. **Khách** — duyệt Trang chủ → Giải đấu / Deck công khai / Bảng xếp hạng mà không cần tài khoản.
2. **Đăng ký tài khoản** — `/register` → điền form → tự động đăng nhập → chuyển tới Hồ sơ.
3. **Người chơi** — từ menu vào Hồ sơ, Deck Builder, hoặc trang giải để tham gia.
4. **Đăng xuất** — bấm **Đăng xuất** trên menu (gửi form ẩn) → về Trang chủ, session bị xóa.
5. **BTC/Admin** — đăng nhập → **Quản trị** → làm việc trong khu admin (layout riêng, không dùng menu public).

## Lưu ý & câu hỏi thường gặp

**Tôi bị chuyển sang trang đăng nhập khi vào một link?**  
Trang đó yêu cầu tài khoản (ví dụ: tạo deck, đăng ký giải). Sau khi đăng nhập, bạn được đưa lại đúng trang ban đầu.

**Tôi không thấy link Quản trị?**  
Chỉ tài khoản BTC (`organizer`) hoặc quản trị (`admin`) mới thấy. Người chơi thường chỉ dùng khu vực công khai và `/profile`.

**Trang bảo trì xuất hiện thay vì nội dung?**  
Khi hệ thống bảo trì, bạn vào `/maintenance` — đây là trang độc lập, không qua layout thường.

**Ảnh đại diện hoặc tài nguyên không tải?**  
Ảnh avatar và asset media được phục vụ qua URL riêng (`/avatars/*`, `/api/asset/*`), không ảnh hưởng đến cách bạn duyệt trang HTML.

---

## Thông tin kỹ thuật (Developer)

### Layout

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

### Route ngoài layout

| Route | Lý do |
|-------|--------|
| `api/asset/*`, `avatars/*` | Trả binary, không HTML |
| `api/deck-cards` | JSON import deck |
| `api/.../deck-preview` | JSON preview deck giải/DOA |
| `robots.txt`, `sitemap.xml` | SEO |
| `maintenance` | Trang bảo trì độc lập |
| `/admin/*` | Layout admin riêng |

### Auth helpers

| Hàm | Hành vi |
|-----|---------|
| `getOptionalUser` | Trả user hoặc null — dùng loader public |
| `requireUser` | Chưa login → redirect `/login?returnTo=...` |
| `requireAdmin` | Chỉ admin — không dùng trên public thường |

### FE dùng chung

- `LegacyNavBar` — menu, đăng nhập, link admin
- `LegacyPageBanner` — banner nhiều trang marketing
- `FormFeedbackDialog` — popup lỗi/thành công form
- `AppDialogProvider` — bọc ở `root.tsx`

### Lib nền

- `app/lib/session.server.ts` — cookie session
- `app/lib/auth.server.ts`
- `app/lib/seo.ts` — meta tags

## Liên kết

- Đăng nhập / Đăng ký: [01-auth.md](./01-auth.md)
- Phân quyền admin: [../admin/00-access-control.md](../admin/00-access-control.md)
- Mục lục đầy đủ: [../README.md](../README.md)
