# Architecture — Vue d’ensemble

## Style
- **Clean Architecture** (Domain / Application / Infrastructure / API)
- Option “vertical slice” pour certaines features si pertinent.

## Diagramme (Mermaid — simplifié)
```mermaid
flowchart LR
  UI[API Minimal] --> APP[Application]
  APP --> DOM[Domain]
  APP --> INFRA[Infrastructure (EF Core, Adapters)]
  subgraph Cross-cutting
    LOG[Serilog/Seq]
  end
```

## Principes

- Dépendances entrantes uniquement vers Application/Domain.
- EF Core et IO confinés dans Infrastructure.
- Médiation (ex. MediatR) pour découplage commande/handler.
- Testabilité: Domain et Application testés sans IO.

<!-- TODO Nicolas: préciser la solution-type (projets .csproj) et conventions de noms -->