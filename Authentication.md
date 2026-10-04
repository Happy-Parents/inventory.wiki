# Authentication

The app uses **hybrid authentication** for the admin panel: the login page
offers a classic email + password form, two SSO buttons — **Sign in with
Google** and **Sign in with GitHub** — and the **Telegram Login Widget**. An
admin may use any of the four — or SSO only, because **a password is not
required** for an admin account.

There is only one kind of user, `Admin` (Devise scope `:admins`). There is no
self-registration and no password-reset flow: accounts are created by hand in
the admin panel, and the `admins` table itself acts as the whitelist.

## The four sign-in paths

| | Email + password | Google OAuth | GitHub OAuth | Telegram |
|---|---|---|---|---|
| Devise strategy | `:database_authenticatable` | `:omniauthable` (`omniauth-google-oauth2`) | `:omniauthable` (`omniauth-github`) | `:omniauthable` (custom strategy, `lib/omniauth/strategies/telegram.rb`) |
| Entry point | form on `/admin/login` | POST button on the same page | POST button on the same page | Telegram Login Widget on the same page |
| Who gets in | admin with a password set | any Google account whose email matches an `admins` row | any GitHub account whose **primary verified** email matches an `admins` row | any Telegram account whose id matches `admins.telegram_id` (**linked beforehand** from My Account) |
| Account creation | — | **never** auto-created | **never** auto-created | **never** auto-created |

All OAuth callbacks land in
`app/controllers/admins/omniauth_callbacks_controller.rb`. Google and GitHub
share `sign_in_with_email`, which delegates to the `ResolveAdminByEmail`
interaction (`app/interactions/resolve_admin_by_email.rb`): it downcases the
email the provider returned, looks it up with `Admin.find_by!(email:)`, and
signs the admin in only if the row exists. Unknown emails get a flash message
and no account. There is no domain restriction on either provider — the
whitelist is the `admins` table, nothing else.

### GitHub email matching

The provider is configured with `scope: 'user:email'`, which lets
`omniauth-github` read the account's email list over the API and expose the
**primary verified** address even when the GitHub profile email is set to
private. Two consequences:

- an admin's GitHub **primary** email (github.com → Settings → Emails) must
  equal the email on their `admins` row — a matching secondary address is not
  enough;
- GitHub's "Keep my email addresses private" setting does not interfere; it
  only affects commit attribution.

## Telegram

Telegram works differently from Google/GitHub in two fundamental ways:

- **No email.** Telegram does not expose an email address, so the whitelist
  match is on `admins.telegram_id` (Telegram's numeric account id), not on
  email. An admin must therefore **sign in by another method first and link
  Telegram** before one-click Telegram login works; trying to sign in with an
  unlinked account redirects back to the login page with
  *"This Telegram account is not linked to any admin…"*
  (`devise.omniauth_callbacks.telegram_not_linked`).
- **No OAuth redirect dance.** There is no `omniauth-telegram` gem and no
  request phase: the login page embeds the official [Telegram Login
  Widget](https://core.telegram.org/widgets/login)
  (`app/views/admin/_telegram_widget.html.erb` — a
  `telegram.org/js/telegram-widget.js` script tag with the bot username and
  `data-auth-url`). After the user authorizes in Telegram, the widget
  redirects the browser straight to `GET /admin/auth/telegram/callback` with
  the signed fields `id, first_name, last_name, username, photo_url,
  auth_date, hash` as query params.

### Signature verification

The hand-written strategy `OmniAuth::Strategies::Telegram`
(`lib/omniauth/strategies/telegram.rb`) validates every callback before any
lookup happens:

1. `id`, `hash` and `auth_date` must be present (`fail!(:missing_fields)`);
2. the `hash` param must equal `HMAC-SHA256(check_string,
   SHA256(bot_token))` computed over the sorted non-empty data fields, per
   Telegram's spec — compared with `Rack::Utils.secure_compare`
   (`fail!(:invalid_signature)`);
3. `auth_date` must be no older than `auth_date_ttl`, **300 seconds** by
   default — deliberately strict for an admin panel
   (`fail!(:session_expired)`).

Because the widget bypasses the OmniAuth request phase (plain GET, no CSRF
token), this HMAC + TTL check is what guarantees the callback genuinely comes
from Telegram. Failures redirect to the login page via the shared
`devise.omniauth_callbacks.failure` message.

### Sign-in vs. linking — one callback, two behaviours

`Admins::OmniauthCallbacksController#telegram` dispatches on session state:

- **Signed out → sign in.** `ResolveAdminByTelegram.call(omniauth_hash)`
  (`app/interactions/resolve_admin_by_telegram.rb`) finds the admin by
  `telegram_id`, refreshes the stored `telegram_username`, and the controller
  signs the admin in. No row → the `telegram_not_linked` flash above.
- **Signed in → link.** `ConnectTelegram.call(current_admin, omniauth_hash)`
  (`app/interactions/connect_telegram.rb`) saves `telegram_id` +
  `telegram_username` on the current admin and redirects to My Account with
  *"Telegram connected…"*. A Telegram account already linked to a different
  admin trips the unique index on `admins.telegram_id` and produces
  *"That Telegram account is already linked to another admin."*

### My Account page

**My Account** (`/admin/my_account`, `app/admin/my_account.rb`) carries the
Telegram panel: not connected → the same login widget (signed in, it links
instead of signing in); connected → "Connected as @username" plus a
**Disconnect** button (`DELETE /admin/my_account/disconnect_telegram`), which
nils both telegram columns.

### Storage

Migration `db/migrate/20261002190818_add_telegram_to_admins.rb` adds to
`admins`: `telegram_id` (bigint, **unique index**) and `telegram_username`
(string, display-only — it may change on Telegram's side and is refreshed on
each Telegram sign-in).

## Passwords are optional

`Admin` overrides Devise's `password_required?`
(`app/models/admin.rb`):

```ruby
def password_required?
  password.present? || password_confirmation.present?
end
```

So an admin can be created (and edited) with the password fields left blank:

- **Blank on create** — the account is SSO-only. `encrypted_password`
  stays `""`, and Devise's `valid_password?` always fails for a blank hash,
  so the password form simply never works for that account. This is the
  recommended way to create admins.
- **Filled in** — the password is validated (`:validatable`, minimum 6
  characters) and the admin can use any path.
- **Blank on edit** — the current password (or its absence) is kept.

The form hint in the admin panel says the same: *"Optional — leave blank for
Google-only sign-in. When editing, blank keeps the current password."*

## Managing admins

Admins are managed in the admin panel itself (`app/admin/admins.rb`,
menu **Налаштунки → Admins**): email, role (`manager` / `super admin`) and
the optional password. Roles are authorization, not authentication — both
roles sign in the same way. Each admin links their own Telegram account from
**My Account**, not from the Admins page.

## Devise configuration

Enabled modules (`app/models/admin.rb`):
`:database_authenticatable`, `:rememberable`, `:validatable`,
`:omniauthable` (providers `:google_oauth2`, `:github`, `:telegram`).

Deliberately **not** enabled: `:registerable` (no sign-up),
`:recoverable` (no "forgot password" emails — a locked-out admin signs in
with Google or GitHub, or has a super admin set a new password),
`:confirmable`, `:lockable`.

## Where the pieces live

| | |
|---|---|
| Model + modules | `app/models/admin.rb` |
| OAuth callbacks | `app/controllers/admins/omniauth_callbacks_controller.rb` (all three providers) |
| Whitelist lookups | `app/interactions/resolve_admin_by_email.rb` (Google/GitHub), `app/interactions/resolve_admin_by_telegram.rb`, `app/interactions/connect_telegram.rb` |
| Telegram strategy | `lib/omniauth/strategies/telegram.rb` (explicitly `require`d at the top of `config/initializers/devise.rb` — `lib/omniauth` is excluded from autoloading in `config/application.rb`) |
| Login page | `app/views/active_admin/devise/sessions/new.html.erb` |
| Telegram widget / status partials | `app/views/admin/_telegram_widget.html.erb`, `_telegram_status.html.erb` |
| My Account page | `app/admin/my_account.rb` (Telegram panel + `disconnect_telegram` action) |
| Routes | `config/routes.rb` (`devise_for :admins` with the custom callbacks controller) |
| Provider config | `config/initializers/devise.rb` (`config.omniauth :google_oauth2 / :github / :telegram`) |
| OAuth credentials | `Rails.application.credentials.dig(:oauth, :google / :github / :telegram, …)` — Google/GitHub: `client_id` / `client_secret`; Telegram: `bot_username` / `bot_token` |
| Flash messages | `config/locales/devise.{en,uk}.yml` (`omniauth_callbacks.telegram_linked / telegram_taken / telegram_not_linked / failure / not_authorized`) |
| ActiveAdmin hooks | `config/initializers/active_admin.rb` (`authenticate_admin!` / `current_admin`) |
| Gems | `devise`, `omniauth-google-oauth2`, `omniauth-github`, `omniauth-rails_csrf_protection` (no gem for Telegram) |
| Specs | `spec/requests/admin/authentication_spec.rb` (all four paths), `spec/lib/omniauth/strategies/telegram_spec.rb`, `spec/interactions/*_spec.rb` |

The Google and GitHub buttons are `button_to` (POST) and the app bundles
`omniauth-rails_csrf_protection`, so their OAuth request phase is protected
against CSRF/CVE-2015-9284 — do not change them to GET links. The Telegram
widget necessarily uses a GET callback instead; its protection is the HMAC
signature + `auth_date` TTL described above.

## Provider-side configuration

**Google** — the OAuth client (authorized redirect URI
`…/admin/auth/google_oauth2/callback`) is configured in the Google Cloud
Console; its client id/secret live in the encrypted Rails credentials per
environment under `oauth.google`.

**GitHub** — two OAuth Apps under the GitHub organization (Settings →
Developer settings → OAuth Apps), because a GitHub OAuth App accepts exactly
one callback URL:

| OAuth App | Callback URL | Credentials file |
|---|---|---|
| production | `https://inventory.happy-parents.ua/admin/auth/github/callback` | `credentials:edit --environment production`, key `oauth.github` |
| dev | `http://localhost:3000/admin/auth/github/callback` | `credentials:edit --environment development`, key `oauth.github` |

GitHub matches the redirect URI strictly (scheme, host, port, path) — a
"redirect_uri is not associated" error on the GitHub consent page means the
app was started on a host/port that doesn't match the registered callback, or
the wrong environment's client id is in use. Client secrets are shown once at
generation time; they live in the team password manager alongside the
credentials keys.

**Telegram** — two bots created via [@BotFather](https://t.me/BotFather),
because the login widget is tied to the domain registered on the bot
(BotFather → `/setdomain`):

| Bot | Domain (`/setdomain`) | Credentials file |
|---|---|---|
| `hp_inventory_admin_bot` (production) | `inventory.happy-parents.ua` | `credentials:edit --environment production`, key `oauth.telegram` |
| `hp_inventory_develop_bot` (dev) | `localhost:3000` | `credentials:edit --environment development`, key `oauth.telegram` |

Each credentials entry holds `bot_username` (rendered into the widget) and
`bot_token` (the HMAC secret — same token BotFather issues for the Bot API).
If the widget button does not render at all on the login page, the usual
cause is a domain mismatch: the app is running on a host/port that is not the
bot's registered domain, or the other environment's bot is configured.
Revoking the token via BotFather (`/revoke`) invalidates all outstanding
widget signatures immediately.
