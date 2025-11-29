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