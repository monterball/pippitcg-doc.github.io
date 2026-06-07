# Xác thực — Login / Register / Logout

[← Mục lục](../README.md)

## URL & file

| URL | File | Auth |
|-----|------|------|
| `/login` | `app/routes/login.tsx` | Guest (đã login → redirect) |
| `/register` | `app/routes/register.tsx` | Guest |
| `/sign-up` | `app/routes/sign-up.tsx` | Redirect → `/register` |
| `/logout` | `app/routes/logout.tsx` | POST action |

## Quy trình BE — Login

```
Loader: nếu đã có session → redirect (profile hoặc returnTo)

Action POST:
1. Validate username/email + password
2. verifyRecaptcha (nếu bật)
3. SELECT users WHERE username/email, check password_hash
4. createSession → Set-Cookie
5. redirect returnTo hoặc /profile
```

## Quy trình BE — Register

```
Action POST:
1. Validate: username, email, password, full_name, recaptcha
2. Kiểm tra trùng username/email
3. INSERT users (role mặc định player)
4. syncUserRank — gán rank_level_id theo ELO
5. createSession + redirect
```

## Quy trình BE — Logout

```
Action POST (Form từ NavBar):
destroySession → xóa cookie → redirect /
```

## Quy trình FE

```
Login/Register:
1. LegacyAuthShell — layout 2 cột marketing
2. Form username/password hoặc form đăng ký đầy đủ
3. RecaptchaV2Checkbox
4. FormFeedbackDialog — lỗi từ actionData
5. Link chéo login ↔ register
6. returnTo giữ URL trang user định vào trước khi login
```

## Lib

- `app/lib/session.server.ts`
- `app/lib/password.server.ts`
- `app/lib/recaptcha.server.ts`
- `app/lib/rank.server.ts` — `syncUserRank`
- `app/lib/return-to.server.ts`

## Liên kết admin

Organizer/admin sau login thấy link **Quản trị** → `/admin` ([00-access-control.md](../admin/00-access-control.md))
