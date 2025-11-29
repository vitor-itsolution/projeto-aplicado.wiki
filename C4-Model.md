# 4. C4-1 – System Context

```mermaid
flowchart TB
    %% Estilos
    classDef person fill:#fef3c7,stroke:#d97706,color:#111;
    classDef system fill:#e0f2fe,stroke:#0284c7,color:#111;
    classDef external fill:#f3e8ff,stroke:#7c3aed,color:#111;
    classDef legacy fill:#ffe4e6,stroke:#be123c,color:#111;

    %% Atores Humanos
    User["Analistas de Operações / Desenvolvedores"]:::person

    %% Sistemas Externos e Internos Integrados
    ERP["ERP Corporativo (TOTVS / SAP)"]:::external
    CRM["CRM de Relacionamento"]:::external
    PortalPedidos["Portal de Pedidos"]:::external
    Logistica["Serviço de Logística e Expedição"]:::external
    Legado["Aplicações Legadas Internas"]:::legacy
    Microsservicos["Microserviços Modernos (.NET / Node.js)"]:::external

    %% Plataforma de Mensageria
    subgraph Platform["Plataforma de Mensageria Corporativa (RabbitMQ)"]
        API["Producer API"]:::system
        EventBus["RabbitMQ (Event Bus)"]:::system
        Portal["Management Portal"]:::system
        Consumers["Consumer Services\n(Serviços Consumidores)"]:::system
    end

    %% Relações com Plataforma
    User --> Portal

    ERP --> API
    CRM --> API
    PortalPedidos --> API
    Logistica --> API
    Legado --> API
    Microsservicos --> API

    API --> EventBus
    EventBus --> Consumers

    Consumers --> ERP
    Consumers --> CRM
    Consumers --> PortalPedidos
    Consumers --> Logistica
    Consumers --> Microsservicos
    Consumers --> Legado

``` 

---
# 5. C4-2 – Containers

```mermaid
flowchart TB

    %% ===================== PRODUTORES =====================
    subgraph ProducerSide["Produtores de Eventos"]
        ERP["ERP Corporativo\n(TOTVS / SAP)"]
        CRM["CRM de Relacionamento"]
        PortalPedidos["Portal de Pedidos"]
        Logistica["Serviço de Logística e Expedição"]
        Legado["Aplicações Legadas Internas"]
        Microsservicos["Microserviços Modernos\n(.NET / Node.js)"]
        ProducerAPI["Producer API\n(REST / gRPC)"]
    end

    ERP --> ProducerAPI
    CRM --> ProducerAPI
    PortalPedidos --> ProducerAPI
    Logistica --> ProducerAPI
    Legado --> ProducerAPI
    Microsservicos --> ProducerAPI

    %% ===================== MENSAGERIA =====================
    subgraph Messaging["Camada de Mensageria – RabbitMQ"]
        Rabbit["RabbitMQ\n(Exchanges + Queues)"]
        DLQ["Dead Letter Queues\n(Filas de Mensagens Mortas)"]
    end

    ProducerAPI --> Rabbit

    %% ===================== CONSUMIDORES =====================
    subgraph ConsumersSide["Serviços Consumidores (Microserviços)"]
        PedidoSvc["PedidoService"]
        EstoqueSvc["EstoqueService"]
        FaturamentoSvc["FaturamentoService"]
        ClienteSvc["ClienteService"]
        LogisticaSvc["LogisticaService"]
        NotificacaoSvc["NotificacaoService"]
    end

    Rabbit --> PedidoSvc
    Rabbit --> EstoqueSvc
    Rabbit --> FaturamentoSvc
    Rabbit --> ClienteSvc
    Rabbit --> LogisticaSvc
    Rabbit --> NotificacaoSvc
    Rabbit --> DLQ

    %% ===================== GESTÃO E OBSERVABILIDADE =====================
    subgraph Management["Gestão e Observabilidade"]
        Portal["Management Portal\n(Admin / Dashboard)"]
        EventStore["Event Store\n(CosmosDB / DynamoDB / SQL)"]
        Observability["Observability Stack\n(App Insights / Prometheus / Logs)"]
    end

    PedidoSvc --> EventStore
    EstoqueSvc --> EventStore
    FaturamentoSvc --> EventStore
    ClienteSvc --> EventStore
    LogisticaSvc --> EventStore
    NotificacaoSvc --> EventStore

    Portal --> EventStore
    Portal --> DLQ

    Observability --> PedidoSvc
    Observability --> EstoqueSvc
    Observability --> FaturamentoSvc
    Observability --> ClienteSvc
    Observability --> LogisticaSvc
    Observability --> NotificacaoSvc
    Observability --> ProducerAPI
    Observability --> Rabbit

```

---

# 6. C4-3 – Componentes (EventoProcessadorService)

```mermaid
flowchart TB

    %% ===================== CAMADAS =====================

    subgraph APILayer["API Layer – PedidoService"]
        Health["Endpoint: /health"]
        Metrics["Endpoint: /metrics"]
    end

    subgraph ApplicationLayer["Application Layer"]
        PedidoEventRouter["PedidoEventRouter"]
        PedidoEventHandler["PedidoEventHandler"]
        RetryManager["RetryManager"]
        DeadLetterHandler["DeadLetterHandler"]
    end

    subgraph DomainLayer["Domain Layer"]
        PedidoAgg["Aggregate: Pedido"]
        MensagemVO["Value Object: MensagemPedido"]
        ErroEvento["Entity: ErroProcessamentoEvento"]
        RegrasNegocio["Domain Service: Regras de Pedido"]
    end

    subgraph InfrastructureLayer["Infrastructure Layer"]
        RabbitConnector["RabbitMQ Connector\n(Consumer / Publisher)"]
        EventStoreRepo["Event Store Repository"]
        ERPClient["ERP Client\n(TOTVS / SAP API)"]
        PortalPedidosClient["Portal de Pedidos Client"]
        LogisticaClient["Logística Client"]
    end

    %% ===================== SISTEMAS EXTERNOS (REFERÊNCIA) =====================

    ERP["ERP Corporativo\n(TOTVS / SAP)"]
    PortalPedidos["Portal de Pedidos"]
    Logistica["Serviço de Logística e Expedição"]
    EventStore["Event Store\n(CosmosDB / DynamoDB / SQL)"]
    RabbitMQ["RabbitMQ\n(Exchange / Queue / DLQ)"]

    %% ===================== FLUXO INTERNO =====================

    %% API Layer apenas expõe status/metrics
    Health --> PedidoEventRouter
    Metrics --> PedidoEventRouter

    %% Conector de mensagem recebendo eventos do RabbitMQ
    RabbitMQ --> RabbitConnector
    RabbitConnector --> PedidoEventRouter

    %% Router decide qual handler chamar
    PedidoEventRouter --> PedidoEventHandler

    %% Handler interage com domínio
    PedidoEventHandler --> PedidoAgg
    PedidoEventHandler --> MensagemVO
    PedidoEventHandler --> RegrasNegocio
    PedidoEventHandler --> ErroEvento

    %% Persistência em Event Store
    PedidoEventHandler --> EventStoreRepo
    EventStoreRepo --> EventStore

    %% Integrações externas de negócio
    PedidoEventHandler --> ERPClient
    PedidoEventHandler --> PortalPedidosClient
    PedidoEventHandler --> LogisticaClient

    ERPClient --> ERP
    PortalPedidosClient --> PortalPedidos
    LogisticaClient --> Logistica

    %% Retry e DLQ
    PedidoEventHandler --> RetryManager
    RetryManager --> DeadLetterHandler
    DeadLetterHandler --> EventStoreRepo
    DeadLetterHandler --> RabbitMQ

```

---