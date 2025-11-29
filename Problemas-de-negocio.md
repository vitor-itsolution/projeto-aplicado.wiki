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
