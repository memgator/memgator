# MemGator

> Capa de gobernanza y promoción de memoria para agentes AI.

## Quick Start (Dev)
```bash
docker compose -f compose.infra.yml up -d
docker compose -f compose.agents.yml up -d
```

## Estructura
- `.kiro/`      — Specs y steering para Kiro IDE
- `specs/`      — Contratos, políticas y decisiones arquitectónicas (fuente de verdad)
- `core/`       — MemGator core (Rust, open source)
- `adapters/`   — Adaptadores por agente cliente
- `premium/`    — Capa SaaS desacoplada (Fase 2+, repo privado)
- `dev-env/`    — Configuración del entorno de desarrollo local
- `tests/`      — Tests de integración y fitness functions

## Spec Workflow (Kiro)
Ver `.kiro/specs/` — cada feature tiene `requirements.md`, `design.md`, `tasks.md`
# test
