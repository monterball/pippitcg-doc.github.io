# Groups *(stub legacy)*

[← Mục lục](../README.md)

## Dành cho ai

- **Khách và người chơi** — duyệt trang nhóm cộng đồng theo URL legacy (`/groups/*`).
- **Lưu ý:** Đây là **nội dung demo/marketing** — chưa có tính năng tham gia nhóm, đăng bài hay quản lý thành viên thật trên database.

## Hướng dẫn sử dụng

1. Vào `/groups` — danh sách nhóm mẫu (tên, mô tả, ảnh bìa).
2. Bấm một nhóm → `/groups/:groupId` — trang tổng quan nhóm stub.
3. Các tab phụ (nếu hiện trên menu nhóm):
   - **Forum** — `/groups/:id/forum` — bài viết mẫu, không gửi bài thật.
   - **Thành viên** — `/groups/:id/members` — danh sách placeholder.
   - **Media** — `/groups/:id/media` — album ảnh mẫu.
   - **Nhóm liên quan** — `/groups/:id/related-groups` — link sang nhóm stub khác.
4. Không có nút **Tham gia**, **Đăng bài** hoặc **Rời nhóm** hoạt động — chỉ xem giao diện.

## Quy trình thao tác

1. Khám phá giao diện nhóm để làm quen layout site legacy.
2. Cần quản lý deck cá nhân → dùng **Hồ sơ → Deck của tôi** (`/profile/decks`), không phải `/profile/groups` (redirect về decks).
3. Cộng đồng thật hiện tại qua giải đấu, bảng xếp hạng và hồ sơ player — xem [08-tournaments-hub.md](./08-tournaments-hub.md), [06-leaderboard.md](./06-leaderboard.md).

## Lưu ý & câu hỏi thường gặp

**Tôi có thể tạo nhóm mới không?**  
Chưa — module groups chưa triển khai; dữ liệu cố định trong config marketing.

**Đăng bài forum có lưu không?**  
Không; mọi bài viết là stub, không ghi database.

**Tab Nhóm trong Profile đâu?**  
`/profile/groups` chuyển hướng về **Deck của tôi** cho đến khi tính năng nhóm thật ra mắt.

**Khi nào có nhóm thật?**  
Cần spec riêng: membership, forum, upload media — sẽ cập nhật tài liệu khi triển khai.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| URL | File |
|-----|------|
| `/groups` | `groups._index.tsx` |
| `/groups/:groupId` | `groups.$groupId.tsx` |
| `/groups/:id` | `groups.$groupId._index.tsx` |
| `/groups/:id/forum` | `groups.$groupId.forum.tsx` |
| `/groups/:id/members` | `groups.$groupId.members.tsx` |
| `/groups/:id/media` | `groups.$groupId.media.tsx` |
| `/groups/:id/related-groups` | `groups.$groupId.related-groups.tsx` |

### Trạng thái hiện tại

**Không có database** — dữ liệu stub từ config marketing để giữ URL parity với site legacy.

### Quy trình BE

```
Loader:
lookup marketingGroupsStub / groupPostsStub theo groupId
Không INSERT/UPDATE DB
```

### Quy trình FE

```
LegacyGroupHeader + LegacyGroupAside
Placeholder forum/members/media
Link related groups trong stub
```

### Config

- `app/config/marketing-groups.ts`
- `app/config/group-posts-stub.ts`

### Ghi chú spec

`/profile/groups` redirect → `/profile/decks` — module groups thật chưa triển khai.

Khi triển khai sau này cần spec riêng: membership, forum posts, media upload.

## Liên kết

- Deck cá nhân: [04-profile.md](./04-profile.md)
- Cộng đồng qua giải: [08-tournaments-hub.md](./08-tournaments-hub.md)
