# Xác thực — Login / Register / Logout

[← Mục lục](../README.md)

## Dành cho ai

- **Khách** — chưa có tài khoản, cần đăng ký hoặc đăng nhập để dùng deck builder, profile, đăng ký giải.
- **Người chơi đã đăng nhập** — truy cập `/login` hoặc `/register` sẽ được chuyển thẳng tới Hồ sơ (hoặc trang bạn định vào trước đó).

## Hướng dẫn sử dụng

### Đăng nhập (`/login`)

1. Mở **Đăng nhập** từ menu hoặc truy cập `/login`.
2. Nhập **tên đăng nhập hoặc email** và **mật khẩu**.
3. Nếu trang hiện hộp reCAPTCHA, tick xác nhận **Tôi không phải robot**.
4. Bấm **Đăng nhập**.
5. Thành công → chuyển tới Hồ sơ (`/profile`) hoặc trang bạn đang cố vào (ví dụ trang đăng ký giải).

### Đăng ký (`/register`)

1. Từ menu chọn **Đăng ký** hoặc vào `/register` (URL `/sign-up` tự chuyển về đây).
2. Điền **tên đăng nhập**, **email**, **mật khẩu**, **họ tên** và các trường bắt buộc khác.
3. Hoàn thành reCAPTCHA nếu có.
4. Bấm **Đăng ký** — tài khoản được tạo với vai trò người chơi và tự đăng nhập.
5. Hệ thống gán rank PPoints ban đầu theo ELO mặc định.

### Đăng xuất

1. Khi đã đăng nhập, bấm **Đăng xuất** trên thanh menu.
2. Phiên làm việc kết thúc, bạn về Trang chủ.

## Quy trình thao tác

1. Khách vào trang cần đăng nhập (ví dụ `/decks/new`) → bị chuyển `/login?returnTo=...`.
2. Đăng nhập thành công → tự quay lại URL trong `returnTo`.
3. Chưa có tài khoản → bấm link **Đăng ký** trên form đăng nhập → hoàn tất đăng ký → vào Hồ sơ.
4. Quên mật khẩu — liên hệ BTC/quản trị (chưa có luồng tự phục hồi trên site).
5. BTC/Admin đăng nhập cùng form → thấy thêm **Quản trị** trên menu.

## Lưu ý & câu hỏi thường gặp

**Đăng nhập báo sai tên hoặc mật khẩu?**  
Kiểm tra Caps Lock, thử email thay cho username (hoặc ngược lại). Thông báo lỗi hiện trong hộp thoại trên form.

**Tên đăng nhập hoặc email đã tồn tại khi đăng ký?**  
Chọn tên khác hoặc dùng email chưa đăng ký.

**reCAPTCHA không hiện?**  
Thử tải lại trang hoặc tắt chặn script; reCAPTCHA chỉ bật khi server cấu hình.

**Tôi đã đăng nhập sao vẫn bị đẩy về `/login`?**  
Cookie phiên có thể hết hạn — đăng nhập lại. Kiểm tra trình duyệt không chặn cookie trang web.

---

## Thông tin kỹ thuật (Developer)

### URL & file

| URL | File | Auth |
|-----|------|------|
| `/login` | `app/routes/login.tsx` | Guest (đã login → redirect) |
| `/register` | `app/routes/register.tsx` | Guest |
| `/sign-up` | `app/routes/sign-up.tsx` | Redirect → `/register` |
| `/logout` | `app/routes/logout.tsx` | POST action |

### Quy trình BE — Login

```
Loader: nếu đã có session → redirect (profile hoặc returnTo)

Action POST:
1. Validate username/email + password
2. verifyRecaptcha (nếu bật)
3. SELECT users WHERE username/email, check password_hash
4. createSession → Set-Cookie
5. redirect returnTo hoặc /profile
```

### Quy trình BE — Register

```
Action POST:
1. Validate: username, email, password, full_name, recaptcha
2. Kiểm tra trùng username/email
3. INSERT users (role mặc định player)
4. syncUserRank — gán rank_level_id theo ELO
5. createSession + redirect
```

### Quy trình BE — Logout

```
Action POST (Form từ NavBar):
destroySession → xóa cookie → redirect /
```

### Quy trình FE

```
Login/Register:
1. LegacyAuthShell — layout 2 cột marketing
2. Form username/password hoặc form đăng ký đầy đủ
3. RecaptchaV2Checkbox
4. FormFeedbackDialog — lỗi từ actionData
5. Link chéo login ↔ register
6. returnTo giữ URL trang user định vào trước khi login
```

### Lib

- `app/lib/session.server.ts`
- `app/lib/password.server.ts`
- `app/lib/recaptcha.server.ts`
- `app/lib/rank.server.ts` — `syncUserRank`
- `app/lib/return-to.server.ts`

## Liên kết

- Hồ sơ sau đăng nhập: [04-profile.md](./04-profile.md)
- Organizer/admin sau login: [../admin/00-access-control.md](../admin/00-access-control.md)
