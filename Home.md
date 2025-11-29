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