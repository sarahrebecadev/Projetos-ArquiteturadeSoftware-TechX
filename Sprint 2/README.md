# Sprint 2 — Estudo de Caso: Escolhas Arquiteturais

## 1. Objetivo

Analisar três sistemas fictícios — um e-commerce, um aplicativo bancário e um jogo multiplayer — identificando seus contextos, requisitos não funcionais prioritários e estilos arquiteturais adequados. O foco é justificar as decisões e reconhecer seus custos e limitações.

> **Observação:** os cenários e as arquiteturas descritos são propostas conceituais para fins acadêmicos. Não representam necessariamente sistemas reais de empresas.

## 2. Sistema A — E-commerce

### Contexto
Plataforma de comércio eletrônico com catálogo de produtos, carrinho, pedidos, pagamentos e acompanhamento de entregas. O volume de acesso pode aumentar em campanhas e datas promocionais.

### Requisitos não funcionais prioritários
- **Escalabilidade:** suportar picos de acesso e crescimento do número de pedidos.
- **Disponibilidade:** manter funções essenciais acessíveis mesmo diante de falhas parciais.
- **Segurança:** proteger dados de clientes e operações de pagamento.
- **Desempenho:** responder rapidamente a consultas de catálogo e carrinho.
- **Integração:** comunicar-se com meios de pagamento e serviços de entrega.

### Estilo escolhido: microserviços com eventos
Separar capacidades de negócio em serviços, por exemplo: catálogo, pedidos, pagamentos e entregas. Eventos e filas podem desacoplar etapas que não precisam ocorrer na mesma requisição, como avisar o serviço de entrega após a confirmação de um pedido.

### Justificativa e trade-offs
A separação permite escalar componentes específicos e evoluir serviços de forma independente. Em contrapartida, aumenta a complexidade de implantação, monitoramento, comunicação pela rede e consistência dos dados. Para reduzir riscos, são importantes rastreamento distribuído, logs centralizados, retentativas controladas e operações idempotentes.

## 3. Sistema B — Aplicativo bancário

### Contexto
Aplicativo para consulta de saldo e extrato, transferências e gerenciamento de contas. Operações financeiras exigem controles rigorosos e registros confiáveis.

### Requisitos não funcionais prioritários
- **Segurança e privacidade:** autenticação forte, autorização e proteção dos dados.
- **Integridade e consistência:** evitar divergências em saldos e transações.
- **Rastreabilidade:** manter registros auditáveis das operações.
- **Disponibilidade:** oferecer acesso confiável às funções essenciais.
- **Confiabilidade:** tratar erros sem duplicar ou perder operações.

### Estilo escolhido: monólito modular
Manter a aplicação em uma unidade implantável, organizada em módulos com responsabilidades e limites claros, como contas, transferências, autenticação e extrato. Os módulos compartilham uma camada de persistência transacional controlada.

### Justificativa e trade-offs
O monólito modular reduz a complexidade operacional inicial e facilita transações consistentes entre partes do domínio. Também pode simplificar testes e auditoria. Como contrapartida, os módulos não escalam e não são implantados de forma independente; sem regras de modularidade, podem surgir acoplamento e dependências difíceis de manter. A separação interna, os testes e os controles de segurança precisam ser rigorosos.

## 4. Sistema C — Jogo multiplayer

### Contexto
Jogo em que vários participantes compartilham uma partida e precisam receber atualizações frequentes sobre movimentos e estado do jogo.

### Requisitos não funcionais prioritários
- **Baixa latência:** reduzir o atraso entre a ação do jogador e sua atualização na partida.
- **Sincronização:** manter os participantes com uma visão coerente do estado do jogo.
- **Escalabilidade:** atender várias partidas e jogadores simultaneamente.
- **Disponibilidade e tolerância a falhas:** lidar com desconexões e instabilidade de rede.
- **Segurança e integridade:** validar ações no servidor para reduzir manipulações indevidas.

### Estilo escolhido: cliente-servidor com WebSockets
Os clientes enviam ações e recebem atualizações por uma conexão persistente usando WebSockets. Um servidor autoritativo valida as ações e mantém o estado oficial da partida. O serviço de matchmaking pode encaminhar jogadores para salas/servidores de jogo.

### Justificativa e trade-offs
A comunicação persistente reduz a sobrecarga de requisições repetidas e favorece atualizações em tempo real. O servidor autoritativo centraliza a validação e a sincronização. Em contrapartida, conexões simultâneas exigem infraestrutura, monitoramento e estratégias de escalabilidade; a distância física entre jogador e servidor também afeta a latência.

## 5. Comparação das escolhas

| Sistema | Prioridades dominantes | Arquitetura proposta | Principal benefício | Principal custo |
|---|---|---|---|---|
| E-commerce | Escala, disponibilidade e integração | Microserviços + eventos | Escala e evolução independentes | Operação distribuída mais complexa |
| Bancário | Segurança, integridade e auditoria | Monólito modular | Consistência e operação mais simples | Escala e implantação menos independentes |
| Multiplayer | Latência e sincronização | Cliente-servidor + WebSockets | Comunicação em tempo real e estado centralizado | Gestão de conexões e infraestrutura |

## 6. Riscos e estratégias de mitigação

- **E-commerce:** falhas de comunicação e eventos duplicados. Mitigar com idempotência, filas duráveis, retentativas limitadas e observabilidade.
- **Bancário:** acoplamento entre módulos ou falhas que afetem toda a aplicação. Mitigar com limites modulares, testes automatizados, auditoria, backups e controles de acesso.
- **Multiplayer:** desconexões, latência variável e sobrecarga. Mitigar com reconexão, distribuição por salas/regiões, monitoramento e testes de carga.

## 7. Conclusão — não existe bala de prata

A arquitetura deve ser escolhida conforme o problema de negócio. Microserviços podem fazer sentido quando escala e autonomia justificam o custo operacional; um monólito modular pode ser mais adequado quando consistência e simplicidade são prioritárias; e cliente-servidor com WebSockets atende bem a interações em tempo real.

Não existe uma solução universal. Orçamento, experiência da equipe, prazo de entrega, riscos, volume esperado e capacidade de operação influenciam a decisão. Uma arquitetura só é adequada quando seus benefícios compensam seus custos e limitações no contexto analisado.

## 8. Artefatos da entrega

- **Estudo de caso:** este README.
- **Apresentação oral:** arquivo PDF gerado e disponibilizado junto a esta entrega. Para mantê-lo no repositório, salve-o em `Sprint 2/slides/apresentacao.pdf`.
- **Bônus — diagrama de alto nível:** [diagrama do jogo multiplayer (SVG)](./diagramas/arquitetura-jogo-multiplayer.svg) e [arquivo editável Draw.io](./diagramas/arquitetura-jogo-multiplayer.drawio).

## 9. Pergunta para reflexão

Se a equipe e o orçamento fossem pequenos, quais decisões poderiam ser simplificadas sem comprometer os requisitos essenciais de cada sistema?
