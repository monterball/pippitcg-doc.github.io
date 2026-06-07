# Giải đấu — Điều hành (tab Tổng quan)

[← Mục lục](../README.md)

## Dành cho ai

**BTC** của giải và **quản trị viên** — vận hành toàn bộ vòng đời giải: duyệt đăng ký, bắt đầu, pairing, nhập kết quả, top cut, kết thúc, mời Master, duyệt đổi deck.

## Hướng dẫn sử dụng

1. Từ `/admin/tournaments`, bấm **Điều hành** trên giải cần xử lý → `/admin/tournaments/:id`.
2. Tab **Tổng quan** (mặc định) gồm các thẻ thao tác — chỉ hiện khi phù hợp trạng thái giải:
   - **Quy trình đổi deck** — đọc quy tắc 5 bước khi giải đang chạy hoặc có yêu cầu.
   - **Bắt đầu giải** — khi giải **Sắp diễn ra**: snapshot deck, khóa deck người đã duyệt, chuyển sang đang thi đấu.
   - **Mời tuyển thủ Master** — giải Master upcoming: mời thủ công hoặc auto top PPoints.
   - **Vận hành vòng đấu** — khi **Đang diễn ra**: Pair vòng mới, Cut top, Kết thúc giải.
3. **Danh sách đăng ký**: duyệt (**Duyệt**) các đơn **Chờ duyệt**; xem badge trạng thái từng người.
4. **Yêu cầu đổi deck**: đọc lý do → **Duyệt** (mở khóa deck) hoặc **Từ chối**.
5. **Nhập kết quả trận**: form từng trận **pending** — chọn người thắng, điểm game nếu có → Gửi.
6. **Phạt ELO Master** (nếu tier Master): form phạt khi báo hủy muộn.
7. Dùng tab **Lịch sử vòng loại**, **Lịch sử chung kết**, **Bảng điểm** để xem read-only (khi đã có dữ liệu).

## Quy trình thao tác

1. **Trước giờ G**: duyệt hết đăng ký hợp lệ; từ chối/giữ pending tùy chính sách.
2. **Bắt đầu giải** — không hoàn tác dễ; đảm bảo danh sách final.
3. **Swiss**: lặp **Pair vòng** → players đấu → **Nhập kết quả** từng trận pending → xem **Bảng điểm**.
4. **Swiss + top cut**: sau đủ vòng Swiss → **Cut top N** → pairing bracket → nhập kết quả bracket.
5. **Loại trực tiếp**: pair/nhập kết quả theo bracket.
6. **Kết thúc giải** — trao PPoints theo tier (nếu có scoring).
7. **Đổi deck giữa giải**: duyệt yêu cầu → player nộp deck mới → duyệt đăng ký lại → deck khóa lại.

## Lưu ý & câu hỏi thường gặp

**Bấm Bắt đầu giải khi còn pending?**  
Có thể — chỉ người **approved** bị snapshot/khóa deck; nên duyệt trước G.

**Không thấy nút Pair?**  
Giải phải **ongoing** và cấu trúc hỗ trợ Swiss/bracket.

**Nhập sai kết quả?**  
Sửa lại form trận đó nếu còn pending; nếu đã completed cần quy trình sửa tùy policy (liên hệ dev nếu không có UI sửa).

**Duyệt đổi deck ở đâu nữa?**  
Admin có thêm hàng đợi tại [17-deck-change-requests.md](./17-deck-change-requests.md).

**Tab lịch sử không hiện?**  
Tab chỉ xuất hiện khi đã có trận Swiss / bracket / standings tương ứng.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin/tournaments/:tournamentId` |
| Route layout | `admin.tournaments.$tournamentId.tsx` |
| Tab UI | `admin.tournaments.$tournamentId._index.tsx` |
| Quyền | `requireOrganizerOrAdmin` + `canManageTournament(user, organizer_id)` |

### Mục đích

Vận hành vòng đời giải: duyệt đăng ký, bắt đầu giải, pairing, nhập kết quả, top cut, kết thúc, Master invite, **duyệt đổi deck**.

### Quy trình BE — Loader (layout)

```
1. Load tournament meta (status, phase, structure_mode, top_cut_size, event_tier, ...)
2. canManageTournament → 403 nếu không phải BTC/admin
3. registrations (user_id, status, deck_change_*, invite_type, username)
4. matches + standings
5. getCompetitionSettingsMap, loadTournamentPlayerDeckMap
6. Derived: swissMatchHistory, bracketTree, flags hasSwiss/hasBracket/hasStandings
7. adminNotice từ ?admin_notice= (popup success)
```

### Quy trình BE — Action intents

| Intent | Điều kiện | DB / lib |
|--------|-----------|----------|
| `approve` | registration pending | UPDATE status='approved'; nếu giải **ongoing** → `deck_locked=1` |
| `deck_change_approve` | deck_change_request=1 | `resolveDeckChangeRequest(approve)` → deck_locked=0, xóa cờ |
| `deck_change_reject` | deck_change_request=1 | `resolveDeckChangeRequest(reject)` → giữ lock, xóa cờ |
| `start` | status upcoming | `snapshotDecksForTournament`, `initStandings`, status=ongoing, phase swiss/top_cut, lock deck approved |
| `pair` | status ongoing | `pairNextRound` → INSERT matches |
| `cut` | phase swiss + swiss_then_top_cut | `cutToTopN` → top cut matches |
| `report` | match pending | UPDATE matches result/scores; `recomputeStandings` |
| `finish` | status ongoing | status=finished; `applyTierAwards` (PPoints) |
| `invite` | Master upcoming | UPSERT registration + tournament_invites |
| `auto_invite_top` | Master | Top N PPoints → bulk invite (config master_auto_slots) |
| `penalty` | Master | `applyPenaltyElo` |

### Quy trình FE — tab Điều hành

```
1. AdminPageHeader + AdminTournamentTabs
2. FormFeedbackDialog — admin_notice success
3. Card「Quy trình đổi deck」— ADMIN_DECK_CHANGE_RULES (khi ongoing hoặc có yêu cầu)
4. Card「Bắt đầu giải」— nếu upcoming
5. Card「Mời tuyển thủ Master」— nếu master + upcoming
6. Card「Vận hành vòng đấu」— pair / cut / finish nếu ongoing
7. Danh sách đăng ký — badge trạng thái, nút Duyệt pending
8. Card「Yêu cầu đổi deck」— lý do + Duyệt/Từ chối
9. Form nhập kết quả từng trận pending (AdminMatchCard)
10. Form phạt ELO Master (nếu tier master)
```

### Luồng đổi deck (tóm tắt)

```
Player (deck locked) → request + lý do ≥10 ký tự
  → deck_change_request=1

BTC duyệt (intent deck_change_approve)
  → deck_locked=0

Player → update_deck trên /tournaments/:id/register
  → status=pending

BTC approve registration
  → nếu ongoing: deck_locked=1 lại
```

Chi tiết: [17-deck-change-requests.md](./17-deck-change-requests.md)  
Lib: `app/lib/tournament-deck-change.server.ts`

### Luồng vòng đời giải

```mermaid
stateDiagram-v2
  [*] --> upcoming: Tạo giải
  upcoming --> ongoing: start (snapshot + lock deck)
  ongoing --> ongoing: pair / report / cut
  ongoing --> finished: finish (+ PPoints)
```

### Lib chính

- `tournament.server.ts` — snapshot, initStandings
- `tournament-structure.server.ts` — pair, cut
- `standings.server.ts` — recompute
- `tournament-awards.server.ts` — finish awards
- `tournament-deck-change.server.ts` — đổi deck
- `tournament-deck-snapshot.server.ts` — deck map
- `competition-settings.server.ts` — config Master

## Liên kết

- [12-tournaments-list.md](./12-tournaments-list.md) — Tạo giải
- [14-tournament-matches.md](./14-tournament-matches.md) — Lịch sử vòng loại
- [15-tournament-brackets.md](./15-tournament-brackets.md) — Lịch sử chung kết
- [16-tournament-standings.md](./16-tournament-standings.md) — Bảng điểm
- [17-deck-change-requests.md](./17-deck-change-requests.md) — Hàng đợi đổi deck (admin)
