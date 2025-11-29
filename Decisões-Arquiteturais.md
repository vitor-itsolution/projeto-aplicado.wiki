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