# Groups *(stub legacy)*

[← Mục lục](../README.md)

## URL & file

| URL | File |
|-----|------|
| `/groups` | `groups._index.tsx` |
| `/groups/:groupId` | `groups.$groupId.tsx` |
| `/groups/:id` | `groups.$groupId._index.tsx` |
| `/groups/:id/forum` | `groups.$groupId.forum.tsx` |
| `/groups/:id/members` | `groups.$groupId.members.tsx` |
| `/groups/:id/media` | `groups.$groupId.media.tsx` |
| `/groups/:id/related-groups` | `groups.$groupId.related-groups.tsx` |

## Trạng thái hiện tại

**Không có database** — dữ liệu stub từ config marketing để giữ URL parity với site legacy.

## Quy trình BE

```
Loader:
lookup marketingGroupsStub / groupPostsStub theo groupId
Không INSERT/UPDATE DB
```

## Quy trình FE

```
LegacyGroupHeader + LegacyGroupAside
Placeholder forum/members/media
Link related groups trong stub
```

## Config

- `app/config/marketing-groups.ts`
- `app/config/group-posts-stub.ts`

## Ghi chú spec

`/profile/groups` redirect → `/profile/decks` — module groups thật chưa triển khai.

Khi triển khai sau này cần spec riêng: membership, forum posts, media upload.
