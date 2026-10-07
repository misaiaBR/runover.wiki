# Arquitetura

```
Flutter (Android/Web)  ──HTTPS──▶  FastAPI + Pydantic + SQLAlchemy ──▶ Neon (prod) / SQLite (dev)
     │                                        │
     │ SharedPreferences                      ├─ Alembic (migrações aditivas no boot)
     │ (sessão, rascunhos, flags)             └─ StaticFiles (serve o Flutter Web)
```

- **Frontend** (`app/lib`): telas, `services/` (API, localização, avatar), `state/app_state.dart`, `theme.dart` (claro/escuro).
- **Backend** (`backend/app`): `routers/` (auth, users, teams, territories, ranking, runs, location, notifications, imports), `services/` (scoring, scouts/spawns, mail, oauth), `geometry.py` (áreas, velocidade plausível 8,3 m/s), `core/` (config, database, security JWT).
- **Territórios**: polígonos GeoJSON + centroide + célula H3 (pré-filtro); selvagens determinísticos por hora/célula (estilo Pokémon GO), até 2/hora.
- **Pontuação** (`services/scoring.py`): quantidade × relevância (RN09), níveis, ranking recalculado por consulta.
