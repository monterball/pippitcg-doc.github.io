# FAQ

[← Mục lục](../README.md)

## Dành cho ai

Chỉ **quản trị viên nền tảng (admin)** — quản lý câu hỏi thường gặp hiển thị tại `/faq` (General) và `/faq-tcg` (TCG).

## Hướng dẫn sử dụng

1. Vào `/admin/faq`.
2. Chọn tab/filter **General** hoặc **TCG** tùy trang public muốn cập nhật.
3. **Thêm FAQ nhanh** trên trang list:
   - Nhập **Câu hỏi**, **Câu trả lời**, chọn category, **Thứ tự sort**.
   - Gửi form tạo.
4. **Sửa chi tiết**: bấm FAQ → `/admin/faq/:faqId`.
   - Chỉnh câu hỏi, soạn câu trả lời bằng Rich Text Editor.
   - Điều chỉnh **sort_order** — số nhỏ hiện trước.
   - **Lưu**.
5. **Xóa**: nút xóa trên trang edit.
6. **Kiểm tra public**: mở `/faq` hoặc `/faq-tcg` trên tab ẩn danh.

## Quy trình thao tác

1. Thu thập câu hỏi lặp lại từ cộng đồng / support.
2. Phân loại **general** (site chung) vs **tcg** (luật/format TCG).
3. Viết câu trả lời ngắn gọn, có thể format list/link trong editor.
4. Sắp xếp thứ tự — mục quan trọng đặt sort thấp.
5. Cập nhật khi luật giải hoặc tính năng site thay đổi.

## Lưu ý & câu hỏi thường gặp

**General và TCG khác nhau thế nào?**  
Hai trang public riêng — category `general` vs `tcg` trong DB.

**Thứ tự không đúng?**  
Giảm **sort_order** để đẩy lên trên.

**Có thể nhúng HTML phức tạp không?**  
Editor hỗ trợ rich text; tránh script/embed không cần thiết.

**BTC có sửa FAQ không?**  
Không.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| | |
|---|---|
| List | `/admin/faq` → `admin.faq._index.tsx` |
| Edit | `/admin/faq/:faqId` → `admin.faq.$faqId.tsx` |
| Quyền | `requireAdmin` |

### Mục đích

Quản lý câu hỏi thường gặp — category `general` ( `/faq` ) hoặc `tcg` ( `/faq-tcg` ).

### Quy trình BE

#### Loader

```
listFaqItemsAdmin({ category filter })
getFaqItem(faqId)
```

#### Action

| Intent | BE |
|--------|-----|
| `create` | `createFaqItem` → INSERT faq_items (question, answer_html, category, sort_order) |
| update (default) | `updateFaqItem` |
| `delete` | `deleteFaqItem` |

### Quy trình FE

```
1. Filter/tab General vs TCG
2. Form thêm FAQ nhanh trên list
3. Trang edit: câu hỏi, RichTextEditor câu trả lời, thứ tự sort
4. Link xem trang public /faq và /faq-tcg
```

### Lib

- `app/lib/faq.server.ts`
- `app/lib/faq.utils.ts`

### Migration

- `migrations/0022_faq_items.sql`

## Liên kết

- [10-blogs.md](./10-blogs.md) — Nội dung blog
