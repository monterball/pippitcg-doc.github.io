# Config giải (Competition Settings)

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — cấu hình key-value toàn nền tảng: điểm thưởng theo tier, suất Master auto-invite, phạt ELO, stake D.O.A, giờ khóa deck mặc định, …

## Hướng dẫn sử dụng

1. Vào `/admin/competition/settings`.
2. Xem **bảng settings hiện có**: key, value, kiểu dữ liệu.
3. **Thêm hoặc sửa**:
   - Nhập **Key** (ví dụ `gym_challenge_winner_elo`, `master_auto_slots`, `doa_stake_min`, `deck_lock_hours_before_start`).
   - Nhập **Value** (số hoặc JSON tùy type).
   - Chọn **Type** nếu form yêu cầu.
   - Bấm **Lưu / Upsert**.
4. **Xóa key** không còn dùng — nút xóa trên dòng tương ứng (cẩn trọng).
5. Một số key có **mô tả gợi ý** inline trên form — đọc trước khi đổi.

## Quy trình thao tác

1. Trước mùa giải mới: rà soát PPoints từng tier (`gym_challenge_*`, `u_league_*`).
2. Cấu hình **Master**: `master_auto_slots`, `master_late_penalty_elo`.
3. Cấu hình **D.O.A**: các key `doa_*` (stake, bonus, tax) — phối hợp [20-competition-doa.md](./20-competition-doa.md).
4. Đặt `deck_lock_hours_before_start` làm mặc định khi tạo giải (có thể override per-tournament).
5. Sau khi đổi → test một giải nhỏ trước khi áp dụng mùa chính thức.

## Lưu ý & câu hỏi thường gặp

**BTC có vào được không?**  
Không — route trả **403** cho organizer dù menu ẩn.

**Sửa PPoints có ảnh hưởng giải đã kết thúc không?**  
Chỉ giải **finish sau** khi đổi config mới dùng giá trị mới (`applyTierAwards` đọc map lúc kết thúc).

**Key sai format JSON?**  
Action có thể báo lỗi — kiểm tra `AdminAlert`.

**Danh sách key đầy đủ ở đâu?**  
Xem bảng「Keys quan trọng」phía dưới (Developer) và code `competition-settings.server.ts`.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin/competition/settings` |
| Route | `admin.competition.settings.tsx` |
| Quyền | `requireOrganizerOrAdmin` + **`isAdmin`** → 403 nếu organizer |

### Mục đích

Key-value cấu hình toàn nền tảng: điểm thưởng theo tier, Master slots, D.O.A stake, khóa deck, …

### Quy trình BE

#### Loader

```
listCompetitionSettings → SELECT competition_settings
getCompetitionSettingsMap → Map key → parsed value (JSON/number)
```

#### Action

| Intent | BE |
|--------|-----|
| `upsert` | `upsertCompetitionSetting(key, value, type)` → INSERT OR REPLACE |
| `delete` | DELETE FROM competition_settings WHERE key = ? |

### Keys quan trọng

| Key (ví dụ) | Ý nghĩa |
|-------------|---------|
| `gym_challenge_*` | PPoints Gym Challenge |
| `u_league_*` | PPoints ULeague, rank min/max |
| `master_auto_slots` | Số suất auto-invite Master |
| `master_late_penalty_elo` | Phạt ELO báo hủy muộn |
| `doa_*` | Stake, bonus, tax D.O.A |
| `deck_lock_hours_before_start` | Mặc định khóa deck trước giờ G |

### Quy trình FE

```
1. Bảng settings hiện có: key, value, type
2. Form thêm/sửa key-value
3. Một số key có gợi ý mô tả inline
4. AdminAlert lỗi/thành công
```

### Lib

- `app/lib/competition-settings.server.ts`

### Consumer

- `applyTierAwards`, Master invite, penalty form — đọc qua `getCompetitionSettingsMap`
- Tạo giải — `deck_lock_hours` có thể override per-tournament

## Liên kết

- [12-tournaments-list.md](./12-tournaments-list.md) — Tạo giải (deck lock hours)
- [13-tournament-operate.md](./13-tournament-operate.md) — Finish awards, Master penalty
- [20-competition-doa.md](./20-competition-doa.md) — D.O.A stake config
