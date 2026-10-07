# Autenticação e OAuth

- **E-mail/senha**: bcrypt, JWT com carimbo de senha (troca de senha invalida sessões), throttle anti-força-bruta.
- **Google**: botão oficial (web) / nativo (Android); backend verifica assinatura e audiência (`GOOGLE_OAUTH_CLIENT_IDS`). IDs no `Dockerfile` via `--dart-define` (públicos) — ver `AUTH_PROVIDERS.md`.
- **Apple**: removido do produto.
- **Recuperação**: código SMTP2GO; sem `SMTP2GO_API_KEY`/`MAIL_FROM_EMAIL` nada sai (o boot loga aviso).
- **Exclusão e portabilidade (LGPD)**: `DELETE /users/me` (duas etapas no app) e `GET /users/me/export`.
- **Consentimento OAuth**: página pública em `/privacidade`; domínios e URLs em `AUTH_PROVIDERS.md`.
