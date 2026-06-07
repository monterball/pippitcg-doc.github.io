# Yêu cầu đổi deck (toàn nền tảng)

[← Mục lục](../README.md)

## Dành cho ai

Chủ yếu **quản trị viên** — hàng đợi tập trung mọi yêu cầu đổi decklist đang chờ trên **mọi giải**. **BTC** cũng duyệt được yêu cầu trên tab **Điều hành** giải của mình ([13-tournament-operate.md](./13-tournament-operate.md)).

## Hướng dẫn sử dụng

1. Vào `/admin/deck-change-requests` (menu admin — BTC thường không thấy mục này).
2. Đọc card **Quy trình đổi deck** (5 bước) ở đầu trang.
3. Bảng liệt kê: **Giải**, **Người chơi**, **Lý do** yêu cầu.
4. Với từng dòng:
   - **Duyệt** — mở khóa deck; player nộp deck mới trên trang đăng ký giải.
   - **Từ chối** — giữ khóa deck; player có thể gửi yêu cầu mới.
5. Theo dõi thông báo thành công/lỗi (`AdminAlert`) sau mỗi thao tác.

## Quy trình thao tác (5 bước)

1. Deck **khóa** khi BTC **Bắt đầu giải** (người đã được duyệt đăng ký).
2. Người chơi vào `/tournaments/:id/register` → gửi yêu cầu + **lý do ≥ 10 ký tự**.
3. BTC/Admin **Duyệt** yêu cầu → `deck_locked = 0`; player chọn deck mới → trạng thái **Chờ duyệt** lại.
4. BTC **Từ chối** → giữ khóa, xóa cờ yêu cầu; player có thể gửi lại.
5. BTC **Duyệt đăng ký** deck mới trong giải đang chạy → deck **khóa lại**.

## Lưu ý & câu hỏi thường gặp

**BTC duyệt ở đâu nếu không vào trang này?**  
Tab **Tổng quan** của giải — card「Yêu cầu đổi deck」.

**Duyệt yêu cầu có tự đổi deck không?**  
Không — chỉ **mở khóa**; player phải tự nộp decklist mới.

**Lý do quá ngắn?**  
Player không gửi được — tối thiểu 10 ký tự.

**Trước khi bắt đầu giải có đổi deck không?**  
Chưa khóa — player sửa deck đăng ký bình thường, không cần quy trình này.

**Hai nơi duyệt cùng lúc?**  
Cùng logic `resolveDeckChangeRequest` — tránh double-click.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin/deck-change-requests` |
| Route | `admin.deck-change-requests.tsx` |
| Quyền | **`requireAdmin`** (nav adminOnly) |

### Mục đích

Hàng đợi tập trung mọi yêu cầu đổi decklist đang chờ trên **mọi giải**. Organizer cũng duyệt được trên tab Điều hành giải của mình.

### Quy trình BE

#### Loader

```
listDeckChangeRequests(DB)
→ SELECT r.*, t.name, u.username
  WHERE deck_change_request = 1
  ORDER BY tournament_id DESC
```

#### Action

```
intent = approve | reject
+ tournament_id, user_id
→ resolveDeckChangeRequest(DB, tid, uid, action)
```

#### resolveDeckChangeRequest (lib)

| Action | UPDATE tournament_registrations |
|--------|--------------------------------|
| `approve` | deck_locked=0, deck_change_request=0, deck_change_reason=NULL |
| `reject` | deck_change_request=0, deck_change_reason=NULL (giữ deck_locked) |

### Quy trình FE (admin)

```
1. AdminPageHeader
2. Card「Quy trình đổi deck」— ADMIN_DECK_CHANGE_RULES (5 bước)
3. Bảng: Giải | Người chơi | Lý do | Duyệt / Từ chối
4. AdminAlert success/error
```

### Quy trình FE + BE (người chơi — public)

**Trang:** `/tournaments/:id/register`  
**Action:** `tournaments.$tournamentId.tsx` — intents `request_deck_change`, `update_deck`, `register`

```
Trạng thái deck_locked=1:
  → Form gửi lý do (≥10 ký tự)
  → submitDeckChangeRequest

BTC duyệt (admin hoặc organizer trên giải):
  → deck_locked=0

deck_locked=0:
  → Form chọn deck + intent update_deck
  → submitTournamentDeckRegistration → status=pending

BTC approve registration (giải ongoing):
  → deck_locked=1 lại
```

**UI player:** `deckChangeUi` từ `buildPlayerDeckChangeUi` — hiển thị headline, requirements, form đúng trạng thái.

### Quy trình 5 bước (ADMIN_DECK_CHANGE_RULES)

1. Deck khóa khi BTC **Bắt đầu giải** (người đã duyệt).
2. Người chơi gửi yêu cầu + lý do (≥10 ký tự) trên trang đăng ký.
3. **Duyệt** → mở khóa (`deck_locked=0`). Người chơi nộp deck mới → **Chờ duyệt**.
4. **Từ chối** → giữ khóa, xóa cờ; có thể gửi lại.
5. Sau khi duyệt decklist mới trong giải đang chạy → **khóa lại**.

### Lib

- `app/lib/tournament-deck-change.server.ts` — toàn bộ logic + messages
- `app/lib/admin.server.ts` — `listDeckChangeRequests`

## Liên kết

- [13-tournament-operate.md](./13-tournament-operate.md) — Duyệt trên giải
- [01-dashboard.md](./01-dashboard.md) — Thống kê yêu cầu chờ
