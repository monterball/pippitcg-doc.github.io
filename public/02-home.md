# Trang chủ

[← Mục lục](../README.md)

## Dành cho ai

- **Khách và người chơi** — điểm vào chính của PIPPI TCG, xem nhanh giải sắp diễn ra, deck nổi bật, top PPoints và video highlight.
- Không cần đăng nhập để xem; đăng nhập mở thêm lối tắt tới Hồ sơ và các tính năng cá nhân.

## Hướng dẫn sử dụng

1. Truy cập `/` — Trang chủ mở với banner hero và các khu vực nội dung.
2. **Giải sắp diễn ra / vừa kết thúc** — xem lưới thẻ giải, bấm vào một giải để vào trang chi tiết (`/tournaments/:id`).
3. **Deck công khai** — duyệt deck người chơi chia sẻ, bấm thẻ deck để xem chi tiết hoặc clone (nếu đã đăng nhập).
4. **Top người chơi** — xem 3 người đứng đầu PPoints; bấm **Xem bảng xếp hạng** hoặc tên người chơi để vào `/leaderboard/tcg` hoặc `/players/:username`.
5. **Video highlight** — xem carousel video, bấm để mở `/highlights` hoặc trang video cụ thể.
6. CTA trên hero — lối tắt tới **Giải đấu**, **Tạo deck** hoặc **Đăng ký** tùy nội dung hiển thị.

## Quy trình thao tác

1. Vào Trang chủ để nắm hoạt động cộng đồng gần đây.
2. Chọn giải quan tâm → xem thông tin → (nếu cần tham gia) đăng nhập → đăng ký deck tại trang giải.
3. Thấy deck hay → mở xem → clone về tài khoản để chỉnh sửa.
4. Theo dõi top PPoints → mở bảng xếp hạng đầy đủ hoặc hồ sơ từng người chơi.

## Lưu ý & câu hỏi thường gặp

**Tại sao tôi không thấy giải mình vừa tạo (BTC)?**  
Trang chủ chỉ hiển thị giải **công khai** và đủ điều kiện hiển thị hub — giải nháp hoặc chưa publish có thể chưa lên đây.

**Deck trên Trang chủ khác `/decks`?**  
Cùng nguồn deck `is_public=1`; Trang chủ chỉ lấy một phần nổi bật, danh sách đầy đủ ở `/decks`.

**Video không phát được?**  
Video thường nhúng/link YouTube — kiểm tra mạng và quyền truy cập YouTube.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| URL | File | Auth |
|-----|------|------|
| `/` | `app/routes/home.tsx` | Public (user optional) |

### Mục đích

Landing page: giải sắp tới / vừa xong, deck public nổi bật, top PPoints, video highlight.

### Quy trình BE — Loader

```
Parallel fetch:
1. getHubEventsList(DB, "tcg") — upcoming + recent
2. Public decks — user_decks WHERE is_public + join users/archetype
3. Top 3 users ORDER BY current_elo
4. listVideos — highlights
→ mapHubEvent cho LegacyHome format
```

### Quy trình FE

```
LegacyHome sections:
- Hero / CTA giải đấu, deck builder
- Grid giải sắp diễn ra (link /tournaments/:id)
- Deck public cards
- Top players snippet → /leaderboard/tcg
- Video carousel → /highlights
```

### Lib

- `app/lib/tournaments-hub.server.ts`
- `app/lib/user-decks-list.server.ts`
- `app/lib/video.server.ts`
- `app/components/legacy-home/LegacyHome.tsx`

## Liên kết

- Hub giải: [08-tournaments-hub.md](./08-tournaments-hub.md)
- Deck public: [03-deck-builder.md](./03-deck-builder.md)
- Bảng xếp hạng: [06-leaderboard.md](./06-leaderboard.md)
- Video: [12-content.md](./12-content.md)
