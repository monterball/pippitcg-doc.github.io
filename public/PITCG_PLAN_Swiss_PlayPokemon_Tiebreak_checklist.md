# Swiss Tiebreak — Chuẩn Play! Pokémon (Solution Review)

**Trạng thái:** DRAFT — chờ BTC / PO review trước khi code  
**Phạm vi:** Chỉ giải Swiss **mới** (sau khi deploy). Không backfill giải đã chạy (vd. Pippi 19/7).  
**Tham chiếu rulebook:** Play! Pokémon Tournament Operation Procedures §3.1.4.1 (Determining Tiebreakers)  
**Plan Cursor:** `audit_swiss_tiebreakers_cbeb6518`

---

## 1. Mục tiêu

Sửa bảng xếp hạng / seed top cut Swiss cho khớp **Play! Pokémon**, vì hệ thống hiện tại:

1. Đưa **Win Streak (chuỗi thắng từ cuối giải)** lên trước Op Win % → ưu tiên người thắng muộn (vd. Frose) hơn người thắng sớm / nhánh khó (vd. Thắng Đặng).
2. Dùng hierarchy kiểu **MTG** (GW% / OGW%) + sàn **33%**, không phải hierarchy Play! Pokémon.

---

## 2. Thứ tự xếp hạng đề xuất (sau khi ship)

| Ưu tiên | Tên | Ý nghĩa ngắn |
|--------:|-----|----------------|
| **1** | **Match Points (MP)** | Điểm trận cuối Swiss. PITCG giữ W=+3, D=+1, L=0, Bye=+3. Ai nhiều MP hơn xếp trên. |
| **2** | *(Tardiness — bỏ qua)* | Rulebook xếp người đến muộn xuống dưới. Giải online Pippi **không áp dụng**. |
| **3** | **Opponents’ Win % (Op Win % / OWP)** | Trung bình tỷ lệ thắng của **mọi đối thủ đã gặp**. Sàn **25%**. |
| **4** | **Opponents’ Opponents’ Win % (Op Op Win % / OOWP)** | Trung bình **Op Win %** của các đối thủ đã gặp. |
| **5** | **Head-to-Head (H2H)** | Chỉ khi **đúng 2** người còn hòa **và** đã đấu nhau → người thắng xếp trên. |
| **6** | **Standing of last opponent** | So hạng đối thủ vòng Swiss cuối mỗi người đã chơi — luôn tách được thứ hạng. |

**Pre-cut tiebreak** (đánh thêm trận tranh suất): chỉ khi vẫn đồng sau bước 5–6 (rất hiếm). Flow admin tạo TB / bỏ qua **giữ nguyên**.

### Không nằm trong sort

| Chỉ số | Lý do |
|--------|--------|
| Progressive Score | Play! Pokémon **không dùng**. Khác MP: PC = tổng điểm tích lũy sau từng vòng. |
| Win Streak (chuỗi cuối) | Không có trong rulebook; đang làm lệch top cut. Có thể vẫn lưu cho achievement, **không** xếp hạng. |
| GW% / OGW% (ván đấu) | Hierarchy MTG; thay bằng Op Win % / Op Op Win %. |

---

## 3. Match Points vs Progressive Score (để khỏi nhầm)

| | Match Points | Progressive Score |
|--|--------------|-------------------|
| Có trong Play! Pokémon? | **Có** (xếp hạng chính theo record/điểm) | **Không** |
| Là gì? | Điểm / thành tích **cuối** Swiss (vd. 4–2 → 12 MP) | Tổng điểm **sau mỗi vòng** cộng dồn |
| Ví dụ cùng 4–2 | Cả hai đều 12 MP | Thắng sớm (WWWWLL) PC cao hơn thua sớm (LLWWWW) |

Solution này: **giữ MP**, **không thêm** Progressive Score.

---

## 4. Công thức Op Win % / Op Op Win %

### 4.1 Win % của một player P (dùng khi lấy resistance)

- Player **chơi đủ** số vòng Swiss của giải:  
  `win% = wins / totalSwissRounds`, rồi `max(..., 0.25)`.  
  (Bye tính là win cho record; denominator = tổng vòng Swiss giải.)
- Player **drop** giữa giải:  
  `win% = wins / roundsPlayed`, rồi **clamp** vào `[0.25, 0.75]`.
- Khi tính Op Win % của người khác: **bye không tạo đối thủ** (không đưa “ảo” vào trung bình).

### 4.2 Op Win % của player A

Trung bình `win%` của mọi đối thủ A đã gặp (không bye).

### 4.3 Op Op Win % của player A

Trung bình **Op Win %** (không phải W–L thô) của mọi đối thủ A đã gặp.

### 4.4 Đổi so với code hiện tại

| | Hiện tại | Đề xuất |
|--|----------|---------|
| Floor | 33% | **25%** |
| Drop early | Không cap 75% | **Có** max 75% |
| Công thức gần đúng | `mp / (3 × matches)` | `wins / totalSwissRounds` (completed) |
| Chỉ số sau OWP | GW% → OGW% | **OOWP** → H2H → last opponent |

---

## 5. Ví dụ minh họa (từ feedback Pippi)

### 5.1 Lão Hạc vs Frose (cùng 4–2)

Cùng MP → xét **Op Win %** trước (không xét win streak cuối).

- Lão Hạc gặp nhánh mạnh hơn → Op Win % cao hơn → xếp trên Frose.
- Nếu Op Win % / OOWP vẫn hòa và họ đã đấu R1 → H2H: Lão Hạc thắng Frose → Lão Hạc trên.

### 5.2 Frose vs Thắng Đặng (cùng 4–2, case top cut)

Hiện tại: Frose chuỗi thắng cuối = 4, Thắng Đặng = 0 → Frose được ưu tiên (sai chuẩn Play! Pokémon).

Sau fix: cùng MP → so **Op Win %** (độ khó đối thủ). Chuỗi thắng sớm/muộn **không** là tiebreak riêng; ảnh hưởng gián tiếp qua việc gặp ai (OWP).

---

## 6. Phạm vi rollout (đã chốt)

- [x] Chỉ logic cho giải / lần recompute **sau deploy** (giải mới).
- [x] **Không** script backfill giải đã kết thúc.
- [x] **Không** đổi rank / top cut / PPoints lịch sử (Pippi 19/7 giữ nguyên).
- [ ] *(Tùy chọn sau)* Flag `tiebreak_ruleset` khóa rule cũ cho giải đang mở lúc deploy — **chưa làm** trừ khi yêu cầu thêm.

---

## 7. Thay đổi kỹ thuật dự kiến (khi approve)

| Layer | Việc |
|-------|------|
| Core | `app/lib/swiss-standings.ts` — sort mới; pure helpers Op Win % / OOWP / H2H |
| Server | `app/lib/standings.server.ts` — `recomputeStandings` ghi chỉ số mới |
| Pre-cut | `app/lib/pre-cut-tiebreak.ts` — “fully tied” = MP + Op Win % + OOWP (+ H2H không tách) |
| DB | Migration thêm `oowp_percent` (không đổi nghĩa `ogw_percent` thành OOWP) |
| UI | BXH admin/public: hiển thị Op Win % / Op Op Win %; bỏ “chuỗi thắng” như tiebreak |
| Docs | MASTER_PLAN §2.2, EndUser §10, `tournament-elo-business.mdc`, skill tournament-engine |
| Test | Unit floor 25%, drop 75%, bye, OOWP, H2H, regression “streak không vượt OWP” |
| Version | Bump SPEC + MASTER_PLAN theo `.cursor/VERSIONING.md` khi code xong |

**Không đổi:** Swiss pairing R1 random / R2+ cùng MP; ELO; flow chốt top cut / pre-cut UI.

---

## 8. Checklist triển khai (tick khi code)

- [ ] Pure logic Op Win % (25% / drop 75%) + OOWP + compare sort
- [ ] Head-to-Head + Standing of last opponent
- [ ] `recomputeStandings` persist `opw_percent` + `oowp_percent`; bỏ streak khỏi sort
- [ ] Migration `oowp_percent` + cập nhật `dataschema.md`
- [ ] Pre-cut “fully tied” theo chỉ số mới
- [ ] UI BXH (cột / chú thích rule)
- [ ] Unit tests + `npm test` standings / pre-cut
- [ ] Đồng bộ MASTER_PLAN / EndUser / rules / skill
- [ ] Version bump + link checklist vào `PITCG_SPEC.md` §3

---

## 9. Quyết định cần confirm khi review

Đánh dấu OK / sửa trước khi cho phép implement:

| # | Nội dung | Đề xuất | Reviewer |
|---|----------|---------|----------|
| A | Hierarchy Play! Pokémon như bảng mục 2 | Approve | ☐ |
| B | Floor Op Win % = **25%** (không giữ 33%) | Approve | ☐ |
| C | Bỏ Win Streak khỏi sort | Approve | ☐ |
| D | Không thêm Progressive Score | Approve | ☐ |
| E | Scope chỉ giải mới, không backfill | Approve | ☐ |
| F | MP giữ W=3 / D=1 / L=0 | Approve | ☐ |

**Ghi chú reviewer:** _(điền vào đây)_

---

## 10. Tóm tắt một dòng

> Swiss rank = **MP → Op Win % (25%) → Op Op Win % → H2H → last opponent**; không Progressive Score; không Win Streak; chỉ giải mới.
