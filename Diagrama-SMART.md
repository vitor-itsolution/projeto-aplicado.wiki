# DIAGRAMA SMART

```lua

+----------------------------------------------------------------------------------------+
|                                     DIAGRAMA SMART                                     |
|                       Plataforma de Mensageria Corporativa (RabbitMQ)                  |
+----------------------+-----------------------------------------------------------------+
| S – Específica       | Implantar uma plataforma corporativa unificada de mensageria    |
| (Specific)           | baseada em RabbitMQ para desacoplar sistemas internos, reduzir  |
|                      | integrações ponto-a-ponto e suportar arquitetura orientada a    |
|                      | eventos, permitindo filas, DLQs, retries e consumo assíncrono.  |
+----------------------+-----------------------------------------------------------------+
| M – Mensurável       | • Reduzir em 70% o número de integrações ponto-a-ponto.         |
| (Measurable)         | • Diminuir falhas de comunicação entre sistemas em 60%.         |
|                      | • Aumentar resiliência de integração (DLQs + retries) em 90%.   |
|                      | • Processar 5.000+ eventos/minuto de forma estável.             |
|                      | • Garantir 99,5% de disponibilidade da mensageria.              |
+----------------------+-----------------------------------------------------------------+
| A – Atingível        | • Uso de tecnologias consolidadas (RabbitMQ + Container Apps).  |
| (Achievable)         | • Estrutura modular de microserviços facilita adoção gradual.    |
|                      | • Observabilidade completa (logs, métricas, tracing).           |
|                      | • Arquitetura escalável horizontalmente.                        |
+----------------------+-----------------------------------------------------------------+
| R – Relevante        | • Resolve falhas de integração que impactam faturamento,        |
| (Relevant)           |   estoque e pedidos.                                            |
|                      | • Permite evolução independente de sistemas.                    |
|                      | • Reduz impacto operacional e esforços de suporte.              |
|                      | • Fundamenta estratégia de modernização e microserviços.        |
+----------------------+-----------------------------------------------------------------+
| T – Temporal         | • MVP funcional em 90 dias.                                     |
| (Time-bound)         | • Migração de integrações prioritárias em 6 meses.              |
|                      | • Adoção total da plataforma em até 12 meses.                   |
+----------------------+-----------------------------------------------------------------+
```

---

## DIAGRAMA SMART (mermaid)
```mermaid
flowchart TD

    S["**S – Específica**<br>Implementar uma plataforma corporativa unificada de mensageria usando RabbitMQ para desacoplar sistemas, reduzir integrações ponto-a-ponto e suportar arquitetura orientada a eventos com DLQ, retries e consumo assíncrono."]

    M["**M – Mensurável**<br>
    • Reduzir 70% das integrações ponto-a-ponto.<br>
    • Reduzir 60% das falhas entre sistemas.<br>
    • Processar +5.000 eventos/min.<br>
    • Disponibilidade ≥ 99,5%.<br>
    • Aumentar resiliência em 90%."]

    A["**A – Atingível**<br>
    • Baseado em tecnologias maduras.<br>
    • Microserviços permitem adoção escalonada.<br>
    • Observabilidade completa.<br>
    • Escalável horizontalmente."]

    R["**R – Relevante**<br>
    • Impacta diretamente pedidos, estoque e faturamento.<br>
    • Reduz falhas de integração.<br>
    • Permite evolução independente das aplicações.<br>
    • Alinha com estratégia corporativa de modernização."]

    T["**T – Temporal**<br>
    • MVP em 90 dias.<br>
    • Migração em 6 meses.<br>
    • Adoção completa em 12 meses."]

    S --> M --> A --> R --> T
```