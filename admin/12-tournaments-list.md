# Giải đấu — Danh sách & Tạo giải

[← Mục lục](../README.md)

## Dành cho ai

**BTC (organizer)** và **quản trị viên (admin)** — xem danh sách giải, **tạo giải mới**, xóa giải. BTC chỉ thấy giải do mình làm ban tổ chức.

## Hướng dẫn sử dụng

1. Vào `/admin/tournaments`.
2. **Tạo giải mới** — form bên trái, chia 5 phần:
   - **Thông tin cơ bản**: tên giải, giờ bắt đầu (G), số slot, chọn **mùa giải** (bắt buộc với Master), số giờ khóa deck trước G.
   - **Loại giải**: official/community, tier (Gym Challenge, ULeague, Master…), hồ sơ tính điểm.
   - **Cấu trúc**: Swiss, Swiss + top cut, loại trực tiếp — một số field tự khóa theo tier.
   - **Địa điểm**: địa chỉ / online.
   - **Mô tả**: soạn bằng Rich Text Editor.
3. Bấm **Tạo giải** — chuyển về danh sách; giải mới ở trạng thái **Sắp diễn ra** (upcoming).
4. **Bảng bên phải**: xem giải, badge trạng thái, link **Điều hành**, nút **Xóa** (có xác nhận).
5. **Admin** thấy mọi giải kèm tên BTC; **organizer** chỉ thấy giải của mình.

## Quy trình thao tác

1. Lên lịch giải → tạo sớm để mở đăng ký public.
2. Chọn đúng **tier** và **cấu trúc** — Master bắt buộc mùa + single elim; community/training giới hạn scoring/structure.
3. Swiss + top cut: nhập **top_cut_size** chẵn ≥ 2.
4. Sau khi tạo → vào **Điều hành** ([13-tournament-operate.md](./13-tournament-operate.md)) để duyệt đăng ký.
5. Xóa giải chỉ khi chưa cần giữ lịch sử — organizer chỉ xóa giải của mình.

## Lưu ý & câu hỏi thường gặp

**Không chọn được mùa giải?**  
Giải **Master** bắt buộc season — tạo mùa trước tại [Mùa giải](./19-competition-seasons.md) (admin).

**Một số ô bị xám (disabled)?**  
UI đồng bộ tier ↔ category ↔ structure — đổi tier để mở thêm tùy chọn.

**Deck khóa lúc nào?**  
Deadline = giờ G trừ `deck_lock_hours` (mặc định từ config); khóa cứng khi **Bắt đầu giải**.

**Tôi là BTC, sao thấy giải người khác?**  
Không — chỉ admin mới thấy full list.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin/tournaments` |
| Route | `app/routes/admin.tournaments._index.tsx` |
| Quyền | `requireOrganizerOrAdmin` |

### Mục đích

Xem danh sách giải, **tạo giải mới**, xóa giải. Organizer chỉ thấy giải mình làm BTC.

### Quy trình BE

#### Loader

```
Nếu isAdmin:
  SELECT t.*, u.username AS organizer FROM tournaments t JOIN users ...
Nếu organizer:
  SELECT ... FROM tournaments WHERE organizer_id = user.id

+ listSeasons cho dropdown mùa giải
```

#### Action — intent `create`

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

#### Action — intent `delete`

```
SELECT organizer_id FROM tournaments WHERE id = ?
- Organizer: chỉ xóa nếu organizer_id = user.id
- Admin: xóa mọi giải
DELETE tournaments WHERE id = ?
```

### Quy trình FE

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

### Lib

- `app/lib/season.server.ts` — `listSeasons`
- `app/lib/rich-html.server.ts` — `sanitizeRichHtml`
- `app/lib/roles.ts` — `isAdmin`

## Liên kết

- [13-tournament-operate.md](./13-tournament-operate.md) — Điều hành chi tiết
- [18-competition-settings.md](./18-competition-settings.md) — Config PPoints / khóa deck
- [19-competition-seasons.md](./19-competition-seasons.md) — Mùa giải Master
