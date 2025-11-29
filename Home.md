# Plataforma de Mensageria Corporativa (Event Hub Interno com RabbitMQ)

# 1.0 Análise de Contexto – Empresa IT Solution

A **IT Solution** é uma empresa especializada no desenvolvimento de soluções corporativas para setores como indústria, logística, varejo e serviços. Ao longo dos anos, a organização ampliou seu portfólio tecnológico, incorporando desde aplicações legadas até microserviços modernos, além de múltiplas integrações com sistemas de terceiros. Esse crescimento, embora positivo, trouxe um ambiente heterogêneo e complexo, no qual a integração entre sistemas tornou-se um dos maiores desafios.

No ecossistema atual da IT Solution convivem:

- **ERP Corporativo (TOTVS/SAP)** – responsável pelos processos financeiros, fiscais, de vendas, estoque e faturamento dos clientes atendidos.  
- **CRM de Relacionamento** – utilizado para gestão de clientes, campanhas, atendimento e pós-venda.  
- **Portal de Pedidos** – solução web integrada utilizada por parceiros e clientes para registrar solicitações em tempo real.  
- **Serviços de Logística e Expedição** – módulos que tratam rastreamento, emissão de notas, integração com transportadoras e SLA de entrega.  
- **Aplicações Legadas Internas** – compostas por rotinas em SQL, scripts e APIs monolíticas que ainda sustentam parte dos processos.  
- **Microserviços Modernos** – implementados em .NET e Node.js, responsáveis por novas funcionalidades como pricing, conciliação e estoques distribuídos.

Todos esses sistemas, tanto internos quanto entregues a clientes, necessitam trocar informações continuamente para garantir consistência operacional em fluxos como: criação de pedidos, atualização de estoque, processamento de faturamento, sincronização de clientes, notificações em tempo real e integrações multi-plataforma.

Historicamente, a IT Solution implementou grande parte dessas integrações de forma **ponto-a-ponto**, utilizando principalmente **REST síncrono**. Esse modelo, inicialmente simples, evoluiu para um ambiente altamente acoplado, resultando em:

- dependência direta da disponibilidade dos serviços integrados;  
- lentidão e instabilidade em períodos de maior carga;  
- falhas em cascata quando um serviço se torna indisponível;  
- dificuldade elevada para rastrear erros de comunicação;  
- necessidade constante de manutenção corretiva e intervenções manuais;  
- crescimento desordenado de integrações, dificultando governança;  
- limitação da escalabilidade para novos clientes e serviços.

Esse cenário, comum em empresas que passaram por um processo de expansão tecnológica rápida, impacta diretamente a experiência dos clientes atendidos pela IT Solution e compromete a eficiência das operações internas.

Para superar essas limitações, este trabalho propõe a implantação de uma **Plataforma de Mensageria Corporativa (Event Hub Interno)** utilizando **RabbitMQ** como mecanismo central de troca de mensagens. A solução objetiva:

- **centralizar a entrega e o roteamento de eventos** entre todos os sistemas envolvidos;  
- **reduzir o acoplamento** e permitir evolução independente das aplicações;  
- **estabelecer uma arquitetura orientada a eventos**, mais resiliente e escalável;  
- **aumentar a capacidade de absorção de picos de carga** e minimizar falhas em cascata;  
- **melhorar a rastreabilidade**, auditoria e governança das integrações;  
- **oferecer uma base tecnológica moderna** que viabilize novos produtos e integrações oferecidos pela IT Solution a seus clientes.

A adoção dessa plataforma cria uma fundação sólida para modernização contínua, aceleração da entrega de novos serviços e ampliação da robustez das soluções fornecidas pela IT Solution a seus clientes.
