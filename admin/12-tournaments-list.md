# Giải đấu — Danh sách & Tạo giải

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL | `/admin/tournaments` |
| Route | `app/routes/admin.tournaments._index.tsx` |
| Quyền | `requireOrganizerOrAdmin` |

## Mục đích

Xem danh sách giải, **tạo giải mới**, xóa giải. Organizer chỉ thấy giải mình làm BTC.

## Quy trình BE

### Loader

```
Nếu isAdmin:
  SELECT t.*, u.username AS organizer FROM tournaments t JOIN users ...
Nếu organizer:
  SELECT ... FROM tournaments WHERE organizer_id = user.id

+ listSeasons cho dropdown mùa giải
```

### Action — intent `create`

```
Validate:
- name ≥ 2 ký tự, start_time bắt buộc
- event_tier / event_category / structure_mode / scoring_profile
- Master → bắt buộc season_id, structure single_elim_only
- swiss_then_top_cut → top_cut_size chẵn ≥ 2
- community/training → scoring none, giới hạn structure

Tính deck_submission_deadline = start_time - deck_lock_hours

INSERT tournaments:
  organizer_id = user.id
  status = 'upcoming', phase = 'registration'
  + các field cấu hình giải
→ redirect /admin/tournaments
```

### Action — intent `delete`

```
SELECT organizer_id FROM tournaments WHERE id = ?
- Organizer: chỉ xóa nếu organizer_id = user.id
- Admin: xóa mọi giải
DELETE tournaments WHERE id = ?
```

## Quy trình FE

```
1. AdminPageHeader — mô tả khác admin vs organizer
2. AdminSplit:
   Trái: form tạo giải 5 section
     - Thông tin cơ bản (tên, giờ G, slot, mùa, khóa deck trước G)
     - Loại giải (official/community, tier, scoring)
     - Cấu trúc (Swiss, top cut, loại trực tiếp)
     - Địa điểm
     - Mô tả RichTextEditor
   Phải: bảng giải + nút Xóa / link Điều hành
3. State React đồng bộ tier ↔ category ↔ structure (disable field theo tier)
4. AdminBadge trạng thái giải
```

## Lib

- `app/lib/season.server.ts` — `listSeasons`
- `app/lib/rich-html.server.ts` — `sanitizeRichHtml`
- `app/lib/roles.ts` — `isAdmin`

## Liên kết

- Điều hành chi tiết: [13-tournament-operate.md](./13-tournament-operate.md)
