# Project Rules — Personal AI Life OS

## Architecture
- Unified single-file Hebrew RTL (`dir="rtl"`) web app (`index.html`) backed by Supabase (`wglpsjdqpssrghpgdbue`).
- **Shared table:** `expenses` (uses `is_household_member()` RLS so both spouses share household expenses).
- **Private tables:** `tasks` and `watchlist` (use strict `auth.uid() = user_id` RLS so each user's tasks & stocks remain private).

## Security & Privacy
- Only `SUPABASE_URL` and the public `Publishable (anon)` key may appear in frontend code—never `service_role`, DB passwords, or personal emails.
- Sanitize all user-rendered text with `escapeHtml()` or `.textContent`.
- Every new table must have RLS enabled + `REVOKE ALL FROM anon`.
- Keep public repo commits on GitHub `noreply` email (`318407601+ozylberg-netizen@users.noreply.github.com`).
