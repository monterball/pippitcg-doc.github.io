# Videos

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — quản lý video highlight / media hiển thị trên trang công khai.

## Hướng dẫn sử dụng

1. Vào `/admin/videos`.
2. Xem bảng video hiện có: tiêu đề, URL, thumbnail.
3. **Thêm video mới**:
   - Điền **Tiêu đề**, **URL** (YouTube hoặc link media).
   - Chọn **file thumbnail** (ảnh đại diện) nếu cần.
   - Gửi form tạo.
4. **Sửa video**: bấm vào video → chỉnh tiêu đề/URL → upload thumbnail mới nếu muốn đổi ảnh → **Lưu**.
5. **Xóa video**: nút xóa trên form sửa — thumbnail trên R2 cũng bị xóa.

## Quy trình thao tác

1. Thu thập link YouTube / nguồn video và ảnh thumbnail (16:9 khuyến nghị).
2. Tạo mục trên admin → kiểm tra preview thumbnail hiển thị đúng.
3. Mở trang public có embed video để xác nhận phát được.
4. Cập nhật hoặc gỡ video hết hạn / không còn phù hợp.

## Lưu ý & câu hỏi thường gặp

**Thumbnail bắt buộc không?**  
Không bắt buộc mọi trường hợp — nhưng nên có để hiển thị đẹp trên site.

**URL YouTube dạng nào?**  
Dùng link watch hoặc embed hợp lệ — nếu không phát được, thử link khác trên trang public.

**Ảnh lưu ở đâu?**  
Upload lên **R2** (`ASSETS_BUCKET`) — không cần host tay.

**BTC có quản lý video không?**  
Không.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| List | `/admin/videos` → `admin.videos._index.tsx` |
| Edit | `/admin/videos/:videoId` → `admin.videos.$videoId.tsx` |
| Quyền | `requireAdmin` |

### Mục đích

Quản lý video highlight / nội dung media hiển thị trên site.

### Quy trình BE

#### Loader

```
listVideos / getVideo → SELECT videos
```

#### Action

| Thao tác | BE |
|----------|-----|
| Create | `createVideo` → INSERT videos + upload thumbnail lên R2 (`ASSETS_BUCKET`) |
| Update | `updateVideo` — metadata + thay thumbnail nếu có file mới |
| Delete | `deleteVideo` — xóa row + object R2 |

### Quy trình FE

```
1. Bảng videos: tiêu đề, URL, thumbnail
2. Form tạo/sửa: title, youtube/url, file thumbnail
3. resolveMediaUrl hiển thị ảnh preview
4. AdminAlert feedback
```

### Lib

- `app/lib/video.server.ts`
- `app/lib/media-url.ts`

## Liên kết

- [10-blogs.md](./10-blogs.md) — Nội dung blog
