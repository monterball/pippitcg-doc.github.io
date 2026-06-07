# Blog manager

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| List | `/admin/blogs` → `admin.blogs._index.tsx` + `admin.blogs._index.server.ts` |
| New | `/admin/blogs/new` → `admin.blogs.new.tsx` + `.new.server.ts` |
| Edit | `/admin/blogs/:blogId` → `admin.blogs.$blogId.tsx` + `.$blogId.server.ts` |
| Quyền | `requireAdmin` |

## Mục đích

CRUD bài viết blog công khai (`/blogs`, `/blogs/:slug`).

## Quy trình BE

### Loader

```
listBlogPostsAdmin / getBlogPostById
```

### Action

```
parseBlogPostForm(formData) → { title, slug, excerpt, body_html, published_at, ... }
createBlogPost / updateBlogPost:
  - sanitize HTML
  - upload cover → R2 nếu có cover_file
  - INSERT/UPDATE blog_posts
deleteBlogPost → DELETE + xóa cover R2
```

## Quy trình FE

```
1. Danh sách bài: tiêu đề, slug, ngày, link sửa
2. BlogPostForm dùng chung cho new/edit:
   - title, slug auto, excerpt
   - RichTextEditor body
   - cover upload, published toggle
3. Link xem bài public
```

## Lib

- `app/lib/blog.server.ts`
- `app/lib/blog.utils.ts`
- `app/lib/rich-html.server.ts`
