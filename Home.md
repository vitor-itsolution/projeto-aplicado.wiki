# Plataforma de Mensageria Corporativa (Event Hub Interno com RabbitMQ)

# 1. Introdução

A integração entre sistemas corporativos tornou-se um dos maiores desafios em arquiteturas modernas, especialmente em ambientes onde convivem aplicações legadas, microserviços recém-implementados, sistemas de terceiros e diversas soluções internas desenvolvidas ao longo do tempo. Na organização analisada, coexistem sistemas como:

- **ERP Corporativo (TOTVS/SAP)** – responsável por processos de vendas, estoque e faturamento.  
- **CRM de Relacionamento** – utilizado para atendimento ao cliente, campanhas e registro de interações.  
- **Portal de Pedidos** – aplicação web utilizada por clientes e parceiros para registrar demandas em tempo real.  
- **Serviço de Logística e Expedição** – módulo responsável por atualização de rastreamento, notas e transportadoras.  
- **Aplicações Legadas Internas** – rotinas de integração via scripts, jobs SQL e APIs monolíticas.  
- **Microserviços Modernos** – desenvolvidos em .NET e Node.js, responsáveis por novos domínios como preços, estoque distribuído e conciliação.  

Todos esses sistemas precisam compartilhar dados e eventos para manter processos de negócio integrados, como criação de pedidos, atualização de estoque, confirmação de faturamento, sincronização de clientes e notificações operacionais.

Historicamente, essas integrações foram implementadas de forma **ponto-a-ponto utilizando REST síncrono**, criando um cenário com:

- alto acoplamento entre sistemas,  
- dependência direta da disponibilidade dos serviços,  
- lentidão em momentos de pico,  
- falhas em cascata quando um serviço fica indisponível,  
- grande esforço manual para rastrear e corrigir erros,  
- dificuldade de evolução e manutenção devido ao crescimento desordenado das integrações.  

Esse ambiente fragmentado gerou retrabalho frequente, inconsistências operacionais e limitações para escalabilidade.

Para solucionar esse cenário, este trabalho propõe a criação de uma **Plataforma de Mensageria Corporativa (Event Hub Interno)** utilizando **RabbitMQ** como mecanismo central de troca de mensagens. O objetivo da solução é:

- **centralizar a entrega de eventos entre todos os sistemas envolvidos**,  
- **reduzir drasticamente o acoplamento** entre aplicações dependentes,  
- **promover uma arquitetura orientada a eventos**, capaz de absorver falhas e picos de carga,  
- **aumentar a resiliência, rastreabilidade e governança** das integrações,  
- **permitir que sistemas possam evoluir independentemente**, sem impactar todo o ecossistema corporativo.  

A adoção desta plataforma cria uma base sólida para evolução arquitetural, modernização contínua dos sistemas e suporte a novos requisitos de integração corporativa.

---

# 2. Problema de Negócio

A empresa enfrenta dificuldades significativas na comunicação entre sistemas internos. A ausência de uma camada intermediária de mensageria causa:

- Alto acoplamento entre sistemas  
- Falhas em cascata quando um sistema fica indisponível  
- Ausência de reprocessamento automático  
- Baixa observabilidade de integrações  
- Crescimento desordenado de integrações ponto-a-ponto  
- Lentidão na evolução de novos serviços e integrações  

Isso impacta diretamente áreas críticas como estoque, pedidos, faturamento e atendimento ao cliente, comprometendo a confiabilidade operacional e a escalabilidade da solução como um todo.

---

## 2.1 Objetivo

Criar uma **plataforma unificada de eventos** que atue como um **Event Hub interno**, utilizando **RabbitMQ** como broker de mensagens, com as seguintes capacidades:

- Processamento assíncrono  
- Suporte a alto volume de mensagens de negócio  
- Dead Letter Queue (DLQ) e retry automático  
- Governança centralizada de tópicos/filas e contratos de eventos  
- Observabilidade (logs, métricas e tracing distribuído)  
- Segurança robusta (autenticação, autorização e criptografia)  
- Padronização de integrações entre sistemas internos e externos  

---

# 3. Requisitos

## 3.1 Requisitos Funcionais (RF)

- **RF001:** Permitir que sistemas publiquem eventos em tópicos/filas específicas (exchanges + queues no RabbitMQ).  
- **RF002:** Suportar múltiplos tipos de eventos de negócio (ex.: `PedidoCriado`, `EstoqueAtualizado`, `ClienteRegistrado`).  
- **RF003:** Permitir que serviços consumidores assinem e processem eventos conforme regras de roteamento (bindings).  
- **RF004:** Armazenar histórico de eventos, status de processamento e erros em um Event Store.  
- **RF005:** Permitir reprocessamento manual e automático de mensagens que falharam (retry + DLQ).  
- **RF006:** Disponibilizar um dashboard de monitoramento (métricas, filas, DLQs, taxa de consumo, etc.).  
- **RF007:** Permitir criação e configuração de filas/tópicos via API ou interface administrativa.  
- **RF008:** Autenticar e autorizar produtores e consumidores com credenciais de aplicação e perfis de acesso.  
- **RF009:** Suportar modelos de consumo *pull* (consumidores conectados) e integração com *webhooks* quando aplicável.  
- **RF010:** Expor uma API REST para publicação de eventos (Producer API) e funções administrativas básicas.

---

## 3.2 Requisitos Não Funcionais (RNF)

### Escalabilidade
- **RNF001** – A plataforma deve suportar escalabilidade horizontal de consumidores e instâncias da Producer API.  
- **RNF002** – Deve suportar picos de carga sem impactar a experiência dos sistemas produtores (bufferização via filas).

### Disponibilidade
- **RNF003** – A solução deve garantir disponibilidade mínima de 99,5%.  
- **RNF004** – Falhas nos consumidores não devem bloquear a publicação de novos eventos.

### Segurança
- **RNF005** – Autenticação baseada em OAuth2 (client credentials) e/ou credenciais específicas para cada produtor/consumidor.  
- **RNF006** – Comunicação criptografada via TLS 1.2 ou superior.  
- **RNF007** – Auditoria de operações administrativas e rastreabilidade de eventos críticos.

### Observabilidade
- **RNF008** – Logs estruturados para todos os componentes.  
- **RNF009** – Tracing distribuído utilizando OpenTelemetry ou solução equivalente.  
- **RNF010** – Métricas de processamento (throughput, latência, tamanho de filas, número de falhas, etc.).

### Manutenibilidade
- **RNF011** – A solução deve adotar princípios de Clean Architecture nos microserviços.  
- **RNF012** – APIs documentadas com OpenAPI/Swagger, facilitando consumo e evolução.

---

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

# 7. ADRs – Decisões Arquiteturais

## ADR-001 – Adoção de Arquitetura Orientada a Eventos
**Decisão:** Adotar uma arquitetura orientada a eventos (Event-Driven Architecture) como base da integração entre sistemas.

**Contexto:** Integrações ponto-a-ponto síncronas via REST geram alto acoplamento, falhas em cascata e dificuldade de evolução.

**Justificativa:**

- Desacoplamento entre produtores e consumidores.

- Tolerância a falhas (fila como buffer).

- Melhor capacidade de escalar consumidores conforme demanda.

- Facilidade para inclusão de novos consumidores de eventos.

**Trade-offs:**

- Maior complexidade de observabilidade e troubleshooting.

- Necessidade de disciplina no desenho de contratos de eventos.

---

## ADR-002 – Uso de RabbitMQ como Event Bus

**Decisão:** Utilizar RabbitMQ como broker de mensagens central da Plataforma de Mensageria Corporativa.

**Contexto:** Havia a possibilidade de utilização de Apache Kafka ou serviços gerenciados como Azure Event Hubs, porém a necessidade é predominantemente de mensageria transacional, filas com processamento individual e mecanismos de retry/DLQ, não de streaming massivo de dados.

**Justificativa:** 

- Modelo de filas tradicional (AMQP) adequado para integrações de sistemas de negócio.

- Suporte nativo a exchanges, bindings, routing keys e DLQs, facilitando padrões como:

- Work Queue

- Pub/Sub

- Routing

- Retry + DLQ

- Simplicidade de operação e curva de aprendizado menor em comparação com Kafka.

- Ampla adoção no mercado, documentação madura e clientes em diversas linguagens.

- Pode ser hospedado on-premises ou em cloud (Azure, AWS, etc.) sem acoplamento a um único provedor.

**Trade-offs:**

- Não é otimizado para cenários de streaming de altíssimo volume e retenção longa de eventos como Kafka.

- Clusterização com alta disponibilidade requer configuração adequada de topologia (mirroring, quorum queues, etc.).

---

## ADR-003 – Producer API com API Gateway
**Decisão:** Centralizar a entrada de eventos via Producer API, exposta por um API Gateway.

**Justificativa:** 

- Padroniza autenticação, autorização e versionamento.

- Facilita o controle de contratos dos eventos.

- Permite inspeção e enriquecimento de metadados ao publicar no RabbitMQ.

**Trade-offs:**

- Introduz uma camada adicional no caminho de entrada, com pequena latência extra.

---

## ADR-004 – Clean Architecture nos Microserviços

**Decisão:** Adotar princípios de Clean Architecture (camadas Application, Domain, Infrastructure) para os microserviços consumidores.

**Justificativa:**

- Independência de frameworks e do próprio RabbitMQ no domínio.

- Melhor testabilidade das regras de negócio.

- Facilidade de evolução, substituição de tecnologias de mensageria ou persistência no futuro.

**Trade-offs:**

- Estrutura inicial de código mais elaborada.

- Requer disciplina das equipes no respeito às fronteiras de camadas.

---

## ADR-005 – OpenTelemetry

**Decisão:**  Utilizar OpenTelemetry (ou solução equivalente suportada pela plataforma) para rastreabilidade e métricas distribuídas.

**Justificativa:**

- Permite rastrear o caminho de um evento desde o produtor, passando pelo RabbitMQ, até os consumidores.

- Facilita a identificação de gargalos e falhas.

- Integra-se bem com ferramentas de observabilidade em Azure e AWS.

**Trade-offs:**

- Introduz overhead mínimo de instrumentação.

- Necessidade de configuração e padronização de correlação de IDs (traceId, spanId).

---

# 8. Visão de Implantação

## 8.1 Azure Deployment

Na Azure, a solução pode ser implantada com a seguinte estrutura:

Azure API Management – Exposição da Producer API para sistemas internos/externos, com políticas de segurança, rate limiting e logging.

RabbitMQ – Hospedado em:

Azure Container Apps,

ou Azure Kubernetes Service (AKS),

ou VMs Linux dedicadas,
conforme os requisitos de elasticidade e controle operacional.

Azure Container Apps / AKS – Execução dos microserviços consumidores (PedidoService, EstoqueService, etc.).

Cosmos DB / Azure SQL – Event Store para histórico de eventos e metadados.

Application Insights + Azure Monitor + Log Analytics – Observabilidade (logs, métricas, traces).

Azure Key Vault – Armazenamento de segredos (credenciais do RabbitMQ, conexões de banco, etc.).

Fluxo (alto nível):

```
Sistemas Produtores
    ↓
Azure API Management
    ↓
Producer API (Container Apps / AKS)
    ↓
RabbitMQ (Exchanges / Queues / DLQ)
    ↓
Microserviços Consumidores (Container Apps / AKS)
    ↓
Sistemas de Destino / Bancos / CRMs / ERPs
``` 

---

## 8.2 AWS Deployment

Na AWS, uma topologia equivalente pode ser adotada:

Amazon API Gateway – Exposição da Producer API.

RabbitMQ via:

Amazon MQ (RabbitMQ gerenciado),

ou instâncias em EC2 gerenciadas pela equipe de infraestrutura.

AWS Lambda / ECS / EKS – Execução dos consumidores.

DynamoDB ou RDS – Event Store.

CloudWatch + X-Ray – Métricas, logs e tracing distribuído.

AWS KMS + IAM – Gestão de chaves e permissões.

---

# 9. Conclusão

A adoção de uma Plataforma de Mensageria Corporativa baseada em RabbitMQ endereça diretamente os desafios de integração da organização, promovendo:

- Redução significativa do acoplamento entre sistemas.

- Aumento da resiliência a falhas e picos de carga.

- Capacidade de reprocessamento controlado de mensagens (DLQ e retries).

- Melhor governança sobre contratos de eventos e integrações.

- Observabilidade aprimorada, facilitando suporte e evolução.

Do ponto de vista de Arquitetura de Software, a solução alinha-se a boas práticas modernas como Event-Driven Architecture, Microservices, Clean Architecture e Cloud-Native, oferecendo uma base sólida para expansão e evolução tecnológica futura.

---

