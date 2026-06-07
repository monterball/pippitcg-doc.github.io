# Chi tiết giải đấu (tabs)

[← Mục lục](../README.md)

## URL & file

**Layout:** `app/routes/tournaments.$tournamentId.tsx` — loader **public**, action **`requireUser`**

| Tab | URL | File |
|-----|-----|------|
| Tổng quan | `/tournaments/:id` | `_index.tsx` |
| Người tham gia | `.../participants` | `participants.tsx` |
| Bảng xếp hạng | `.../standings` | `standings.tsx` |
| Vòng loại | `.../matches` | `matches.tsx` |
| Chung kết | `.../brackets` | `brackets.tsx` |
| Người chiến thắng | `.../winner` | `winner.tsx` |
| Xem deck người chơi | `.../players/:uid/deck` | `players.$userId.deck.tsx` |
| In deck giải | `.../deck/print` | `...deck.print.tsx` |

*Tab Đăng ký:* `/tournaments/:id/register` — [10-tournament-register.md](./10-tournament-register.md)

## Quy trình BE — Loader (parent)

```
1. SELECT tournaments + organizer info + deadlines
2. participants — registrations JOIN users
3. standings — tournament_standings
4. matches — full list
5. loadTournamentPlayerDeckMap — snapshot deck tại giải
6. splitMatchesByPhase → swiss / topCut
7. buildBracketTree, resolveTournamentChampion, topCutPlacements
8. Session optional:
   - myDecks, myRegistration
   - deckChangeUi, deckNotice (register flow)
```

## Quy trình FE — Header & tabs

```
LegacyTournamentDetailHeader:
- Tên giải, BTC, mô tả, venue
- CTA Đăng ký → /register (nếu upcoming + không master)
- Tab nav LegacyTournamentTabs

Tab visibility:
- matches: hasSwissMatches
- brackets: hasBracketMatches
- winner: hasChampion
- standings: hasStandings
```

## Tab Tổng quan

```
LegacyTournamentOverview:
- Thông tin giải, mô tả HTML
- BTC card, lịch, format
- Link deck participants
```

## Tab Người tham gia

```
LegacyTournamentParticipants:
- Danh sách approved (+ pending tùy policy)
- Avatar, username, archetype thumbnail
- Link deck snapshot /players/:uid/deck
```

## Tab Standings / Matches / Brackets / Winner

```
standings → LegacyTournamentStandings (rank, OPW, GW)
matches   → LegacyTournamentSwissMatches
brackets  → LegacyTournamentBrackets
winner    → LegacyTournamentWinner (podium top 1-2-3)
```

## Xem deck tại giải

```
Loader: load tournament deck snapshot hoặc user_deck_id lúc đăng ký
DeckViewPanel — read-only
Print: DeckPrintForm

API preview: GET /api/tournaments/:tid/players/:uid/deck-preview
```

## Lib

- `app/lib/tournament-matches.ts`
- `app/lib/tournament-deck-snapshot.server.ts`
- `app/lib/tournament-deck-routes.ts`
- `app/lib/tournament-deck-preview.server.ts`
- `app/components/tournament/*`

## Liên kết admin

- Vận hành: [../admin/13-tournament-operate.md](../admin/13-tournament-operate.md)
