# Sprint 3 — Refinamento e Defesa Arquitetural

## 1. Objetivo

Esta sprint complementa o estudo de caso da Sprint 2. O objetivo é detalhar os requisitos não funcionais dos três sistemas, registrar formalmente as decisões arquiteturais e preparar sua defesa. A entrega é teórica e documental, sem desenvolvimento de código.

## 2. Continuidade da Sprint 2

| Sistema | Arquitetura mantida | Motivo central |
|---|---|---|
| E-commerce | Microserviços com eventos | Escalar capacidades de negócio de forma independente |
| Aplicativo bancário | Monólito modular | Simplificar a operação e favorecer transações consistentes |
| Jogo multiplayer | Cliente-servidor com WebSockets | Manter comunicação persistente e atualizações em tempo real |

## 3. Parte 1 — Requisitos não funcionais

As prioridades são relativas ao contexto de cada sistema. Crítica indica que uma falha compromete diretamente o objetivo principal.

### 3.1 E-commerce

| Requisito | Prioridade | Como observar |
|---|---|---|
| Escalabilidade | Alta | Absorver picos de acessos e pedidos |
| Disponibilidade | Alta | Manter funções essenciais acessíveis durante falhas parciais |
| Desempenho | Alta | Responder adequadamente no catálogo e carrinho |
| Segurança | Alta | Proteger contas, dados pessoais e pagamentos |
| Integração | Média/alta | Comunicar-se de forma confiável com pagamento e entrega |

**Atributo ISO/IEC 25010 em destaque:** eficiência de desempenho, especialmente capacidade e comportamento temporal. Confiabilidade também é importante pela disponibilidade.

### 3.2 Aplicativo bancário

| Requisito | Prioridade | Como observar |
|---|---|---|
| Segurança | Crítica | Autenticação, autorização e proteção dos dados |
| Integridade e consistência | Crítica | Evitar divergências, duplicidade ou perda de transações |
| Rastreabilidade | Alta | Manter registros auditáveis |
| Confiabilidade | Alta | Recuperar-se de falhas sem comprometer operações |
| Disponibilidade | Alta | Oferecer acesso confiável às funções bancárias |

**Atributo ISO/IEC 25010 em destaque:** segurança. Confiabilidade também é essencial. Integridade e consistência são requisitos do domínio, garantidos por mecanismos de transação, validação e auditoria; não são características independentes da ISO 25010.

### 3.3 Jogo multiplayer

| Requisito | Prioridade | Como observar |
|---|---|---|
| Baixa latência | Crítica | Reduzir o intervalo entre ação e atualização recebida |
| Desempenho | Crítica | Processar atualizações sem atrasos excessivos |
| Sincronização | Alta | Manter estado coerente da partida para os participantes |
| Escalabilidade | Alta | Atender várias partidas e conexões simultâneas |
| Disponibilidade | Alta | Tratar desconexões e manter continuidade |
| Segurança e integridade | Alta | Validar ações no servidor |

**Atributo ISO/IEC 25010 em destaque:** eficiência de desempenho, principalmente comportamento temporal. Confiabilidade e segurança complementam a avaliação.

> Nota: a ISO/IEC 25010 organiza características como eficiência de desempenho, confiabilidade e segurança. Escalabilidade, latência, consistência e rastreabilidade são requisitos específicos ou formas de avaliar essas características, não nomes de características independentes da norma.

## 4. Parte 2 — ADRs

- [ADR-001 — E-commerce: microserviços com eventos](./adr/adr-001-ecommerce.md)
- [ADR-002 — Aplicativo bancário: monólito modular](./adr/adr-002-bancario.md)
- [ADR-003 — Jogo multiplayer: cliente-servidor com WebSockets](./adr/adr-003-jogo-multiplayer.md)

Cada ADR registra contexto, decisão, status, benefícios e custos assumidos.

## 5. Parte 3 — Apresentação e C4

- [Roteiro dos slides](./apresentacao/apresentacao-sprint-3.md)
- [Diagrama C4 de containers — E-commerce](./diagramas/c4-ecommerce.md)

### Simulação de crise: crescimento de 10 vezes em um mês

A arquitetura de microserviços permite ampliar os serviços mais pressionados sem ampliar todos na mesma proporção. Isso não garante capacidade ilimitada: banco de dados, filas, integrações e infraestrutura precisam ser dimensionados, monitorados e testados. Sem esse trabalho, podem ocorrer filas, lentidão ou indisponibilidade.

## 6. Parte 4 — Reflexão

### Por que o ADR é tão importante quanto o diagrama?

O diagrama mostra como os elementos estão organizados e se relacionam. O ADR registra por que a equipe escolheu aquela organização, quais alternativas foram consideradas e quais consequências foram aceitas. Sem esse registro, equipes futuras podem desconhecer o contexto original e desfazer decisões importantes ou repetir discussões. O ADR preserva o raciocínio e facilita a manutenção.

### Como defender uma escolha técnica para alguém focado em dinheiro e prazos?

A decisão deve ser traduzida em impacto no negócio: custo inicial e operacional, risco de indisponibilidade, prazo de entrega e possibilidade de crescimento. Em vez de apenas dizer que microserviços escalam independentemente, explique que podem permitir ampliar somente as partes mais demandadas. Também apresente o custo de monitoramento e operação. Uma defesa confiável expõe benefícios e custos sem prometer resultados não comprovados.

## 7. Organização

    Sprint 3/
    ├── README.md
    ├── adr/
    │   ├── adr-001-ecommerce.md
    │   ├── adr-002-bancario.md
    │   └── adr-003-jogo-multiplayer.md
    ├── apresentacao/
    │   └── apresentacao-sprint-3.md
    └── diagramas/
        └── c4-ecommerce.md

## 8. Escopo e limites

- Não foram implementados sistemas ou códigos de aplicação.
- As arquiteturas são propostas conceituais para o estudo de caso.
- Não foram inventados resultados de testes, métricas ou custos financeiros.
- A simulação de crescimento apresenta uma estratégia e os limites que precisam ser validados.