# D.O.A (Death or Alive)

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — quản lý thử thách **D.O.A 1v1**: xử lý hàng đợi yêu cầu từ profile, tạo trận, duyệt kết quả, cấu hình hiển thị hub.

## Hướng dẫn sử dụng

1. Vào `/admin/competition/doa`.
2. **Hàng đợi yêu cầu** (player gửi từ `/profile/doa-challenges`):
   - Đọc từng yêu cầu.
   - **Duyệt** → form tạo trận được **điền sẵn** (prefill).
   - **Từ chối** → gửi `reject_request`.
3. **Tạo challenge thủ công**:
   - Nhập **VPTC ID** hai bên.
   - Hệ thống tải deck qua API — chọn deck mỗi bên.
   - Soạn **Mô tả** (Rich Text), chọn **Mùa**, **Stake** (theo config).
   - **Tạo** challenge.
4. **Bảng challenges**:
   - Xem trạng thái từng trận.
   - **Approve result** khi hai bên đã báo kết quả và cần xác nhận chính thức.
   - **Delete** nếu tạo nhầm (có hoàn tác ELO nếu đã approved).
5. **Kiểm tra public**: mở link `/doa/:challengeId` hoặc hub `/tournaments-tcg`.

## Quy trình thao tác

1. Player A gửi yêu cầu D.O.A từ profile → admin thấy trong hàng đợi.
2. Admin duyệt yêu cầu → tạo challenge với deck/stake phù hợp.
3. Hai player đấu offline/online → báo kết quả trên trang public (theo flow site).
4. Admin **Approve result** → cập nhật winner, PPoints, achievements.
5. Trận hiển thị trên hub listing; stake/bonus theo [Config giải](./18-competition-settings.md).

## Lưu ý & câu hỏi thường gặp

**Không tìm thấy deck khi nhập VPTC ID?**  
Player phải có deck public/lưu trong hệ thống; API `GET /api/admin/doa/player-decks?vptc_id=`.

**Stake lấy ở đâu?**  
Config key `doa_*` — [18-competition-settings.md](./18-competition-settings.md).

**Xóa trận đã approve?**  
Action `delete` có logic hoàn tác — vẫn cần xác nhận và kiểm tra PPoints sau.

**BTC có vận hành D.O.A không?**  
Không — chỉ admin.

**Player xem trận ở đâu?**  
`/doa/:challengeId` (public); gửi yêu cầu tại `/profile/doa-challenges`.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| URL | `/admin/competition/doa` |
| Route | `admin.competition.doa.tsx` |
| API phụ | `GET /api/admin/doa/player-decks?vptc_id=` → `api.admin.doa.player-decks.tsx` |
| Quyền | `requireOrganizerOrAdmin` + **`isAdmin`** |

### Mục đích

Quản lý thử thách **D.O.A 1v1**: tạo trận, duyệt kết quả, xử lý hàng đợi yêu cầu từ profile, cấu hình hiển thị hub.

### Quy trình BE

#### Loader

```
listDoaChallengesAdmin
listSeasons
listPendingDoaChallengeRequestsAdmin
Optional: ?from_request= — prefill form tạo từ request
```

#### Action intents

| Intent | BE |
|--------|-----|
| `create` | `createDoaChallenge` — INSERT doa_challenges + participants; optional `markDoaChallengeRequestConverted` |
| `reject_request` | `rejectDoaChallengeRequest` |
| `approve` | `approveDoaResult` — cập nhật winner, ELO, achievements |
| `delete` | `deleteDoaChallenge` — hoàn tác nếu đã approved |

#### API player-decks

```
requireAdmin
→ listUserDecksByVptcId(vptc_id)
→ JSON decks cho form chọn deck 2 bên
```

### Quy trình FE

```
1. Section hàng đợi yêu cầu D.O.A (profile gửi)
   - Duyệt → prefill form create
   - Từ chối → reject_request
2. Form tạo challenge:
   - VPTC ID 2 bên, chọn deck (PlayerDeckLoader fetch API)
   - RichTextEditor mô tả, season, stake
3. Bảng challenges: trạng thái, nút approve result / delete
4. Link trang public /doa/:challengeId
```

### Quy trình public (tham chiếu)

| Bước | Trang | Role |
|------|-------|------|
| Gửi yêu cầu | `/profile/doa-challenges` | Player |
| Xem trận | `/doa/:challengeId` | Public |
| Hub listing | `/tournaments-tcg` (DOA rows) | Public |

### Lib

- `app/lib/doa.server.ts`
- `app/lib/doa-challenge-requests.server.ts`
- `app/lib/doa-routes.ts`

### Migration liên quan

- `0021_doa_challenge_display.sql`
- `0023_doa_challenge_requests.sql`

### Config

Điểm/stake D.O.A: [18-competition-settings.md](./18-competition-settings.md)

## Liên kết

- [18-competition-settings.md](./18-competition-settings.md) — Config stake/bonus D.O.A
- [19-competition-seasons.md](./19-competition-seasons.md) — Mùa giải gắn challenge
