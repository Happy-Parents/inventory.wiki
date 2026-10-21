# JSON API

Versioned REST API for the mobile app, living in the same Rails app as
ActiveAdmin. The admin UI and the API share models, interactions and Pundit
policies; only the controller layer differs.

Admin panel sign-in (password, Google, GitHub, Telegram) is described in
[[Authentication]]; this page covers the API only.

| What                 | Where                                   |
| -------------------- | --------------------------------------- |
| Swagger UI           | `/api/v1/docs`                          |
| OpenAPI document     | `/api/v1/openapi.yaml` (`swagger/v1/openapi.yaml`) |
| Controllers          | `app/controllers/api/v1/`               |
| Serializers          | `app/blueprints/api/v1/` (Blueprinter)  |
| Request specs / docs | `spec/requests/api/v1/`, `spec/swagger_helper.rb` |

## Authentication

| Endpoint                       | Auth          | Result                                   |
| ------------------------------ | ------------- | ---------------------------------------- |
| `POST /api/v1/session`         | —             | `{ email, password, device_name? }` → token pair (201) |
| `POST /api/v1/session/refresh` | —             | `{ refresh_token }` → new token pair     |
| `DELETE /api/v1/session`       | access token  | revokes the current session (204)        |
| `GET /api/v1/me`               | access token  | the signed-in admin                      |

A token pair is `{ token_type, access_token, expires_in, refresh_token, refresh_token_expires_at }`.
Sign-in is rate limited to 10 attempts and refresh to 30 per 3 minutes per IP.

**Access token** (`app/interactions/api_access_token.rb`): HS256 JWT, 15 minutes, signing
key derived from `secret_key_base`. Claims: `sub` (admin id), `sid` (session
id), `iat`, `exp`, `jti`, `iss`, `aud` — no roles or personal data;
authorization reads the admin from the database on every request. Validation is
stateless, so after sign-out an already issued access token keeps working until
it expires.

**Refresh token / session** (`ApiSession`): an opaque `<session id>.<secret>`
string valid for 30 days; only the SHA-256 digest of the secret is stored.
Every refresh replaces it and extends the session. Presenting a stale refresh
token for a known session is treated as theft: the session is revoked and the
device must sign in again. Sessions are deleted with their admin.

**Sign-in methods:** email + password today (`ApiSessions::StartWithPassword`). Each
session records its `provider`; adding Google/GitHub/Telegram/Apple means a new
interaction that verifies that provider's credential (e.g. an ID token),
resolves the admin, and calls `ApiSessions::Start.call(admin:, provider:)`, plus a
route for it.

Browser sessions are not accepted by the API, and API tokens don't work in
ActiveAdmin.

## Adding an endpoint

1. Route it inside `namespace :api / :v1` in `config/routes.rb`.
2. Add a controller in `app/controllers/api/v1/` inheriting `Api::V1::BaseController`.
   Every action must call `authorize` (enforced by `verify_authorized`); put
   business logic in `app/interactions/` as for the admin UI.
   Render resources with a [Blueprinter](https://github.com/procore-oss/blueprinter)
   blueprint in `app/blueprints/api/v1/` (`render json: FooBlueprint.render_as_hash(foo)`)
   rather than `as_json`/hashes, so the v1 representation is explicit and versioned.
   Read input through strong parameters (`params.expect`). Request bodies are
   JSON and sent flat; Rails' params wrapper nests them under the controller's
   singular name, e.g. `params.expect(session: %i[email password device_name])`.
3. Write an rswag request spec in `spec/requests/api/v1/` (`require
   'swagger_helper'`), covering each documented status code. Shared schemas go
   under `components.schemas` in `spec/swagger_helper.rb`.
4. Regenerate the document and commit it — CI fails when it is stale:

   ```bash
   RAILS_ENV=test bin/rails rswag:specs:swaggerize
   ```

Errors always look like `{ "error": { "code": "not_found", "message": "..." } }`;
use `render_error(:status_symbol)` with messages under `api.errors` in the locales.

Breaking changes go into a new `v2` namespace (its own `swagger/v2/openapi.yaml`
in `swagger_helper.rb`, mounted docs path and controllers) rather than editing v1.
