# Lead Tech Template — Nicolas Cousin

Base de projet **Clean Architecture** avec standards Lead Tech :
- Décisions **documentées** (ADR)
- **Qualité**: TDD sur nouveau code (100%), 80% min sur l'existant
- **GitFlow**: `main`, `develop`, `feature/*`, `release/*`
- **CI continue**: build, tests, analyzers, coverage, (Sonar en option)
- **Observabilité**: Serilog + Seq + corrélation
- **Dette**: 10–20% du temps réservé

## Démarrer
1. Cloner le repo, renommer le projet.
2. Lire `/docs/charter.md` et compléter les TODO.
3. Créer 2–3 ADR initiaux (exemples fournis).
4. Activer la CI GitHub Actions (voir `.github/workflows/ci-dotnet.yml`).

## Docs
- [Architecture](./docs/architecture.md)
- [Tech Charter](./docs/charter.md)
- [Roadmap](./docs/roadmap.md)
- [ADR](./docs/adr/)
- [Manifeste Lead Tech](./lead-tech/manifesto.md)
