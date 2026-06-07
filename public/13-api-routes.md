# API & tiện ích

[← Mục lục](../README.md)

## Dành cho ai

- **Người chơi** — các API này chạy **ngầm** khi bạn dùng Deck Builder, đổi avatar, bật dark mode, tìm đối thủ D.O.A — bạn không cần gọi URL trực tiếp.
- **Developer / tích hợp** — tham khảo phần kỹ thuật bên dưới để hiểu endpoint, auth và payload.

## Hướng dẫn sử dụng

Các thao tác sau **tự gọi API** trong nền — bạn chỉ thao tác trên giao diện:

| Bạn làm trên website | API được gọi |
|----------------------|--------------|
| Tìm thẻ trong Deck Builder | `/api/deck-catalog` (cần đăng nhập) |
| Import deck (dán JSON/mã thẻ) | `/api/deck-cards` |
| Đổi ảnh đại diện trong Cài đặt | `/api/upload` |
| Bật/tắt giao diện sáng/tối trên menu | `/api/theme` |
| Tìm đối thủ form D.O.A | `/api/profile/doa-opponents` |
| Xem deck giải/DOA (preview JSON) | `/api/tournaments/.../deck-preview`, `/api/doa/.../deck-preview` |

### Lưu ý khi dùng giao diện

1. **Deck Builder** — nếu tìm thẻ không ra kết quả, kiểm tra đã đăng nhập; catalog search yêu cầu session.
2. **Import deck** — dán list trong modal Import; lỗi thẻ không tìm thấy hiện ngay trên builder.
3. **Avatar** — chọn ảnh nhỏ, đúng định dạng; upload xong avatar header đổi ngay.
4. **Theme** — toggle trên NavBar, trang không cần tải lại toàn bộ.

## Quy trình thao tác

1. Người chơi thao tác bình thường trên UI — trình duyệt gọi API tương ứng.
2. Nếu session hết hạn — API cần đăng nhập trả lỗi → UI chuyển về `/login?returnTo=...`.
3. Developer debug — mở DevTools → tab Network, lọc `/api/` khi tái hiện thao tác trên UI.

## Lưu ý & câu hỏi thường gặp

**Tôi có cần bookmark `/api/...` không?**  
Không — đây là endpoint phục vụ ứng dụng web, không phải trang người dùng mở trực tiếp.

**Gọi `/api/deck-catalog` báo 401?**  
Chưa đăng nhập — đăng nhập rồi mở lại Deck Builder.

**Import `/api/deck-cards` trả thiếu thẻ?**  
Mã thẻ chưa có trong catalog; response có danh sách `missing[]` cho developer, UI builder hiển thị tương ứng.

**Ảnh avatar / asset URL lạ?**  
Media qua `/avatars/*` và `/api/asset/*` — CDN/proxy R2, tách khỏi layout HTML chính.

**Admin API?**  
`/api/admin/*` chỉ dành cho khu quản trị (ví dụ form D.O.A admin), không dùng trên trang public.

---

## Thông tin kỹ thuật (Developer)

### Resource routes (ngoài layout HTML)

| URL | File | Auth | Mục đích |
|-----|------|------|----------|
| `/api/deck-cards` | `api.deck-cards.tsx` | Public | Resolve import JSON/codes → catalog lines |
| `/api/deck-catalog` | `api.deck-catalog.tsx` | `requireUser` | Search thẻ trong deck builder |
| `/api/tournaments/:tid/players/:uid/deck-preview` | `api.tournaments...deck-preview.tsx` | Public | JSON deck snapshot giải |
| `/api/doa/:cid/players/:uid/deck-preview` | `api.doa...deck-preview.tsx` | Public | JSON deck D.O.A |
| `/api/profile/doa-opponents` | `api.profile.doa-opponents.tsx` | `requireUser` | Search user cho form D.O.A |
| `/api/admin/doa/player-decks` | `api.admin.doa.player-decks.tsx` | Admin | Deck list theo VPTC (admin form) |
| `/api/asset/*` | `api.asset.$.tsx` | Public | Proxy/serve R2 assets |
| `/avatars/*` | `avatars.$.tsx` | Public | Avatar URLs |

### Routes trong layout

| URL | File | Auth | Mục đích |
|-----|------|------|----------|
| `/api/theme` | `api.theme.tsx` | Public | POST dark/light → cookie |
| `/api/upload` | `api.upload.tsx` | Session | Upload avatar → R2 + UPDATE users |

### Quy trình BE — `/api/deck-cards`

```
GET ?json=... hoặc ?codes=code1,code2
→ resolveDeckImportJson / parse codes
→ JOIN tcg_cards
→ JSON { lines, missing[] }
```

Dùng bởi deck builder import paste.

### Quy trình BE — `/api/deck-catalog`

```
requireUser
GET set_id, era_id, q, page, supertype
→ listCatalogCardsPage
→ JSON paginated cards
```

### Quy trình BE — deck-preview

```
Load tournament or DOA deck snapshot for player
→ JSON rows for DeckViewPanel client fetch (nếu dùng)
```

### Quy trình BE — `/api/upload`

```
1. requireUser (session)
2. Validate file type/size
3. Put R2 ASSETS_BUCKET
4. UPDATE users.avatar_url
→ JSON { url }
```

Profile setting tab gọi từ client.

### Quy trình BE — `/api/theme`

```
POST theme=dark|light
→ Set cookie theme preference
→ used by root loader
```

### Quy trình FE

```
Deck builder: fetcher → /api/deck-catalog khi search
Import modal: fetch → /api/deck-cards
Profile avatar: FormData POST /api/upload
NavBar theme toggle: POST /api/theme
```

### Lib

- `app/lib/deck-import.server.ts`
- `app/lib/cards.server.ts`
- `app/lib/tournament-deck-preview.server.ts`
- `app/lib/media-url.ts`

## Liên kết

- Deck builder: [03-deck-builder.md](./03-deck-builder.md)
- Profile setting: [04-profile.md](./04-profile.md)
- Kiến trúc route ngoài layout: [00-architecture.md](./00-architecture.md)
