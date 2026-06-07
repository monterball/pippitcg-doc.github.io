# FAQ

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| List | `/admin/faq` → `admin.faq._index.tsx` |
| Edit | `/admin/faq/:faqId` → `admin.faq.$faqId.tsx` |
| Quyền | `requireAdmin` |

## Mục đích

Quản lý câu hỏi thường gặp — category `general` ( `/faq` ) hoặc `tcg` ( `/faq-tcg` ).

## Quy trình BE

### Loader

```
listFaqItemsAdmin({ category filter })
getFaqItem(faqId)
```

### Action

| Intent | BE |
|--------|-----|
| `create` | `createFaqItem` → INSERT faq_items (question, answer_html, category, sort_order) |
| update (default) | `updateFaqItem` |
| `delete` | `deleteFaqItem` |

## Quy trình FE

```
1. Filter/tab General vs TCG
2. Form thêm FAQ nhanh trên list
3. Trang edit: câu hỏi, RichTextEditor câu trả lời, thứ tự sort
4. Link xem trang public /faq và /faq-tcg
```

## Lib

- `app/lib/faq.server.ts`
- `app/lib/faq.utils.ts`

## Migration

- `migrations/0022_faq_items.sql`
