# Mùa giải (Seasons)

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — tạo **mùa giải**, gắn giải Master với mùa, và **snapshot top PPoints** cuối mùa.

## Hướng dẫn sử dụng

1. Vào `/admin/competition/seasons`.
2. **Tạo mùa mới**:
   - Nhập **Tên mùa**.
   - Chọn **Ngày bắt đầu** và **Ngày kết thúc**.
   - Bấm **Tạo**.
3. Xem **bảng các mùa** đã tạo (sắp xếp theo ngày mới nhất).
4. Khi **kết thúc mùa**:
   - Bấm **Snapshot top PPoints** trên mùa tương ứng.
   - Xác nhận trong hộp thoại — hệ thống lưu top 10 PPoints vào snapshot mùa.
5. Khi **tạo giải Master** ([12-tournaments-list.md](./12-tournaments-list.md)), chọn mùa từ dropdown gắn với giải.

## Quy trình thao tác

1. **Đầu mùa**: tạo season record với khoảng thời gian chính thức.
2. Trong mùa: tạo các giải Master gắn `season_id` tương ứng.
3. **Cuối mùa**: chạy snapshot top PPoints (lưu lịch sử/bảng vinh danh).
4. Tiếp theo: **Reset rank mùa** tại [Rank PPoints](./07-rank-ppoints.md) nếu policy yêu cầu.
5. Mở mùa mới → lặp lại.

## Lưu ý & câu hỏi thường gặp

**Snapshot có thể chạy lại không?**  
Chạy lại sẽ ghi theo logic `snapshotSeasonTopElo` — cân nhắc thời điểm chốt chính thức.

**Giải Master thiếu dropdown mùa?**  
Chưa có season nào — tạo mùa trước.

**BTC tạo Master được không?**  
Tạo giải được nếu có quyền organizer, nhưng **quản lý mùa** chỉ admin.

**Snapshot vs Reset mùa?**  
Snapshot **lưu top**; Reset **giảm rank/PPoints** toàn player — hai thao tác khác nhau.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin/competition/seasons` |
| Route | `admin.competition.seasons.tsx` |
| Quyền | `requireOrganizerOrAdmin` + **`isAdmin`** → 403 nếu organizer |

### Mục đích

Tạo **mùa giải** (season), gắn giải Master, snapshot top PPoints cuối mùa.

### Quy trình BE

#### Loader

```
listSeasons → SELECT seasons ORDER BY starts_at DESC
```

#### Action

| Intent | BE |
|--------|-----|
| `create` | INSERT seasons (name, starts_at, ends_at, …) |
| `snapshot` | `snapshotSeasonTopElo` — lưu top 10 PPoints vào bảng snapshot mùa |

### Quy trình FE

```
1. Form tạo mùa: tên, ngày bắt đầu/kết thúc
2. Bảng các mùa đã tạo
3. Nút snapshot top PPoints (confirm)
4. Dropdown mùa dùng khi tạo giải Master — [12-tournaments-list.md](./12-tournaments-list.md)
```

### Lib

- `app/lib/season.server.ts` — `listSeasons`, `snapshotSeasonTopElo`, `applyPenaltyElo`

## Liên kết

- [07-rank-ppoints.md](./07-rank-ppoints.md) — Reset rank theo mùa (`season_reset`)
- [12-tournaments-list.md](./12-tournaments-list.md) — Gắn season khi tạo Master
