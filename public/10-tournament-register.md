# Đăng ký & đổi deck giải

[← Mục lục](../README.md)

## URL & file

| URL | File |
|-----|------|
| `/tournaments/:id/register` | `tournaments.$tournamentId.register.tsx` |
| Action | Kế thừa `tournaments.$tournamentId.tsx` |

**Auth:** `requireUser` (action); loader parent dùng session optional.

## Mục đích

Người chơi nộp decklist, cập nhật trước giờ G, hoặc xin đổi deck sau khi bị khóa.

## Quy trình BE — UI state (loader)

```
buildPlayerDeckChangeUi({
  isLoggedIn, hasDecks, reg: myRegistration, tournament
}) → deckChangeUi:
  - phase: can_register | can_update | deck_locked | change_pending | ...
  - headline, description, requirements[]
  - canShowRegisterForm | canShowUpdateForm | canShowChangeRequestForm

deckNotice từ ?deck_notice= (popup success sau redirect)
```

## Quy trình BE — Action intents

| Intent | Lib | Điều kiện chính |
|--------|-----|-----------------|
| `register` | `submitTournamentDeckRegistration` | Chưa có reg; giải upcoming; chưa quá deadline |
| `update_deck` | Cùng hàm (existingReg) | Có reg; `deck_locked=0`; không pending change |
| `request_deck_change` | `submitDeckChangeRequest` | `deck_locked=1`; lý do ≥10 ký tự |

**Validation deck (official):** `validateOfficialDeckSubmission` — Standard 60 lá.

**Sau success:** redirect `/tournaments/:id/register?deck_notice=...`

## Quy trình 5 bước (người chơi ↔ BTC)

```
1. Đăng ký deck → status pending → BTC duyệt (admin)
2. BTC「Bắt đầu giải」→ deck_locked = 1
3. Gửi yêu cầu đổi + lý do (≥10 ký tự)
4. BTC duyệt mở khóa → chọn deck mới → update_deck → pending lại
5. BTC duyệt decklist; nếu giải ongoing → deck_locked = 1 lại
```

Chi tiết admin: [../admin/17-deck-change-requests.md](../admin/17-deck-change-requests.md)

## Quy trình FE

```
1. Khối「Quy trình / yêu cầu」— requirements[] từ server
2. Trạng thái: đăng ký, deck locked/unlocked
3. FormFeedbackDialog — error (actionData) + success (deckNotice)
4. Form register/update — select deck từ myDecks
5. Form request — textarea lý do (min 10 ký tự)
6. Master League — không form đăng ký (BTC chọn list)
```

## Master League

Không tự đăng ký. BTC thêm qua admin (`invite`, `auto_invite_top`).

## Lib

- `app/lib/tournament-deck-change.server.ts` — **source of truth**
- `app/lib/deck-builder/validation.ts`
- `app/lib/deck-parse.ts`

## Lỗi thường gặp (BE messages)

| Message | Nguyên nhân |
|---------|-------------|
| Giải đã khóa đăng ký | status ≠ upcoming (đăng ký mới) |
| Decklist đã khóa | Cần gửi request_deck_change |
| Đã quá hạn nộp deck | past deck_submission_deadline |
| Deck chưa hợp lệ Standard | validateOfficialDeckSubmission fail |
