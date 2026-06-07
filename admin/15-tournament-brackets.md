# Giải đấu — Lịch sử chung kết

[← Mục lục](../README.md)

## URL & file

| | |
|---|---|
| URL | `/admin/tournaments/:tournamentId/brackets` |
| Route | `admin.tournaments.$tournamentId.brackets.tsx` |
| Quyền | Kế thừa layout — `canManageTournament` |

## Mục đích

Xem **cây bracket top cut / loại trực tiếp** (read-only).

## Quy trình BE

```
Parent loader:
  splitMatchesByPhase → topCut matches
  buildBracketTree(topCut, playerDeckMap)
→ bracketTree truyền xuống tab
```

## Quy trình FE

```
1. AdminTournamentTabs — tab「Lịch sử chung kết」
2. LegacyTournamentBrackets hiển thị cây bracket
3. Tab chỉ hiện khi hasBracketMatches = true
```

## Lib

- `app/lib/tournament-matches.ts` — `buildBracketTree`
- `app/components/tournament/LegacyTournamentBrackets.tsx`

## Liên kết

Sinh vòng top cut: intent `cut` / `pair` — [13-tournament-operate.md](./13-tournament-operate.md)
