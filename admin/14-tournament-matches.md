# Giải đấu — Lịch sử vòng loại

[← Mục lục](../README.md)

## Dành cho ai

**BTC** và **quản trị viên** đang điều hành một giải — xem **lịch sử các trận vòng Thụy Sĩ** đã có kết quả (chỉ đọc, không nhập kết quả tại đây).

## Hướng dẫn sử dụng

1. Mở trang điều hành giải `/admin/tournaments/:id`.
2. Bấm tab **Lịch sử vòng loại** (chỉ hiện khi giải đã có trận Swiss).
3. Nếu chưa có trận: thẻ thông báo「chưa có trận vòng loại」.
4. Nếu có dữ liệu: danh sách card từng trận — **vòng**, **bàn**, **P1/P2**, **kết quả**, link xem **deck** từng bên.
5. Dùng tab này để **đối chiếu**, tra cứu khiếu nại, hoặc thông báo kết quả — không chỉnh sửa tại đây.

## Quy trình thao tác

1. Trong giải Swiss, nhập kết quả tại tab **Tổng quan** ([13-tournament-operate.md](./13-tournament-operate.md)).
2. Sau mỗi vòng, mở tab **Lịch sử vòng loại** kiểm tra mọi trận đã **completed**.
3. Nếu thiếu/sai kết quả → quay lại tab Tổng quan sửa trận **pending** (nếu còn).
4. Chia sẻ thông tin trận với trọng tài/HLV qua màn hình này hoặc export thủ công nếu cần.

## Lưu ý & câu hỏi thường gặp

**Tab không hiện trên menu?**  
Giải chưa có trận Swiss — tab ẩn cho đến khi `hasSwissMatches = true`.

**Nhập kết quả ở đâu?**  
Tab **Tổng quan** — form từng trận pending, không phải tab này.

**Deck hiển thị từ snapshot nào?**  
Deck tại thời điểm snapshot khi bắt đầu giải / đăng ký được duyệt (theo `playerDeckMap`).

**Top cut có nằm tab này không?**  
Không — top cut xem tab [Lịch sử chung kết](./15-tournament-brackets.md).

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin/tournaments/:tournamentId/matches` |
| Route | `admin.tournaments.$tournamentId.matches.tsx` |
| Quyền | Kế thừa layout — `canManageTournament` |

### Mục đích

Xem **lịch sử trận vòng Thụy Sĩ** đã có kết quả (read-only).

### Quy trình BE

```
Không loader/action riêng.
Dùng useRouteLoaderData("routes/admin.tournaments.$tournamentId"):
  - swissMatchHistory từ parent loader
  - toSwissMatchCards(swiss completed, playerDeckMap)
```

### Quy trình FE

```
1. AdminTournamentTabs — tab active「Lịch sử vòng loại」
2. Nếu swissMatchHistory.length = 0:
   AdminCard thông báo chưa có trận
3. Ngược lại:
   LegacyTournamentSwissMatches — card từng trận:
     vòng, bàn, P1/P2, kết quả, link deck
```

Tab chỉ hiện trên nav khi `hasSwissMatches = true` (parent loader).

### Lib

- `app/lib/tournament-matches.ts` — `toSwissMatchCards`, `splitMatchesByPhase`
- `app/components/tournament/LegacyTournamentSwissMatches.tsx`

## Liên kết

- [13-tournament-operate.md](./13-tournament-operate.md) — Nhập kết quả trận pending
- [16-tournament-standings.md](./16-tournament-standings.md) — Bảng điểm Swiss
