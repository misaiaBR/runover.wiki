# API e endpoints

Base local `http://127.0.0.1:8000`, produção `https://runover.onrender.com`. Interativo: `/docs`, `/redoc`, schema em `/openapi.json`. Collection executável em `backend/tests/postman/`.

| Área | Principais |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/oauth/{provider}`, `POST /auth/forgot-password`, `POST /auth/reset-password` |
| Usuários | `GET/PATCH /users/me`, `GET /users/{username}`, `GET /users/me/history`, `GET /users/me/export`, `DELETE /users/me` |
| Equipes | `GET/POST /teams`, `GET /teams/mine`, `GET /teams/{id}`, `POST /teams/{id}/join` (202, vira pedido), `POST /teams/{id}/requests/{req}/approve\|reject`, `POST/DELETE /teams/{id}/admins`, `PATCH/DELETE /teams/{id}`, `POST /teams/leave` |
| Territórios | `GET /territories`, `GET /territories/nearby`, `GET /territories/wild`, `GET /territories/{id}`, `POST /territories/claim` (410, legado) |
| Corridas | `GET/POST /runs`, `GET /runs/progress`, `GET /runs/{id}`, `POST /import/nrc/runs` |
| Outros | `GET /ranking`, `GET /notifications`, `POST /location`, `GET /health`, `GET /privacidade` |

Auth via Bearer JWT. Recuperação por código de 12 dígitos (hash, 30 min, 5 tentativas, throttle 60 s). Exclusão exige sair das equipes; times de dono solo dissolvem.
