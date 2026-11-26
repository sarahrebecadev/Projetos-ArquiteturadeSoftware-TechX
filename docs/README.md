# Diagrama de Componentes UML — Sistema de Delivery

## 1. Objetivo e escopo
Modelagem didática do fluxo de realização e acompanhamento de um pedido em um aplicativo de delivery inspirado em plataformas como o iFood. O recorte abrange consulta de restaurantes, criação do pedido, pagamento, preparação, entrega e notificações.

> **Importante:** esta é uma arquitetura acadêmica hipotética. Não representa a arquitetura interna real ou oficialmente divulgada do iFood.

## 2. Componentes e responsabilidades

| Componente | Responsabilidade |
|---|---|
| Aplicativo do Cliente | Consultar restaurantes, montar carrinho, confirmar e acompanhar pedidos |
| Load Balancer | Distribuir requisições entre instâncias disponíveis |
| API Gateway | Receber requisições, validar acesso e encaminhar chamadas |
| Serviço de Pedidos | Criar pedidos, controlar estados e coordenar o fluxo |
| Serviço de Pagamentos | Solicitar autorização e registrar resultado |
| Serviço de Restaurantes | Consultar cardápios e encaminhar pedidos ao estabelecimento |
| Serviço de Entregas | Solicitar entregador e acompanhar entrega |
| Serviço de Notificações | Informar atualizações ao cliente |
| Cache | Guardar temporariamente dados consultados com frequência |
| Banco de Dados de Pedidos | Persistir pedidos, itens, valores e estados |
| Réplica do Banco | Manter cópia dos dados para apoiar disponibilidade e recuperação |

## 3. Diagrama
![Diagrama de Componentes UML](diagrama-componentes.svg)

Arquivo editável: [diagrama-componentes.drawio](diagrama-componentes.drawio).

## 4. Interfaces e dependências
O Aplicativo do Cliente utiliza a interface HTTP do API Gateway. O Gateway encaminha as chamadas aos serviços de domínio. O Serviço de Pedidos depende das interfaces de Pagamentos, Restaurantes, Entregas e Notificações. Os serviços que precisam persistir informações utilizam interfaces de acesso a dados.

As conexões representam contratos conceituais, que em uma implementação poderiam ser APIs REST ou mensagens/eventos assíncronos.

## 5. Fluxo principal
1. O cliente consulta restaurantes e cardápios pelo aplicativo.
2. A requisição passa pelo Load Balancer e chega ao API Gateway.
3. O Gateway encaminha a consulta ao Serviço de Restaurantes, que pode consultar o Cache.
4. Ao confirmar o carrinho, o aplicativo solicita a criação do pedido.
5. O Serviço de Pedidos registra o pedido e solicita autorização ao Serviço de Pagamentos.
6. Após a confirmação, o pedido é encaminhado ao restaurante.
7. Com o pedido aceito/preparado, o Serviço de Pedidos aciona o Serviço de Entregas.
8. O Serviço de Notificações informa as mudanças de status até a conclusão.

## 6. Infraestrutura, escalabilidade e disponibilidade
- **Load Balancer:** distribui o tráfego entre instâncias do Gateway, evitando depender de uma única instância.
- **Cache:** reduz consultas repetidas ao banco para informações acessadas frequentemente, como cardápios. Deve possuir política de expiração e atualização.
- **Réplica de banco:** pode apoiar recuperação e consultas conforme a estratégia de replicação. Não substitui backups nem testes de recuperação.

## 7. Ponto único de falha e mitigação
Uma única instância do API Gateway seria um ponto único de falha: se ficar indisponível, o aplicativo pode perder acesso aos serviços. A mitigação proposta é executar múltiplas instâncias atrás de um Load Balancer, com verificações de saúde e monitoramento. A mesma análise deve ser aplicada ao banco, cache e serviços críticos.

## 8. Reflexão
A divisão em componentes separa responsabilidades e facilita manutenção e evolução. Alterações no pagamento, por exemplo, podem ficar concentradas no Serviço de Pagamentos. A comunicação por interfaces reduz o acoplamento.

Em contrapartida, uma arquitetura distribuída exige atenção à disponibilidade, consistência dos dados, segurança, monitoramento e falhas de comunicação. Uma solução real precisaria detalhar autenticação, observabilidade, mensageria, retentativas e recuperação.

## 9. Como editar e exportar
1. Abra [diagrams.net](https://app.diagrams.net/).
2. Importe o arquivo `diagrama-componentes.drawio`.
3. Edite os componentes e conexões.
4. Use **Arquivo → Exportar como → PNG** ou **PDF**.
5. Salve a exportação nesta pasta `docs`.

## 10. Organização
- `README.md`: documentação, responsabilidades, fluxo e reflexão.
- `diagrama-componentes.svg`: imagem vetorial.
- `diagrama-componentes.drawio`: fonte editável.

