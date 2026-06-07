# Rank PPoints

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — cấu hình **bậc rank** theo ngưỡng PPoints (ELO) và thực hiện **reset rank đầu mùa** cho toàn bộ người chơi.

## Hướng dẫn sử dụng

1. Vào `/admin/rank-levels`.
2. **Tạo bậc rank mới**: điền tên bậc, **PPoints tối thiểu**, **PPoints tối đa** → **Tạo**.
3. Xem bảng các bậc — cột **Số user** cho biết bao nhiêu người đang ở bậc đó.
4. **Sửa bậc**: bấm vào bậc → chỉnh ngưỡng → **Lưu**.
5. **Đồng bộ rank** (Resync): trên trang sửa, bấm resync nếu đã đổi ngưỡng và cần cập nhật rank toàn player theo PPoints hiện tại.
6. **Reset mùa**: trên trang list, bấm **Reset mùa** → đọc cảnh báo → xác nhận — giảm rank/PPoints theo quy tắc mùa.

## Quy trình thao tác

1. Thiết kế thang bậc: các khoảng min/max **không chồng lấn**, phủ hết dải PPoints mong muốn.
2. Tạo/sửa bậc trước mùa giải mới.
3. Cuối mùa: chạy **snapshot mùa** ([19-competition-seasons.md](./19-competition-seasons.md)) nếu cần, rồi **Reset mùa** tại đây.
4. Sau reset hoặc sửa ngưỡng lớn: chạy **Resync** nếu rank user chưa khớp.

## Lưu ý & câu hỏi thường gặp

**Reset mùa có hoàn tác không?**  
Không — đọc kỹ hộp xác nhận trước khi bấm.

**Xóa bậc rank báo lỗi?**  
Không xóa được khi còn user gắn bậc đó — chuyển user sang bậc khác (sửa PPoints) trước.

**Đổi ngưỡng có tự cập nhật rank user không?**  
Action update gọi `resyncAllUserRanks`; có thể bấm Resync thủ công nếu cần.

**BTC có vào được trang này không?**  
Không.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| List | `/admin/rank-levels` → `admin.rank-levels._index.tsx` |
| Edit | `/admin/rank-levels/:levelId` → `admin.rank-levels.$levelId.tsx` |
| Quyền | `requireAdmin` |

### Mục đích

Cấu hình **bậc rank** theo ngưỡng PPoints (ELO) và thao tác reset rank theo mùa.

### Quy trình BE

#### Loader

```
listRankLevels → SELECT rank_levels + COUNT users mỗi level
getRankLevel(levelId) — trang edit
```

#### Action — index

| Intent | BE |
|--------|-----|
| (default) create | `createRankLevel` → INSERT rank_levels (name, min_elo, max_elo, …) |
| `season_reset` | `applySeasonRankReset` — giảm rank + PPoints toàn player theo quy tắc mùa |

#### Action — edit

| Intent | BE |
|--------|-----|
| update | `updateRankLevel` + `resyncAllUserRanks` |
| `delete` | `deleteRankLevel` (nếu không còn user gắn) |
| `resync` | Chỉ `resyncAllUserRanks` |

### Quy trình FE

```
1. Form tạo rank mới (tên, min/max PPoints)
2. Bảng ranks + số user mỗi bậc
3. Trang edit: sửa ngưỡng, nút resync, xóa
4. Nút「Reset mùa」— useConfirmSubmit cảnh báo
5. formatRankRange hiển thị khoảng điểm
```

### Lib

- `app/lib/rank.server.ts`
- `app/lib/rank.utils.ts`

## Liên kết

- [19-competition-seasons.md](./19-competition-seasons.md) — Mùa giải & snapshot
- [06-users.md](./06-users.md) — Chỉnh PPoints từng user
