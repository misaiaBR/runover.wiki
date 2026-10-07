# Fluxo de trabalho Git

- Remotos: `origin` (canônico, push) e `upstream` (espelho, leitura). `main` é produção (Render publica a cada push). Nunca commite direto nela.
- Antes de tudo: `git fetch origin --prune` (+ `pull --ff-only` na `main`).
- Branches `tipo/topico-kebab`: `fix/`, `feature/`, `docs/`, `ui/`, `chore/`. Nunca `codex/*` (automação).
- Commits em inglês, imperativo, sem prefixo (`Add compact footer to login screen`); um commit por mudança lógica (Flutter e backend separados).
- Push + PR contra `main` com checks da CI; merge por merge commit no GitHub (sem squash/rebase, sem self-merge sem pedido).
- Sincroniza com `git merge origin/main`; force-push só `--force-with-lease` na própria branch.
- Nunca: segredos no Git, arquivos gerados, novos Markdown fora do README (exceção: `AUTH_PROVIDERS.md`), merge/deploy/apagar remota sem pedido.
