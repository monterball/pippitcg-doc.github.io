# Chi tiết giải đấu (tabs)

[← Mục lục](../README.md)

## Dành cho ai

- **Khách** — xem thông tin giải, danh sách người tham gia, kết quả, deck (khi công khai).
- **Người chơi đã đăng ký** — theo dõi trạng thái, bảng điểm, lịch đấu, deck snapshot của mình và đối thủ.
- **Người chơi chưa đăng ký** — đọc mô tả giải và bấm **Đăng ký** nếu giải còn mở.

## Hướng dẫn sử dụng

### Header giải

1. Mở `/tournaments/:id` từ hub hoặc link trực tiếp.
2. Đọc tên giải, BTC, địa điểm, format, hạn nộp deck.
3. Nếu giải **sắp diễn ra** (không phải Master League) — bấm **Đăng ký** → `/tournaments/:id/register`.

### Tab Tổng quan

1. Mô tả giải (HTML), lịch trình, quy định format.
2. Thẻ BTC và thông tin liên hệ (nếu có).

### Tab Người tham gia

1. Danh sách người đã được duyệt (và có thể pending tùy chính sách giải).
2. Xem archetype thumbnail từng người.
3. Bấm tên hoặc **Xem deck** → `/tournaments/:id/players/:uid/deck`.

### Tab Bảng xếp hạng (Standings)

1. Hiện khi giải đã có điểm Swiss — hạng, điểm, OPW%, GW%.
2. Theo dõi vị trí của bạn giữa các vòng.

### Tab Vòng loại (Matches)

1. Hiện khi có trận Swiss — bảng từng vòng: bạn đấu ai, bàn số, kết quả.
2. Tìm trận của mình theo tên hoặc vòng.

### Tab Chung kết (Brackets)

1. Hiện khi có nhánh loại trực tiếp — sơ đồ Top 8 / Top 4.
2. Bấm từng ô để xem chi tiết cặp đấu (nếu UI hỗ trợ).

### Tab Người chiến thắng

1. Hiện sau khi có nhà vô địch — podium Top 1–2–3, ảnh/avatar.

### Xem & in deck tại giải

1. Từ tab Người tham gia hoặc link deck → trang read-only deck snapshot lúc đăng ký.
2. **In deck** (`/tournaments/:id/deck/print` hoặc print từ trang deck người chơi) — bảng SET/SỐ cho check giấy.

## Quy trình thao tác

1. Tìm giải trên hub → mở Tổng quan → đọc format và deadline.
2. (Chưa đăng ký) Đăng nhập → Đăng ký → chọn deck → chờ BTC duyệt.
3. Ngày giải — mở tab **Vòng loại** xem pairing; sau mỗi vòng xem **Standings**.
4. Vào vòng knock-out — theo dõi tab **Chung kết**.
5. Sau giải — **Người chiến thắng**, xem deck top cut trên tab Người tham gia.

## Lưu ý & câu hỏi thường gặp

**Không thấy tab Vòng loại / Chung kết?**  
Tab chỉ hiện khi BTC đã tạo trận tương ứng — giải mới tạo có thể chỉ có Tổng quan và Người tham gia.

**Deck tôi thấy khác deck trong builder?**  
Tại giải hiển thị **snapshot** lúc đăng ký/duyệt, không tự cập nhật khi bạn sửa deck trong Profile.

**Master League không có nút Đăng ký?**  
Đúng — BTC chọn danh sách tham gia; xem [10-tournament-register.md](./10-tournament-register.md).

**Tôi chưa đăng nhập có xem deck người khác không?**  
Có, nếu BTC cho phép công khai deck giải; trang deck là read-only.

---

## Thông tin kỹ thuật (Developer)

### URL & file

**Layout:** `app/routes/tournaments.$tournamentId.tsx` — loader **public**, action **`requireUser`**

| Tab | URL | File |
|-----|-----|------|
| Tổng quan | `/tournaments/:id` | `_index.tsx` |
| Người tham gia | `.../participants` | `participants.tsx` |
| Bảng xếp hạng | `.../standings` | `standings.tsx` |
| Vòng loại | `.../matches` | `matches.tsx` |
| Chung kết | `.../brackets` | `brackets.tsx` |
| Người chiến thắng | `.../winner` | `winner.tsx` |
| Xem deck người chơi | `.../players/:uid/deck` | `players.$userId.deck.tsx` |
| In deck giải | `.../deck/print` | `...deck.print.tsx` |

*Tab Đăng ký:* `/tournaments/:id/register` — [10-tournament-register.md](./10-tournament-register.md)

### Quy trình BE — Loader (parent)

```
1. SELECT tournaments + organizer info + deadlines
2. participants — registrations JOIN users
3. standings — tournament_standings
4. matches — full list
5. loadTournamentPlayerDeckMap — snapshot deck tại giải
6. splitMatchesByPhase → swiss / topCut
7. buildBracketTree, resolveTournamentChampion, topCutPlacements
8. Session optional:
   - myDecks, myRegistration
   - deckChangeUi, deckNotice (register flow)
```

### Quy trình FE — Header & tabs

```
LegacyTournamentDetailHeader:
- Tên giải, BTC, mô tả, venue
- CTA Đăng ký → /register (nếu upcoming + không master)
- Tab nav LegacyTournamentTabs

Tab visibility:
- matches: hasSwissMatches
- brackets: hasBracketMatches
- winner: hasChampion
- standings: hasStandings
```

### Tab Tổng quan

```
LegacyTournamentOverview:
- Thông tin giải, mô tả HTML
- BTC card, lịch, format
- Link deck participants
```

### Tab Người tham gia

```
LegacyTournamentParticipants:
- Danh sách approved (+ pending tùy policy)
- Avatar, username, archetype thumbnail
- Link deck snapshot /players/:uid/deck
```

### Tab Standings / Matches / Brackets / Winner

```
standings → LegacyTournamentStandings (rank, OPW, GW)
matches   → LegacyTournamentSwissMatches
brackets  → LegacyTournamentBrackets
winner    → LegacyTournamentWinner (podium top 1-2-3)
```

### Xem deck tại giải

```
Loader: load tournament deck snapshot hoặc user_deck_id lúc đăng ký
DeckViewPanel — read-only
Print: DeckPrintForm

API preview: GET /api/tournaments/:tid/players/:uid/deck-preview
```

### Lib

- `app/lib/tournament-matches.ts`
- `app/lib/tournament-deck-snapshot.server.ts`
- `app/lib/tournament-deck-routes.ts`
- `app/lib/tournament-deck-preview.server.ts`
- `app/components/tournament/*`

## Liên kết

- Đăng ký & đổi deck: [10-tournament-register.md](./10-tournament-register.md)
- Hub giải: [08-tournaments-hub.md](./08-tournaments-hub.md)
- Admin vận hành: [../admin/13-tournament-operate.md](../admin/13-tournament-operate.md)
