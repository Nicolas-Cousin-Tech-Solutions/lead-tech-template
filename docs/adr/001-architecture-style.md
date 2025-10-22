# ADR 001 — Style d’architecture

## Contexte
Besoin d’un système modulaire, testable, évolutif (SaaS .NET).

## Options
1) Monolithe “anémique” rapide au départ  
2) **Clean Architecture** modulaire (Domain/Application/Infra/API)  
3) Microservices immédiats (coûteux au départ)

## Décision
Adopter **Clean Architecture** avec découplage fort et adapters côté Infra.  
Microservices seulement si justifié par des **contraintes d’échelle/domaines**.

## Conséquences
+ Testabilité élevée, evolvabilité, séparation claire  
- Complexité initiale (plusieurs projets, DI stricte)

## Suivi
Réévaluer à chaque milestone produit (charge/équipe/déploiement).
