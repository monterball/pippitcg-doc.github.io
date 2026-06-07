# Bảng xếp hạng PPoints

[← Mục lục](../README.md)

## Dành cho ai

- **Khách và người chơi** — xem top 100 người chơi theo PPoints (ELO) trên từng dòng sản phẩm: Pokémon TCG, VCG, Pocket.
- Người chơi theo dõi thứ hạng của mình và so sánh với cộng đồng.

## Hướng dẫn sử dụng

1. Vào menu **Bảng xếp hạng** hoặc `/leaderboard` (tự chuyển `/leaderboard/tcg`).
2. Chọn tab **TCG** (luôn có); nếu site bật thêm sản phẩm, chuyển **VCG** hoặc **Pocket**.
3. Bảng hiển thị: **Hạng**, avatar, username, **huy hiệu rank**, **PPoints**, **W-L-D**, số **giải đã chơi**.
4. Bấm username → hồ sơ công khai `/players/:username`.
5. Cuộn danh sách tối đa 100 người đứng đầu theo format đang chọn.

## Quy trình thao tác

1. Sau mỗi giải kết thúc — BTC cập nhật PPoints → bảng xếp hạng thay đổi theo thời gian thực lần tải lại.
2. Người chơi mở bảng TCG để xem vị trí rank season hiện tại.
3. Tìm đối thủ/đồng đội — bấm tên → xem stats chi tiết trên hồ sơ player.
4. (Nếu có tab VCG/Pocket) chuyển format khi tham gia giải dòng sản phẩm khác.

## Lưu ý & câu hỏi thường gặp

**PPoints là gì?**  
Điểm xếp hạng cộng đồng PIPPI — tăng/giảm sau giải đấu và trận D.O.A theo quy tắc BTC/quản trị cấu hình.

**Tôi không thấy tên mình trong top 100?**  
Chỉ hiển thị 100 người cao nhất; rank của bạn vẫn thấy trên **Hồ sơ** (`/profile`).

**W-L-D tính thế nào?**  
Thắng / Thua / Hòa từ các trận đã ghi nhận trên hệ thống (giải Swiss, v.v.) theo format tab đang xem.

**Tab VCG/Pocket không hiện?**  
Site chưa bật `VCG_POCKET_ENABLED` — chỉ có bảng TCG.

**Số giải khác với thực tế?**  
Chỉ đếm giải đã đăng ký/thi đấu qua nền tảng PIPPI theo filter format.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| URL | File | Auth |
|-----|------|------|
| `/leaderboard` | `leaderboard.tsx` | Redirect → `/leaderboard/tcg` |
| `/leaderboard/:type` | `leaderboard.$type.tsx` | Public |

**Types:** `tcg` (luôn có); `vcg`, `pocket` nếu `VCG_POCKET_ENABLED`.

### Mục đích

Top 100 người chơi theo PPoints (`users.current_elo`), kèm stats trận/giải.

### Quy trình BE — Loader

```
Validate type ∈ {tcg, vcg, pocket}

Complex query:
- JOIN users, rank_levels, match stats
- Filter theo format giải (tcg/vcg/pocket) qua tournament.format
- COUNT registrations
ORDER BY current_elo DESC LIMIT 100
```

### Quy trình FE

```
LegacyPageBanner — tiêu đề theo type
LegacyLeaderboardBoard:
- Hạng, avatar, username → /players/:username
- Rank badge, PPoints, W-L-D, giải đã chơi
Tab/link chuyển tcg / vcg / pocket
```

### Lib

- `app/routes/config/leaderboard-ui.ts`
- `app/config/product-lines.ts` — `VCG_POCKET_ENABLED`
- `app/components/legacy-marketing/LegacyLeaderboardBoard.tsx`

## Liên kết

- Hồ sơ player: [05-players.md](./05-players.md)
- Profile — tiến độ rank: [04-profile.md](./04-profile.md)
- Admin cấu hình rank: [../admin/07-rank-ppoints.md](../admin/07-rank-ppoints.md)
- Cộng PPoints sau giải: [../admin/13-tournament-operate.md](../admin/13-tournament-operate.md) (`finish`)
