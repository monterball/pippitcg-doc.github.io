# Giải đấu — Lịch sử chung kết

[← Mục lục](../README.md)

## Dành cho ai

**BTC** và **quản trị viên** — xem **cây bracket top cut / loại trực tiếp** sau khi đã sinh vòng knockout (chỉ đọc).

## Hướng dẫn sử dụng

1. Mở `/admin/tournaments/:id` → tab **Lịch sử chung kết**.
2. Tab chỉ xuất hiện khi giải đã có trận bracket (`hasBracketMatches`).
3. Xem **cây bracket** trực quan: từng nhánh, người thắng/thua, kết quả từng trận.
4. Dùng để công bố nhánh đấu, livestream overlay, hoặc xác minh ai vào vòng sau.
5. **Nhập/sửa kết quả** vẫn thực hiện tại tab **Tổng quan** — không sửa trên tab bracket.

## Quy trình thao tác

1. Giải **Swiss + top cut**: hoàn thành vòng Swiss → bấm **Cut top N** trên tab Tổng quan.
2. Pair các trận bracket → players đấu → nhập kết quả trên Tổng quan.
3. Mở tab **Lịch sử chung kết** để xem cây cập nhật realtime sau mỗi lần report.
4. Giải **loại trực tiếp thuần**: bracket hiện ngay sau khi bắt đầu pairing knockout.

## Lưu ý & câu hỏi thường gặp

**Tab trống / không có?**  
Chưa **Cut** hoặc chưa **Pair** vòng knockout — thực hiện trên tab Tổng quan trước.

**Bracket không cập nhật?**  
Refresh trang; dữ liệu lấy từ parent loader sau action `report`.

**Swiss có hiện ở đây không?**  
Không — vòng loại xem [Lịch sử vòng loại](./14-tournament-matches.md).

**Có in/export bracket không?**  
Hiện chỉ xem trên web — chụp màn hoặc dùng trang public nếu có hiển thị tương ứng.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin/tournaments/:tournamentId/brackets` |
| Route | `admin.tournaments.$tournamentId.brackets.tsx` |
| Quyền | Kế thừa layout — `canManageTournament` |

### Mục đích

Xem **cây bracket top cut / loại trực tiếp** (read-only).

### Quy trình BE

```
Parent loader:
  splitMatchesByPhase → topCut matches
  buildBracketTree(topCut, playerDeckMap)
→ bracketTree truyền xuống tab
```

### Quy trình FE

```
1. AdminTournamentTabs — tab「Lịch sử chung kết」
2. LegacyTournamentBrackets hiển thị cây bracket
3. Tab chỉ hiện khi hasBracketMatches = true
```

### Lib

- `app/lib/tournament-matches.ts` — `buildBracketTree`
- `app/components/tournament/LegacyTournamentBrackets.tsx`

## Liên kết

- [13-tournament-operate.md](./13-tournament-operate.md) — Sinh vòng top cut (`cut` / `pair`)
- [14-tournament-matches.md](./14-tournament-matches.md) — Lịch sử Swiss
