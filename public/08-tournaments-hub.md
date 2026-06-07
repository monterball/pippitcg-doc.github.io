# Hub giải đấu

[← Mục lục](../README.md)

## Dành cho ai

- **Khách và người chơi** — tìm giải Pokémon TCG (và trận D.O.A trên hub TCG) sắp diễn ra, đang diễn ra hoặc đã kết thúc.
- Người chơi lọc theo tier, mùa giải, trạng thái để chọn giải phù hợp đăng ký.

## Hướng dẫn sử dụng

### Hub tổng (`/tournaments`)

1. Mở **Giải đấu** trên menu hoặc `/tournaments`.
2. Lọc **Mùa giải** qua dropdown/query `?season=`.
3. Lọc **Tier**: Gym Challenge, U-League, Master, Community (`?tier=`).
4. Mỗi thẻ hiển thị ảnh, tên, ngày, trạng thái, số người tham gia.
5. Bấm thẻ → chi tiết giải `/tournaments/:id` hoặc trận D.O.A `/doa/:id`.

### Hub TCG (`/tournaments-tcg`)

1. Danh sách giải format TCG + các trận D.O.A.
2. Ô **Tìm kiếm** theo tên giải.
3. Sắp xếp và lọc **trạng thái** / **tier** (phía trình duyệt).
4. Bấm giải để xem chi tiết và đăng ký (nếu còn mở).

### Hub VCG / Pocket (`/tournaments-vcg`, `/tournaments-pocket`)

1. Chỉ hiện khi site bật sản phẩm tương ứng.
2. Cách dùng tương tự hub TCG nhưng lọc theo format VCG hoặc Pocket.

## Quy trình thao tác

1. Vào hub → lọc mùa/tier phù hợp rank của bạn.
2. Chọn giải **Sắp diễn ra** → mở trang chi tiết → đọc luật/format.
3. Đăng nhập → tab **Đăng ký** → nộp deck ([10-tournament-register.md](./10-tournament-register.md)).
4. Giải **Đang diễn ra** → theo dõi tab Người tham gia, Bảng xếp hạng, Vòng loại.
5. Giải **Đã kết thúc** → xem Chung kết, Người chiến thắng, deck người chơi.
6. Thẻ loại **D.O.A** → mở trang trận 1v1 ([11-doa.md](./11-doa.md)).

## Lưu ý & câu hỏi thường gặp

**Không thấy giải vừa tạo?**  
BTC cần publish giải và đúng format hub; giải nháp hoặc sai format có thể không lên danh sách.

**Master League có đăng ký trên hub không?**  
Master thường do BTC mời — không có form tự đăng ký ([10-tournament-register.md](./10-tournament-register.md)).

**D.O.A xuất hiện ở đâu?**  
Trên hub **Tất cả** và **TCG**, thẻ riêng biệt với giải Swiss thông thường.

**VCG/Pocket hub báo không khả dụng?**  
Tính năng chưa bật trên site — liên hệ quản trị.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| URL | File | Nguồn dữ liệu |
|-----|------|----------------|
| `/tournaments` | `tournaments._index.tsx` | `getHubEventsList(db, "all")` |
| `/tournaments-tcg` | `tournaments-tcg.tsx` | `getHubEventsList(db, "tcg")` + filter client |
| `/tournaments-vcg` | `tournaments-vcg.tsx` | `"vcg"` *(gate product)* |
| `/tournaments-pocket` | `tournaments-pocket.tsx` | `"pocket"` *(gate product)* |

### Mục đích

Danh sách giải Pokémon TCG (+ D.O.A trên hub TCG/all), lọc tier/mùa/trạng thái.

### Quy trình BE

```
getHubEventsList:
1. Query tournaments (filter format theo hub)
2. Merge doa challenges (hub tcg/all) từ listDoaForHub
3. Mỗi row: kind (tournament|doa), href, metadata hiển thị

tournaments._index thêm:
- listSeasons — filter ?season=
- ?tier= gym_challenge | u_league | master | community
```

### Quy trình FE

```
LegacyTournamentHubShell — banner, breadcrumb
LegacyTournamentGrid:
- Thumbnail theo event_tier / kind
- Link href → /tournaments/:id hoặc /doa/:id
- Status, ngày, số người tham gia

tournaments-tcg: thêm search q, sort, filter status/tier (client)
```

### Lib

- `app/lib/tournaments-hub.server.ts`
- `app/lib/doa.server.ts` — hub rows
- `app/lib/tournament-display.ts` — labels
- `app/lib/tournament-thumbnail.ts`
- `app/config/product-lines.ts`

## Liên kết

- Chi tiết giải: [09-tournament-detail.md](./09-tournament-detail.md)
- Đăng ký giải: [10-tournament-register.md](./10-tournament-register.md)
- D.O.A: [11-doa.md](./11-doa.md)
- Admin tạo giải: [../admin/12-tournaments-list.md](../admin/12-tournaments-list.md)
