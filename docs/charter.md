# Technical Charter

## Langages & stack
- .NET 8/9 — C# (+ F# selon contexte)
- EF Core (base de données: **dépend du projet**)
- Observabilité: **Serilog + Seq + CorrelationId**

## Qualité & tests
- **TDD** sur nouveau code: **100% couverture**.
- Existant: **≥ 80%** (progression par opportunité).
- Types: unitaires >> intégration >> e2e si nécessaire.
- Testcontainers pour intégration si DB/infra.

## Git & PR
- **GitFlow**: `main`, `develop`, `feature/*`, `release/*`.
- PR **obligatoire**: 1–2 reviewers, build+tests+analyzers **OK**, Quality Gate (Sonar ou équivalent) **OK**.
- Taille de PR raisonnable (< ~400 lignes). Description: **Contexte / Décision / Tests / Impacts**.

## CI/CD
- **Continue**: une feature finie, testée, validée ⇒ **livrée**.
- Pipeline minimal: restore → build → tests+coverage → analyzers → (option Sonar) → artefacts Docker (si besoin).
- Secrets: **User Secrets** local, **env vars** en CI/CD. Aucun secret dans le code.

## Logs & Observabilité
- Serilog enrichi (UserId, CorrelationId, RequestId, Version).
- Niveaux: Dev=Information, PRD=Warning+Error; **Noisy logs** interdits.
- CorrelationId propagé (HTTP headers, background jobs).

## Sécurité
- Pas de secrets en repo. SBOM/dep scan via Dependabot.
- Fail fast sur vulnérabilités critiques.

## Dette technique
- **10–20%** du temps alloué.
- Kanban séparé “Tech Debt” avec impact/risque.