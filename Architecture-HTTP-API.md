# Architecture HTTP API

## Responsabilidade

O módulo `http_api` expõe o domínio via REST com Ktor.

- Rotas HTTP (`boards`, `steps`, `cards`, `scenarios`, `health`, `auth`).
- Serialização JSON e contratos OpenAPI.
- Middlewares: autenticação JWT, rate limit, status pages, métricas e tracing.

## Estrutura

- `Main.kt`: bootstrap da aplicação
- `plugins/*`: infraestrutura web transversal
- `routes/*`: endpoints e DTOs de request/response
- `di/AppModule.kt`: wiring de usecases e repositórios
- `adapters/EitherRespond.kt`: mapeamento `DomainError -> HTTP`

## Diagrama de Componentes

```mermaid
flowchart LR
    Client[Client] --> Routing[Ktor Routing]
    Routing --> Routes[Route Handlers]
    Routes --> UCs[Use Cases]
    Routes --> Either[EitherRespond]
    UCs --> Domain[Domain + Usecases]

    subgraph Cross-Cutting Plugins
      Auth[Authentication]
      Rate[RateLimit]
      Status[StatusPages]
      Obs[Observability]
      Metrics[Metrics]
      OpenAPI[OpenApi]
      Ser[Serialization]
    end

    Routing --> Auth
    Routing --> Rate
    Routing --> Status
    Routing --> Obs
    Routing --> Metrics
    Routing --> OpenAPI
    Routing --> Ser
```

## Diagrama de Sequência (POST /api/v1/cards)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as CardRoutes
    participant U as CreateCardUseCase
    participant G as GetCardUseCase

    C->>R: POST /api/v1/cards
    R->>U: execute(CreateCardCommand)
    U-->>R: Either<DomainError, cardId>
    alt success
      R->>G: execute(GetCardQuery)
      G-->>R: Either<DomainError, Card>
      R-->>C: 201 + CardResponse
    else error
      R-->>C: mapped status + error payload
    end
```

## Padrões de API

- Erros padronizados com `requestId`.
- Endpoints documentados em OpenAPI e Swagger (`/api.json`, `/swagger`).
- Rotas de negócio protegidas por JWT (exceto health e token dev, conforme config).
