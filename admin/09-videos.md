# Videos

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| List | `/admin/videos` → `admin.videos._index.tsx` |
| Edit | `/admin/videos/:videoId` → `admin.videos.$videoId.tsx` |
| Quyền | `requireAdmin` |

## Mục đích

Quản lý video highlight / nội dung media hiển thị trên site.

## Quy trình BE

### Loader

```
listVideos / getVideo → SELECT videos
```

### Action

| Thao tác | BE |
|----------|-----|
| Create | `createVideo` → INSERT videos + upload thumbnail lên R2 (`ASSETS_BUCKET`) |
| Update | `updateVideo` — metadata + thay thumbnail nếu có file mới |
| Delete | `deleteVideo` — xóa row + object R2 |

## Quy trình FE

```
1. Bảng videos: tiêu đề, URL, thumbnail
2. Form tạo/sửa: title, youtube/url, file thumbnail
3. resolveMediaUrl hiển thị ảnh preview
4. AdminAlert feedback
```

## Lib

- `app/lib/video.server.ts`
- `app/lib/media-url.ts`
