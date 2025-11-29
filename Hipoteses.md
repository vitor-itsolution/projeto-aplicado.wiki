# Tabela de Hipóteses – Plataforma de Mensageria Corporativa

| Observação | Descrição da Hipótese | Gravidade (G) 1–5 | Urgência (U) 1–5 | Tendência (T) 1–5 | Somatório (G+U+T) | Priorização | Grau de Risco |
|------------|------------------------|-------------------|-------------------|--------------------|--------------------|--------------|----------------|
| Falhas recorrentes entre integrações e retrabalho frequente (Mariana) | A ausência de um barramento assíncrono e padronizado está causando falhas frequentes devido ao acoplamento entre sistemas. | 5 | 5 | 4 | 14 | Alta | Alto |
| APIs acopladas e dificuldade para depurar integrações (Lucas) | A falta de padronização de eventos, logs e mecanismos de retry está reduzindo a eficiência do desenvolvimento e dificultando investigações. | 4 | 4 | 4 | 12 | Alta | Médio |
| Reprocessamento manual constante e pouca autonomia operacional | A inexistência de DLQs, ferramentas de reprocessamento e monitoramento centralizado gera dependência do time de TI. | 5 | 4 | 3 | 12 | Alta | Alto |
| Processos manuais em sistemas legados e falta de governança | A fragmentação das integrações e ausência de governança sobre fluxos de dados e eventos gera inconsistência operacional. | 4 | 3 | 4 | 11 | Média | Médio |
| Logs dispersos e pouca rastreabilidade | A falta de observabilidade integrada (métricas, logs, tracing) impede tomada de decisões rápidas em incidentes. | 3 | 3 | 4 | 10 | Média | Médio |
| Pressão por entregas rápidas e alto volume de hotfix | O modelo atual de integrações síncronas aumenta a carga operacional do time de desenvolvimento. | 3 | 4 | 3 | 10 | Média | Baixo |
| Falta de escalabilidade e lentidão em picos de carga | A arquitetura ponto-a-ponto não absorve variações de tráfego entre sistemas. | 5 | 2 | 3 | 10 | Média | Médio |
| Inconsistências entre sistemas impactando decisões | A falta de confiabilidade em fluxos críticos compromete rotinas de negócio (pedidos, estoque, faturamento). | 4 | 4 | 2 | 10 | Média | Alto |

## 🔎 Resumo das Hipóteses Priorizadas

### Alta Prioridade
- Falhas recorrentes entre integrações devido ao acoplamento.  
- Falta de padronização de eventos e logs.  
- Dependência de reprocessamentos manuais sem autonomia operacional.

### Média Prioridade
- Falta de governança entre integrações.  
- Baixa rastreabilidade e observabilidade.  
- Sobrecarga do time de desenvolvimento (hotfixes).  
- Falta de escalabilidade.  
- Inconsistências de dados.
