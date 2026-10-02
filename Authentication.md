# Authentication

The app uses **hybrid authentication** for the admin panel: the same login
page offers both a classic email + password form and a **Sign in with
Google** button. An admin may use either — or only Google, because
**a password is not required** for an admin account.

There is only one kind of user, `Admin` (Devise scope `:admins`). There is no
self-registration and no password-reset flow: accounts are created by hand in
the admin panel, and the `admins` table itself acts as the whitelist.

## The two sign-in paths

| | Email + password | Google OAuth |
|---|---|---|
| Devise strategy | `:database_authenticatable` | `:omniauthable` (`omniauth-google-oauth2`) |
| Entry point | form on `/admin/login` | POST button on the same page |
| Who gets in | admin with a password set | any Google account whose email matches an existing `admins` row |
| Account creation | — | **never** auto-created; unknown emails are rejected with a flash message |

The Google callback is handled by
`app/controllers/admins/omniauth_callbacks_controller.rb`: it downcases the
email returned by Google, looks it up with `Admin.find_by(email:)`, and signs
the admin in only if the row exists. There is no domain (`hd`) restriction —
the whitelist is the `admins` table, nothing else.

## Passwords are optional

`Admin` overrides Devise's `password_required?`
(`app/models/admin.rb`):

```ruby
def password_required?
  password.present? || password_confirmation.present?
end
```

So an admin can be created (and edited) with the password fields left blank:

- **Blank on create** — the account is Google-only. `encrypted_password`
  stays `""`, and Devise's `valid_password?` always fails for a blank hash,
  so the password form simply never works for that account. This is the
  recommended way to create admins.
- **Filled in** — the password is validated (`:validatable`, minimum 6
  characters) and the admin can use either path.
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
`:omniauthable` (provider `:google_oauth2`).

Deliberately **not** enabled: `:registerable` (no sign-up),
`:recoverable` (no "forgot password" emails — a locked-out admin signs in
with Google or has a super admin set a new password), `:confirmable`,
`:lockable`.

## Where the pieces live

| | |
|---|---|
| Model + modules | `app/models/admin.rb` |
| Google callback | `app/controllers/admins/omniauth_callbacks_controller.rb` |
| Login page | `app/views/active_admin/devise/sessions/new.html.erb` |
| Routes | `config/routes.rb` (`devise_for :admins` with the custom callbacks controller) |
| Provider config | `config/initializers/devise.rb` (`config.omniauth :google_oauth2, …`) |
| OAuth credentials | `Rails.application.credentials.dig(:google_oauth, :client_id / :client_secret)` |
| ActiveAdmin hooks | `config/initializers/active_admin.rb` (`authenticate_admin!` / `current_admin`) |
| Gems | `devise`, `omniauth-google-oauth2`, `omniauth-rails_csrf_protection` |

The Google button is a `button_to` (POST) and the app bundles
`omniauth-rails_csrf_protection`, so the OAuth request phase is protected
against CSRF/CVE-2015-9284 — do not change it to a GET link.

The Google Cloud OAuth client (authorized redirect URI
`…/admins/auth/google_oauth2/callback`) is configured in the Google Cloud
Console; its client id/secret live in the encrypted Rails credentials per
environment.
