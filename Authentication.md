# Authentication

The app uses **hybrid authentication** for the admin panel: the login page
offers a classic email + password form plus two SSO buttons — **Sign in with
Google** and **Sign in with GitHub**. An admin may use any of the three — or
SSO only, because **a password is not required** for an admin account.

There is only one kind of user, `Admin` (Devise scope `:admins`). There is no
self-registration and no password-reset flow: accounts are created by hand in
the admin panel, and the `admins` table itself acts as the whitelist.

## The three sign-in paths

| | Email + password | Google OAuth | GitHub OAuth |
|---|---|---|---|
| Devise strategy | `:database_authenticatable` | `:omniauthable` (`omniauth-google-oauth2`) | `:omniauthable` (`omniauth-github`) |
| Entry point | form on `/admin/login` | POST button on the same page | POST button on the same page |
| Who gets in | admin with a password set | any Google account whose email matches an `admins` row | any GitHub account whose **primary verified** email matches an `admins` row |
| Account creation | — | **never** auto-created | **never** auto-created |

Both OAuth callbacks land in
`app/controllers/admins/omniauth_callbacks_controller.rb`, where a shared
`whitelist_sign_in` method downcases the email the provider returned, looks it
up with `Admin.find_by(email:)`, and signs the admin in only if the row
exists. Unknown emails get a flash message and no account. There is no domain
restriction on either provider — the whitelist is the `admins` table, nothing
else.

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
roles sign in the same way.

## Devise configuration

Enabled modules (`app/models/admin.rb`):
`:database_authenticatable`, `:rememberable`, `:validatable`,
`:omniauthable` (providers `:google_oauth2`, `:github`).

Deliberately **not** enabled: `:registerable` (no sign-up),
`:recoverable` (no "forgot password" emails — a locked-out admin signs in
with Google or GitHub, or has a super admin set a new password),
`:confirmable`, `:lockable`.

## Where the pieces live

| | |
|---|---|
| Model + modules | `app/models/admin.rb` |
| OAuth callbacks | `app/controllers/admins/omniauth_callbacks_controller.rb` (shared whitelist for both providers) |
| Login page | `app/views/active_admin/devise/sessions/new.html.erb` |
| Routes | `config/routes.rb` (`devise_for :admins` with the custom callbacks controller) |
| Provider config | `config/initializers/devise.rb` (`config.omniauth :google_oauth2, …` and `config.omniauth :github, …, scope: 'user:email'`) |
| OAuth credentials | `Rails.application.credentials.dig(:google_oauth, …)` / `…dig(:github_oauth, :client_id / :client_secret)` |
| ActiveAdmin hooks | `config/initializers/active_admin.rb` (`authenticate_admin!` / `current_admin`) |
| Gems | `devise`, `omniauth-google-oauth2`, `omniauth-github`, `omniauth-rails_csrf_protection` |
| Specs | `spec/requests/admin/authentication_spec.rb` (mocked OmniAuth for both providers) |

Both SSO buttons are `button_to` (POST) and the app bundles
`omniauth-rails_csrf_protection`, so the OAuth request phase is protected
against CSRF/CVE-2015-9284 — do not change them to GET links.

## Provider-side configuration

**Google** — the OAuth client (authorized redirect URI
`…/admin/auth/google_oauth2/callback`) is configured in the Google Cloud
Console; its client id/secret live in the encrypted Rails credentials per
environment under `google_oauth:`.

**GitHub** — two OAuth Apps under the GitHub organization (Settings →
Developer settings → OAuth Apps), because a GitHub OAuth App accepts exactly
one callback URL:

| OAuth App | Callback URL | Credentials file |
|---|---|---|
| production | `https://inventory.happy-parents.ua/admin/auth/github/callback` | `credentials:edit --environment production`, key `github_oauth:` |
| dev | `http://localhost:3000/admin/auth/github/callback` | `credentials:edit --environment development`, key `github_oauth:` |

GitHub matches the redirect URI strictly (scheme, host, port, path) — a
"redirect_uri is not associated" error on the GitHub consent page means the
app was started on a host/port that doesn't match the registered callback, or
the wrong environment's client id is in use. Client secrets are shown once at
generation time; they live in the team password manager alongside the
credentials keys.
