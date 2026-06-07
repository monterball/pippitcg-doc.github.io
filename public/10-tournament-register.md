# Đăng ký & đổi deck giải

[← Mục lục](../README.md)

## Dành cho ai

- **Người chơi đã đăng nhập** — nộp decklist khi đăng ký giải, cập nhật deck trước khi BTC khóa, hoặc gửi yêu cầu đổi deck sau khi bị khóa.
- **Không áp dụng Master League** — giải Master do BTC mời trực tiếp, không có form tự đăng ký.

## Hướng dẫn sử dụng

1. Mở giải → bấm **Đăng ký** hoặc vào `/tournaments/:id/register`.
2. Đọc khối **Quy trình / yêu cầu** — server hiển thị đúng giai đoạn bạn đang ở.
3. Theo trạng thái hiện tại:

### Đăng ký lần đầu

1. Form hiện khi giải **sắp diễn ra**, chưa quá hạn nộp deck, bạn chưa có đăng ký.
2. Chọn **deck đã lưu** từ dropdown (tạo trước tại [03-deck-builder.md](./03-deck-builder.md)).
3. Deck phải **hợp lệ Standard 60 lá**.
4. Bấm **Đăng ký** → trạng thái **Chờ duyệt** — chờ BTC duyệt trên admin.

### Cập nhật deck (chưa khóa)

1. Khi BTC chưa khóa deck (`deck_locked=0`) và không có yêu cầu đổi đang chờ.
2. Chọn deck khác → **Cập nhật** → lại chờ duyệt.

### Yêu cầu đổi deck (đã khóa)

1. Sau khi BTC **Bắt đầu giải**, decklist thường bị khóa.
2. Điền **lý do đổi deck** (tối thiểu 10 ký tự) → **Gửi yêu cầu**.
3. BTC duyệt yêu cầu → mở khóa tạm → bạn chọn deck mới → cập nhật → chờ duyệt lại.
4. Nếu giải đang diễn ra, sau khi duyệt deck mới BTC có thể khóa lại.

4. Thông báo thành công/lỗi hiện qua hộp thoại trên trang (kể cả sau redirect `?deck_notice=`).

## Quy trình thao tác

1. **Bạn:** Tạo deck Standard trong Profile → vào trang Đăng ký → chọn deck → gửi.
2. **BTC:** Duyệt đăng ký trên admin ([../admin/13-tournament-operate.md](../admin/13-tournament-operate.md)).
3. **BTC:** Bấm **Bắt đầu giải** → deck khóa — bạn không đổi trực tiếp được nữa.
4. **Bạn (nếu cần):** Gửi yêu cầu đổi + lý do ≥10 ký tự.
5. **BTC:** Duyệt yêu cầu ([../admin/17-deck-change-requests.md](../admin/17-deck-change-requests.md)) → bạn cập nhật deck mới → BTC duyệt decklist.
6. Thi đấu — deck tại giải là bản snapshot đã duyệt.

## Lưu ý & câu hỏi thường gặp

| Thông báo | Ý nghĩa / Cách xử lý |
|-----------|----------------------|
| Giải đã khóa đăng ký | Giải không còn trạng thái upcoming — không đăng ký mới được. |
| Decklist đã khóa | Phải dùng form **Yêu cầu đổi deck**, không cập nhật trực tiếp. |
| Đã quá hạn nộp deck | Qua `deck_submission_deadline` — liên hệ BTC. |
| Deck chưa hợp lệ Standard | Sửa deck trong builder → Kiểm tra format → lưu → thử lại. |
| Đã có yêu cầu đổi đang chờ | Chờ BTC xử lý trước khi gửi thêm. |

**Master League?**  
Không có form — BTC thêm người chơi qua admin (`invite`, `auto_invite_top`).

**Tôi không thấy deck trong dropdown?**  
Chỉ deck đã lưu trong tài khoản; tạo mới tại `/decks/new` trước.

**Sửa deck trong Profile có tự đổi deck giải không?**  
Không — phải cập nhật qua trang Đăng ký (khi được phép) hoặc quy trình yêu cầu đổi deck.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| URL | File |
|-----|------|
| `/tournaments/:id/register` | `tournaments.$tournamentId.register.tsx` |
| Action | Kế thừa `tournaments.$tournamentId.tsx` |

**Auth:** `requireUser` (action); loader parent dùng session optional.

### Mục đích

Người chơi nộp decklist, cập nhật trước giờ G, hoặc xin đổi deck sau khi bị khóa.

### Quy trình BE — UI state (loader)

```
buildPlayerDeckChangeUi({
  isLoggedIn, hasDecks, reg: myRegistration, tournament
}) → deckChangeUi:
  - phase: can_register | can_update | deck_locked | change_pending | ...
  - headline, description, requirements[]
  - canShowRegisterForm | canShowUpdateForm | canShowChangeRequestForm

deckNotice từ ?deck_notice= (popup success sau redirect)
```

### Quy trình BE — Action intents

| Intent | Lib | Điều kiện chính |
|--------|-----|-----------------|
| `register` | `submitTournamentDeckRegistration` | Chưa có reg; giải upcoming; chưa quá deadline |
| `update_deck` | Cùng hàm (existingReg) | Có reg; `deck_locked=0`; không pending change |
| `request_deck_change` | `submitDeckChangeRequest` | `deck_locked=1`; lý do ≥10 ký tự |

**Validation deck (official):** `validateOfficialDeckSubmission` — Standard 60 lá.

**Sau success:** redirect `/tournaments/:id/register?deck_notice=...`

### Quy trình 5 bước (người chơi ↔ BTC)

```
1. Đăng ký deck → status pending → BTC duyệt (admin)
2. BTC「Bắt đầu giải」→ deck_locked = 1
3. Gửi yêu cầu đổi + lý do (≥10 ký tự)
4. BTC duyệt mở khóa → chọn deck mới → update_deck → pending lại
5. BTC duyệt decklist; nếu giải ongoing → deck_locked = 1 lại
```

Chi tiết admin: [../admin/17-deck-change-requests.md](../admin/17-deck-change-requests.md)

### Quy trình FE

```
1. Khối「Quy trình / yêu cầu」— requirements[] từ server
2. Trạng thái: đăng ký, deck locked/unlocked
3. FormFeedbackDialog — error (actionData) + success (deckNotice)
4. Form register/update — select deck từ myDecks
5. Form request — textarea lý do (min 10 ký tự)
6. Master League — không form đăng ký (BTC chọn list)
```

### Master League

Không tự đăng ký. BTC thêm qua admin (`invite`, `auto_invite_top`).

### Lib

- `app/lib/tournament-deck-change.server.ts` — **source of truth**
- `app/lib/deck-builder/validation.ts`
- `app/lib/deck-parse.ts`

### Lỗi thường gặp (BE messages)

| Message | Nguyên nhân |
|---------|-------------|
| Giải đã khóa đăng ký | status ≠ upcoming (đăng ký mới) |
| Decklist đã khóa | Cần gửi request_deck_change |
| Đã quá hạn nộp deck | past deck_submission_deadline |
| Deck chưa hợp lệ Standard | validateOfficialDeckSubmission fail |

## Liên kết

- Tạo deck: [03-deck-builder.md](./03-deck-builder.md)
- Chi tiết giải: [09-tournament-detail.md](./09-tournament-detail.md)
- Admin duyệt đổi deck: [../admin/17-deck-change-requests.md](../admin/17-deck-change-requests.md)
