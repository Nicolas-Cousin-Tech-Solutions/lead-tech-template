# ADR 002 — Stratégie Qualité & Tests

## Décision
- **TDD** sur tout nouveau code ⇒ **100% couverture**.
- Existant ⇒ **≥ 80%** couverture, progression continue.
- Gate PR: build, tests, analyzers, **Quality Gate Sonar** (ou équivalent) **OK**.
- **10–20%** de capacité réservée à la dette technique.

## Justification
Assurer la **vitesse durable** (ne pas sacrifier la qualité sous pression).

## Impacts
+ Confiance dans les refactorings, onboarding plus rapide  
- Discipline nécessaire, investissement initial

## Mesure
- Coverage publié en CI, tendance suivie par repo.
- Comptabiliser la capacité “dette” par sprint/itération.
