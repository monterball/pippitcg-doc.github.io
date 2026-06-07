# Giải đấu — Bảng điểm

[← Mục lục](../README.md)

## Dành cho ai

**BTC** và **quản trị viên** — xem **bảng xếp hạng vòng Thụy Sĩ** (hạng, điểm, OPW%, GW%, …) trong giải đang chạy hoặc đã kết thúc.

## Hướng dẫn sử dụng

1. Mở `/admin/tournaments/:id` → tab **Bảng điểm**.
2. Tab hiện khi giải đã có standings hoặc đang/đã **ongoing/finished**.
3. Đọc bảng: **Hạng**, **Tên**, **Điểm**, **Chuỗi thắng**, **OPW%**, **GW%**.
4. Sau mỗi vòng Swiss, quay lại tab này để xác nhận thứ hạng trước khi **Cut top** hoặc trao giải phụ.
5. Bảng **chỉ xem** — không chỉnh tay; cập nhật tự động khi nhập kết quả trên tab Tổng quan.

## Quy trình thao tác

1. **Bắt đầu giải** → standings khởi tạo cho người approved.
2. Mỗi vòng: Pair → nhập kết quả → mở **Bảng điểm** kiểm tra.
3. Trước **Cut top N**: xác nhận đúng top N theo rank (và tie-break nếu có).
4. Sau **Kết thúc giải**: bảng giữ nguyên làm kết quả chính thức vòng loại.

## Lưu ý & câu hỏi thường gặp

**Bảng không đổi sau khi nhập kết quả?**  
Kiểm tra trận đã chuyển **completed**; standings recomputed qua action `report`.

**OPW% / GW% là gì?**  
Tỷ lệ thắng đối thủ / tỷ lệ thắng game — dùng tie-break Swiss.

**Giải loại trực tiếp không Swiss có bảng không?**  
Tab có thể hiện nếu `hasStandings`; giải thuần bracket có thể ít dùng bảng Swiss.

**Người chơi xem bảng ở đâu?**  
Trang public chi tiết giải (nếu đã bật hiển thị standings).

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin/tournaments/:tournamentId/standings` |
| Route | `admin.tournaments.$tournamentId.standings.tsx` |
| Quyền | Kế thừa layout — `canManageTournament` |

### Mục đích

Xem **bảng xếp hạng Swiss** (rank, điểm, OPW%, GW%, …) — read-only.

### Quy trình BE

```
Parent loader:
  SELECT tournament_standings JOIN users
  ORDER BY rank
→ standings[]

hasStandings = có row HOẶC giải ongoing/finished
```

Cập nhật bảng điểm xảy ra ở layout action `report` → `recomputeStandings`.

### Quy trình FE

```
1. AdminTournamentTabs — tab「Bảng điểm」
2. Bảng AdminTable: hạng, tên, điểm, streak, OPW%, GW%
3. Tab hiện khi hasStandings
```

### Lib

- `app/lib/standings.server.ts` — `recomputeStandings`
- `app/lib/swiss.server.ts` — logic pairing liên quan

## Liên kết

- [13-tournament-operate.md](./13-tournament-operate.md) — Nhập kết quả → cập nhật standings
- [14-tournament-matches.md](./14-tournament-matches.md) — Chi tiết từng trận Swiss
