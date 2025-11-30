# Premissas e Restrições – Plataforma de Mensageria Corporativa (RabbitMQ)

## Premissas da Solução

### **Adesão das equipes ao novo modelo**
- As equipes de Operações, Desenvolvimento e Negócio aceitarão migrar integrações e adotar novos padrões.
- **Se não ocorrer:** resistência à mudança e adoção parcial.
- **Impacto negativo:** retrabalho contínuo, falhas recorrentes e baixa efetividade da plataforma.

### **Disponibilidade de infraestrutura em cloud**
- A organização terá recursos adequados para executar RabbitMQ, consumidores e ferramentas de observabilidade.
- **Se não ocorrer:** limitações de desempenho e gargalos.
- **Impacto negativo:** lentidão, filas acumuladas e instabilidade.

### **Conhecimento mínimo em arquitetura orientada a eventos**
- Devs e analistas terão maturidade para lidar com filas, DLQ, retry e padrões de mensageria.
- **Se não ocorrer:** uso inadequado do barramento.
- **Impacto negativo:** aumento de incidentes e baixa qualidade das integrações.

### **Governança para padronização de eventos**
- Existirá um alinhamento corporativo sobre schemas, versões e nomenclaturas.
- **Se não ocorrer:** cada time adotará padrões diferentes.
- **Impacto negativo:** inconsistências, duplicidades e perda de rastreabilidade.

### **Logs centralizados e observabilidade**
- Haverá mecanismos integrados para métricas, tracing e logs estruturados.
- **Se não ocorrer:** dificuldade de identificar a origem de falhas.
- **Impacto negativo:** maior tempo de resolução e risco de incidentes críticos.

### **Patrocínio e apoio da gestão**
- O projeto contará com priorização e suporte contínuo da liderança.
- **Se não ocorrer:** perda de prioridade estratégica.
- **Impacto negativo:** atrasos, redução de recursos e risco ao cronograma.

---

## Restrições do Projeto

### **Prazo definido para o MVP**
- A entrega do MVP deve ocorrer em até 12 semanas.
- **Consequência:** necessidade de priorização rigorosa.

### **Equipe reduzida**
- Quantidade limitada de desenvolvedores, analistas e arquitetos.
- **Consequência:** velocidade limitada de evolução e backlog acumulado.

### **Orçamento restrito**
- Limitação para contratação de ferramentas premium de observabilidade ou monitoramento.
- **Consequência:** uso inicial de soluções open-source ou parciais.

### **Dependência de sistemas legados**
- Sistemas antigos podem não suportar ou não se adaptar ao novo modelo.
- **Consequência:** necessidade de adaptações ou integrações híbridas.

### **Políticas rígidas de segurança e compliance**
- Controle de acesso, criptografia e auditoria podem adicionar complexidade.
- **Consequência:** etapas de liberação mais lentas e burocráticas.

### **Governança ainda em maturação**
- Padronização de eventos ainda está em construção.
- **Consequência:** risco de retrabalho e inconsistência inicial.

---

## Impactos Caso as Premissas Não se Confirmem

- Adoção parcial ou falha na adoção da plataforma.  
- Incidentes frequentes por uso inadequado de filas e eventos.  
- Perda de rastreabilidade e dificuldade de depuração.  
- Atrasos significativos no roadmap de modernização.  
- Baixa confiabilidade nas integrações corporativas.  
- Crescimento contínuo de retrabalho e hotfixes.  
- Desmotivação das equipes de TI e Operações.  
- Redução do valor estratégico do projeto.

