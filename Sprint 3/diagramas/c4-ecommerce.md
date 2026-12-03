# Diagrama C4 — E-commerce

## Nível 2: Containers

Visão conceitual dos principais containers e das relações entre eles. O desenho não representa uma implementação já existente.

```mermaid
flowchart TB
    cliente[Cliente]
    web[Aplicação Web]
    gateway[API Gateway]
    catalogo[Serviço de Catálogo]
    pedidos[Serviço de Pedidos]
    pagamentos[Serviço de Pagamentos]
    entregas[Serviço de Entregas]
    eventos[(Mensageria / Eventos)]
    dbCatalogo[(Dados do Catálogo)]
    dbPedidos[(Dados dos Pedidos)]
    dbPagamentos[(Dados dos Pagamentos)]

    cliente -->|HTTPS| web
    web -->|HTTPS| gateway
    gateway --> catalogo
    gateway --> pedidos
    pedidos -->|Solicitação de pagamento| pagamentos
    pedidos -->|Evento de pedido confirmado| eventos
    eventos --> entregas
    catalogo --> dbCatalogo
    pedidos --> dbPedidos
    pagamentos --> dbPagamentos
```

## Responsabilidades

| Container | Responsabilidade |
|---|---|
| Aplicação Web | Interface utilizada pelo cliente |
| API Gateway | Ponto de entrada e encaminhamento das requisições |
| Serviço de Catálogo | Consulta e organização dos produtos |
| Serviço de Pedidos | Registro e acompanhamento dos pedidos |
| Serviço de Pagamentos | Integração e processamento de pagamentos |
| Serviço de Entregas | Encaminhamento e acompanhamento da entrega |
| Mensageria / Eventos | Comunicação assíncrona entre processos |
| Bases de dados | Persistência dos dados de cada capacidade |

## Observações

- Proposta acadêmica de containers, não diagrama de implantação.
- A comunicação síncrona e a assíncrona estão diferenciadas no fluxo.
- A separação de dados por serviço exige estratégias para consistência entre serviços.