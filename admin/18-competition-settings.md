# Config giải (Competition Settings)

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL | `/admin/competition/settings` |
| Route | `admin.competition.settings.tsx` |
| Quyền | `requireOrganizerOrAdmin` + **`isAdmin`** → 403 nếu organizer |

## Mục đích

Key-value cấu hình toàn nền tảng: điểm thưởng theo tier, Master slots, D.O.A stake, khóa deck, …

## Quy trình BE

### Loader

```
listCompetitionSettings → SELECT competition_settings
getCompetitionSettingsMap → Map key → parsed value (JSON/number)
```

### Action

| Intent | BE |
|--------|-----|
| `upsert` | `upsertCompetitionSetting(key, value, type)` → INSERT OR REPLACE |
| `delete` | DELETE FROM competition_settings WHERE key = ? |

## Keys quan trọng

| Key (ví dụ) | Ý nghĩa |
|-------------|---------|
| `gym_challenge_*` | PPoints Gym Challenge |
| `u_league_*` | PPoints ULeague, rank min/max |
| `master_auto_slots` | Số suất auto-invite Master |
| `master_late_penalty_elo` | Phạt ELO báo hủy muộn |
| `doa_*` | Stake, bonus, tax D.O.A |
| `deck_lock_hours_before_start` | Mặc định khóa deck trước giờ G |

## Quy trình FE

```
1. Bảng settings hiện có: key, value, type
2. Form thêm/sửa key-value
3. Một số key có gợi ý mô tả inline
4. AdminAlert lỗi/thành công
```

## Lib

- `app/lib/competition-settings.server.ts`

## Consumer

- `applyTierAwards`, Master invite, penalty form — đọc qua `getCompetitionSettingsMap`
- Tạo giải — `deck_lock_hours` có thể override per-tournament
