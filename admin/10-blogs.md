# Blog manager

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — tạo, sửa, xuất bản và xóa bài viết blog hiển thị tại `/blogs` và `/blogs/:slug`.

## Hướng dẫn sử dụng

1. Vào `/admin/blogs` — xem danh sách bài: tiêu đề, slug, ngày đăng.
2. **Viết bài mới**: bấm tạo mới (hoặc `/admin/blogs/new`).
3. Trên form **BlogPostForm**:
   - Nhập **Tiêu đề** — slug thường tự sinh từ tiêu đề.
   - Viết **Tóm tắt** (excerpt).
   - Soạn **Nội dung** bằng Rich Text Editor.
   - Upload **Ảnh bìa** (cover) nếu cần.
   - Chọn **Ngày xuất bản** / trạng thái published.
   - **Lưu**.
4. **Sửa bài**: từ list bấm vào bài → `/admin/blogs/:blogId` → chỉnh → Lưu.
5. **Xem bài public**: dùng link xem trên form hoặc mở `/blogs/:slug`.
6. **Xóa bài**: nút xóa trên trang sửa (xóa cả ảnh cover trên R2).

## Quy trình thao tác

1. Soạn nội dung offline nếu bài dài → dán vào editor, chỉnh format.
2. Kiểm tra slug không trùng (list hiển thị slug hiện có).
3. Upload cover → preview trước khi publish.
4. Publish → kiểm tra trang public trên mobile/desktop.
5. Cập nhật hoặc gỡ bài khi thông tin lỗi thời.

## Lưu ý & câu hỏi thường gặp

**Bài chưa publish có xem được không?**  
Chỉ trên admin; public chỉ thấy bài đã publish (theo `published_at`).

**HTML trong editor có an toàn không?**  
Server **sanitize** HTML trước khi lưu.

**Đổi slug sau khi publish?**  
Link cũ sẽ hỏng — cân nhắc redirect hoặc giữ slug.

**BTC có viết blog không?**  
Không — chỉ admin.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| List | `/admin/blogs` → `admin.blogs._index.tsx` + `admin.blogs._index.server.ts` |
| New | `/admin/blogs/new` → `admin.blogs.new.tsx` + `.new.server.ts` |
| Edit | `/admin/blogs/:blogId` → `admin.blogs.$blogId.tsx` + `.$blogId.server.ts` |
| Quyền | `requireAdmin` |

### Mục đích

CRUD bài viết blog công khai (`/blogs`, `/blogs/:slug`).

### Quy trình BE

#### Loader

```
listBlogPostsAdmin / getBlogPostById
```

#### Action

```
parseBlogPostForm(formData) → { title, slug, excerpt, body_html, published_at, ... }
createBlogPost / updateBlogPost:
  - sanitize HTML
  - upload cover → R2 nếu có cover_file
  - INSERT/UPDATE blog_posts
deleteBlogPost → DELETE + xóa cover R2
```

### Quy trình FE

```
1. Danh sách bài: tiêu đề, slug, ngày, link sửa
2. BlogPostForm dùng chung cho new/edit:
   - title, slug auto, excerpt
   - RichTextEditor body
   - cover upload, published toggle
3. Link xem bài public
```

### Lib

- `app/lib/blog.server.ts`
- `app/lib/blog.utils.ts`
- `app/lib/rich-html.server.ts`

## Liên kết

- [11-faq.md](./11-faq.md) — FAQ site
