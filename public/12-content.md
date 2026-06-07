# Nội dung — Blog, FAQ, Highlights, PDF, Meta

[← Mục lục](../README.md)

## Blog

| URL | File | BE |
|-----|------|-----|
| `/blogs` | `blogs.tsx` + `blogs.server.ts` | `listPublishedBlogPosts`, categories |
| `/blogs/:slug` | `blogs.$slug.tsx` + `.server.ts` | `getPublishedBlogBySlug`, related |
| `/blog-details` | `blog-details.tsx` | Redirect → `/blogs` |

**FE:** `BlogPostCard`, banner, HTML body sanitized  
**Admin:** [../admin/10-blogs.md](../admin/10-blogs.md)

---

## FAQ

| URL | File | Category DB |
|-----|------|-------------|
| `/faq` | `faq.tsx` | `general` |
| `/faq-tcg` | `faq-tcg.tsx` | `tcg` |

**BE:** `listPublishedFaqItems(db, category)` — chỉ item published  
**FE:** Accordion Q&A  
**Admin:** [../admin/11-faq.md](../admin/11-faq.md)

---

## Video Highlights

| URL | File | BE |
|-----|------|-----|
| `/highlights` | `highlights.tsx` | `listVideos` + filter |
| `/highlight?id=` | `highlight.tsx` | `getVideo`, gợi ý liên quan |

**FE:** Grid video, embed/link YouTube  
**Admin:** [../admin/09-videos.md](../admin/09-videos.md)

---

## PDF viewer

| URL | File | BE |
|-----|------|-----|
| `/luat-thi-dau` | `luat-thi-dau.tsx` + `.server.ts` | Kiểm tra PDF luật thi đấu có sẵn |
| `/top-hit-tcg` | `top-hit-tcg.tsx` + `.server.ts` | Kiểm tra PDF Top Hit |

**FE:** `PdfFlipBook` (react-pageflip + pdfjs)  
**Lib:** `tournament-rules-pdf.server.ts`, `top-hit-pdf.server.ts`, config PDF paths

---

## Meta game

| URL | File | BE |
|-----|------|-----|
| `/meta` | `meta.tsx` | `meta_archetype_stats` JOIN `deck_archetypes` |

**FE:** Bảng archetype phổ biến / win rate (aggregate từ hệ thống)

---

## Trang tĩnh / marketing

| URL | File | Ghi chú |
|-----|------|---------|
| `/contact-us` | `contact-us.tsx` | Form/UI tĩnh |
| `/meta` | (xem trên) | — |

---

## SEO

| URL | File |
|-----|------|
| `/robots.txt` | `robots[.]txt.ts` |
| `/sitemap.xml` | `sitemap[.]xml.ts` |

**Lib:** `app/lib/seo.ts` — `seoMeta`, `buildPageMeta` dùng trên hầu hết route

---

## Lib chung content

- `app/lib/blog.server.ts`, `blog.utils.ts`
- `app/lib/faq.server.ts`, `faq.utils.ts`
- `app/lib/video.server.ts`, `video-highlight.ts`
