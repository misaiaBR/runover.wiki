# Instalação e execução

Requisitos: Python 3.12.10, Flutter 3.47.2, Dart 3.13.2 e, para Android, JDK 17 + Android SDK. Recomenda-se FVM (ver `.fvmrc`).

## Backend (PowerShell, a partir da raiz)

```powershell
py -3.12 -m venv backend\.venv
backend\.venv\Scripts\python.exe -m pip install -r backend\requirements-dev.txt
Set-Location backend
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

API local em `http://127.0.0.1:8000`; `/health` verifica. SQLite por padrão (`DATABASE_URL` ausente); Neon via `DATABASE_URL` em produção.

## App

```powershell
Set-Location app
flutter pub get --enforce-lockfile
flutter run -d chrome --dart-define=API_BASE=http://127.0.0.1:8000
```

Emulador Android: `API_BASE=http://10.0.2.2:8000`. Aparelho físico: IP da rede local. APK: `flutter build apk --release --dart-define=API_BASE=...`.

## Deploy

Push na `main` publica no Render (Dockerfile compila o Flutter Web e serve junto da API). Banco Neon nunca é criado pelo deploy — `DATABASE_URL` é segredo preservado.
