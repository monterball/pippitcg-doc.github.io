# Yêu cầu đổi deck (toàn nền tảng)

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL | `/admin/deck-change-requests` |
| Route | `admin.deck-change-requests.tsx` |
| Quyền | **`requireAdmin`** (nav adminOnly) |

## Mục đích

Hàng đợi tập trung mọi yêu cầu đổi decklist đang chờ trên **mọi giải**. Organizer cũng duyệt được trên tab Điều hành giải của mình.

## Quy trình BE

### Loader

```
listDeckChangeRequests(DB)
→ SELECT r.*, t.name, u.username
  WHERE deck_change_request = 1
  ORDER BY tournament_id DESC
```

### Action

```
intent = approve | reject
+ tournament_id, user_id
→ resolveDeckChangeRequest(DB, tid, uid, action)
```

### resolveDeckChangeRequest (lib)

| Action | UPDATE tournament_registrations |
|--------|--------------------------------|
| `approve` | deck_locked=0, deck_change_request=0, deck_change_reason=NULL |
| `reject` | deck_change_request=0, deck_change_reason=NULL (giữ deck_locked) |

## Quy trình FE (admin)

```
1. AdminPageHeader
2. Card「Quy trình đổi deck」— ADMIN_DECK_CHANGE_RULES (5 bước)
3. Bảng: Giải | Người chơi | Lý do | Duyệt / Từ chối
4. AdminAlert success/error
```

## Quy trình FE + BE (người chơi — public)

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

## Quy trình 5 bước (ADMIN_DECK_CHANGE_RULES)

1. Deck khóa khi BTC **Bắt đầu giải** (người đã duyệt).
2. Người chơi gửi yêu cầu + lý do (≥10 ký tự) trên trang đăng ký.
3. **Duyệt** → mở khóa (`deck_locked=0`). Người chơi nộp deck mới → **Chờ duyệt**.
4. **Từ chối** → giữ khóa, xóa cờ; có thể gửi lại.
5. Sau khi duyệt decklist mới trong giải đang chạy → **khóa lại**.

## Lib

- `app/lib/tournament-deck-change.server.ts` — toàn bộ logic + messages
- `app/lib/admin.server.ts` — `listDeckChangeRequests`

## Liên kết

- Duyệt trên giải: [13-tournament-operate.md](./13-tournament-operate.md)
