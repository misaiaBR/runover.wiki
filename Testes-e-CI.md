# Testes e CI

## Backend (raiz do repo)

```powershell
$env:PYTHONPATH = "backend"
python -m unittest discover -s backend/tests -v
python -m pytest backend/tests/test_password_reset.py backend/tests/test_claim_integrity.py -q
```

## App (`app/`)

```powershell
flutter analyze
flutter test
flutter build web --release --dart-define=API_BASE=https://runover.onrender.com
```

## Postman/Newman

```powershell
newman run backend/tests/postman/runover-api.postman_collection.json -e backend/tests/postman/runover-local.postman_environment.json
```

Requer banco limpo (o fluxo cadastra, encadeia token e termina excluindo a conta).

## CI (`.github/workflows/ci.yml`)

Jobs `backend` (SQLite + PostgreSQL), `flutter` (analyze, test, build web), `postman` (sobe a API e roda Newman). CodeRabbit revisa PRs; revisão velha não dispensa sozinha — avalie e dispense via API se for falso-positivo com tudo verde.
