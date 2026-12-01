# Sprint 1 — Diagrama de Componentes UML

## Sobre a atividade

Esta sprint apresenta uma introdução à modelagem arquitetural por meio de um **Diagrama de Componentes UML**. A proposta é escolher um sistema conhecido, delimitar uma funcionalidade e representar visualmente os principais componentes envolvidos, suas responsabilidades e as formas de comunicação entre eles.

A atividade é 100% visual: não envolve implementação de código. O diagrama funciona como uma visão de alto nível da organização do sistema, facilitando a compreensão de suas partes e dependências.

## Sistema escolhido e escopo

Foi escolhido como referência um **aplicativo de delivery, em um cenário conceitual inspirado no iFood**. O escopo contempla o fluxo de realização de um pedido, processamento do pagamento e acompanhamento da entrega.

> Este é um modelo didático e conceitual. Não representa nem afirma descrever a arquitetura interna oficial do iFood.

## Componentes e responsabilidades

| Componente | Responsabilidade |
|---|---|
| App Cliente | Pesquisar restaurantes, montar o carrinho e acompanhar o pedido. |
| App Restaurante | Receber pedidos e atualizar a disponibilidade. |
| App Entregador | Receber entregas e atualizar o status. |
| Load Balancer | Distribuir requisições entre instâncias disponíveis. |
| API Gateway | Centralizar a entrada, autenticação e direcionamento das chamadas aos serviços. |
| Serviço de Pedidos | Criar e gerenciar o ciclo do pedido. |
| Serviço de Pagamentos | Solicitar o processamento e registrar o resultado do pagamento. |
| Serviço de Restaurantes | Gerenciar cardápios e disponibilidade. |
| Serviço de Entregas | Organizar entregas e acompanhar o status. |
| Serviço de Notificações | Enviar atualizações aos aplicativos. |
| Banco de Dados Principal | Armazenar clientes, pedidos e transações. |
| Réplica do Banco de Dados | Apoiar a recuperação e a disponibilidade dos dados. |
| Cache Redis | Manter temporariamente dados acessados com frequência. |

## Diagrama

O diagrama apresenta os componentes agrupados em aplicações, entrada e roteamento, serviços de negócio e dados/infraestrutura. As setas contínuas representam chamadas ou dependências; a seta tracejada representa a replicação dos dados.

- [Visualizar diagrama (SVG)](./docs/diagrama-componentes.svg)
- [Abrir arquivo editável no Draw.io](./docs/diagrama-componentes.drawio)

## Fluxo de uma ação do usuário

Quando o cliente confirma um pedido, o aplicativo envia a requisição por HTTPS/API REST ao Load Balancer, que distribui as requisições para a entrada do sistema. O API Gateway direciona a chamada ao Serviço de Pedidos. Esse serviço consulta o Serviço de Restaurantes para verificar o cardápio, solicita o processamento ao Serviço de Pagamentos e aciona o Serviço de Entregas após o andamento do pedido. As informações necessárias são consultadas ou gravadas no Banco de Dados Principal, enquanto o Cache Redis pode apoiar consultas frequentes. O Serviço de Notificações envia atualizações aos aplicativos. A réplica recebe a replicação dos dados do banco principal.

## Infraestrutura, escala e disponibilidade

O **Load Balancer** foi incluído para distribuir requisições entre instâncias disponíveis. O **Cache Redis** foi incluído para manter temporariamente informações acessadas com frequência e reduzir consultas repetidas ao banco de dados.

### Ponto único de falha (SPOF)

O Banco de Dados Principal pode representar um ponto único de falha: sua indisponibilidade pode afetar os serviços que dependem dos dados. Como proposta de mitigação, o diagrama inclui uma **Réplica do Banco de Dados**, ligada ao banco principal por uma conexão de replicação. A réplica pode apoiar a recuperação e a disponibilidade, conforme a estratégia de operação adotada.

## Reflexão

Desenhar a arquitetura antes de começar a codificar é importante porque permite visualizar a estrutura do sistema, dividir responsabilidades e compreender as dependências entre seus componentes. Assim como a planta de uma casa orienta a construção, o diagrama ajuda a alinhar o entendimento, antecipar riscos e reduzir retrabalho.

O diagrama de componentes também facilita a comunicação entre a equipe técnica e os stakeholders, pois apresenta os principais blocos e suas relações de maneira visual. Dessa forma, pessoas com diferentes níveis de conhecimento técnico conseguem compreender a organização geral da solução e discutir decisões antes da implementação.

## Ferramentas e formato da entrega

- **UML:** representação dos componentes e dependências.
- **Draw.io (diagrams.net):** criação e edição do diagrama.
- **GitHub:** armazenamento e versionamento dos artefatos.

Esta sprint contém a documentação e os arquivos do diagrama. As próximas sprints serão adicionadas em pastas próprias neste repositório.
