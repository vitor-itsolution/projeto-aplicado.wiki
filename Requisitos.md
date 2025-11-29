Requisitos# 3. Requisitos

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