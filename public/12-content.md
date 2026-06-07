# Nội dung — Blog, FAQ, Highlights, PDF, Meta

[← Mục lục](../README.md)

## Dành cho ai

- **Khách và người chơi** — đọc tin tức, hỏi đáp luật/giải, xem video highlight, tra cứu meta archetype, đọc PDF luật thi đấu.
- Không cần đăng nhập cho hầu hết trang; nội dung do quản trị đăng trên admin.

## Hướng dẫn sử dụng

### Blog (`/blogs`)

1. Mở **Blog** trên menu hoặc `/blogs` (`/blog-details` chuyển về đây).
2. Lọc theo danh mục (nếu có).
3. Bấm bài viết → `/blogs/:slug` — đọc nội dung HTML đã được làm sạch.
4. Cuối bài có thể có bài liên quan.

### FAQ (`/faq`, `/faq-tcg`)

1. `/faq` — câu hỏi chung về nền tảng và cộng đồng.
2. `/faq-tcg` — câu hỏi riêng Pokémon TCG (luật, giải, deck).
3. Bấm từng câu hỏi trên accordion để mở/đóng câu trả lời.

### Video Highlights (`/highlights`)

1. Vào `/highlights` — lưới video từ admin.
2. Dùng bộ lọc (nếu có) để tìm chủ đề.
3. Bấm video → `/highlight?id=` — xem nhúng/link YouTube và gợi ý video liên quan.

### PDF Luật thi đấu & Top Hit

1. **Luật thi đấu** — `/luat-thi-dau` — lật trang PDF trong trình xem (PdfFlipBook).
2. **Top Hit TCG** — `/top-hit-tcg` — tài liệu meta/top card dạng PDF.
3. Nếu PDF chưa upload — trang báo không có file; liên hệ quản trị.

### Meta game (`/meta`)

1. Mở `/meta` — bảng archetype phổ biến, tỷ lệ thắng (tổng hợp từ deck giải trên hệ thống).
2. Dùng để tham khảo meta cộng đồng PIPPI, không thay thế hoàn toàn nguồn bên ngoài.

### Liên hệ (`/contact-us`)

1. Trang thông tin / form liên hệ tĩnh — theo hướng dẫn trên trang để gửi phản hồi cho BTC/quản trị.

## Quy trình thao tác

1. **Trước giải** — đọc FAQ TCG + PDF luật thi đấu + Top Hit để nắm format và ban list.
2. **Theo dõi cộng đồng** — đọc blog và xem highlights sau giải lớn.
3. **Chuẩn bị deck** — xem `/meta` archetype phổ biến → tham khảo deck công khai ([03-deck-builder.md](./03-deck-builder.md)).
4. **Có thắc mắc** — tìm FAQ trước; không thấy → liên hệ qua `/contact-us` hoặc BTC giải.

## Lưu ý & câu hỏi thường gặp

**FAQ không có câu tôi cần?**  
Nội dung do admin cập nhật — gửi góp ý qua liên hệ hoặc BTC.

**PDF không tải được?**  
File có thể chưa được upload lên server; thử lại sau hoặc báo quản trị.

**Meta archetype cập nhật khi nào?**  
Tổng hợp từ dữ liệu giải trên hệ thống — không realtime từng giờ.

**Blog hiển thị HTML lạ?**  
Nội dung đã sanitize; nếu lỗi hiển thị, báo admin chỉnh trong khu Blog.

**Video YouTube bị chặn?**  
Kiểm tra mạng và quyền truy cập YouTube tại khu vực của bạn.

---

## Thông tin kỹ thuật (Developer)

### Blog

| URL | File | BE |
|-----|------|-----|
| `/blogs` | `blogs.tsx` + `blogs.server.ts` | `listPublishedBlogPosts`, categories |
| `/blogs/:slug` | `blogs.$slug.tsx` + `.server.ts` | `getPublishedBlogBySlug`, related |
| `/blog-details` | `blog-details.tsx` | Redirect → `/blogs` |

**FE:** `BlogPostCard`, banner, HTML body sanitized  
**Admin:** [../admin/10-blogs.md](../admin/10-blogs.md)

### FAQ

| URL | File | Category DB |
|-----|------|-------------|
| `/faq` | `faq.tsx` | `general` |
| `/faq-tcg` | `faq-tcg.tsx` | `tcg` |

**BE:** `listPublishedFaqItems(db, category)` — chỉ item published  
**FE:** Accordion Q&A  
**Admin:** [../admin/11-faq.md](../admin/11-faq.md)

### Video Highlights

| URL | File | BE |
|-----|------|-----|
| `/highlights` | `highlights.tsx` | `listVideos` + filter |
| `/highlight?id=` | `highlight.tsx` | `getVideo`, gợi ý liên quan |

**FE:** Grid video, embed/link YouTube  
**Admin:** [../admin/09-videos.md](../admin/09-videos.md)

### PDF viewer

| URL | File | BE |
|-----|------|-----|
| `/luat-thi-dau` | `luat-thi-dau.tsx` + `.server.ts` | Kiểm tra PDF luật thi đấu có sẵn |
| `/top-hit-tcg` | `top-hit-tcg.tsx` + `.server.ts` | Kiểm tra PDF Top Hit |

**FE:** `PdfFlipBook` (react-pageflip + pdfjs)  
**Lib:** `tournament-rules-pdf.server.ts`, `top-hit-pdf.server.ts`, config PDF paths

### Meta game

| URL | File | BE |
|-----|------|-----|
| `/meta` | `meta.tsx` | `meta_archetype_stats` JOIN `deck_archetypes` |

**FE:** Bảng archetype phổ biến / win rate (aggregate từ hệ thống)

### Trang tĩnh / marketing

| URL | File | Ghi chú |
|-----|------|---------|
| `/contact-us` | `contact-us.tsx` | Form/UI tĩnh |
| `/meta` | (xem trên) | — |

### SEO

| URL | File |
|-----|------|
| `/robots.txt` | `robots[.]txt.ts` |
| `/sitemap.xml` | `sitemap[.]xml.ts` |

**Lib:** `app/lib/seo.ts` — `seoMeta`, `buildPageMeta` dùng trên hầu hết route

### Lib chung content

- `app/lib/blog.server.ts`, `blog.utils.ts`
- `app/lib/faq.server.ts`, `faq.utils.ts`
- `app/lib/video.server.ts`, `video-highlight.ts`

## Liên kết

- Trang chủ (video snippet): [02-home.md](./02-home.md)
- Admin blog: [../admin/10-blogs.md](../admin/10-blogs.md)
- Admin FAQ: [../admin/11-faq.md](../admin/11-faq.md)
- Admin video: [../admin/09-videos.md](../admin/09-videos.md)
