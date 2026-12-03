# Sprint 3 — Defesa Arquitetural

Roteiro de apresentação oral. Slides objetivos, sem imagens decorativas. Inserir o diagrama C4 do arquivo ../diagramas/c4-ecommerce.mmd no slide 6.

---

## Slide 1 — Objetivo

**Sprint 3: Refinamento e Defesa Arquitetural**

- E-commerce
- Aplicativo bancário
- Jogo multiplayer

Objetivo: justificar as arquiteturas escolhidas, apresentar benefícios e reconhecer custos.

---

## Slide 2 — Requisitos prioritários

| Sistema | Prioridades | Qualidade em destaque (ISO/IEC 25010) |
|---|---|---|
| E-commerce | Escalabilidade, disponibilidade e desempenho | Eficiência de desempenho |
| Aplicativo bancário | Segurança, integridade e confiabilidade | Segurança |
| Jogo multiplayer | Baixa latência, desempenho e sincronização | Eficiência de desempenho |

**Fala sugerida:** “Os três sistemas têm necessidades diferentes. Por isso, a arquitetura deve ser escolhida pelos requisitos mais importantes de cada contexto.”

---

## Slide 3 — E-commerce

**Decisão: microserviços com eventos**

- Serviços separados por capacidades: catálogo, pedidos, pagamentos e entregas.
- Permite ampliar os serviços mais exigidos.
- Eventos desacoplam etapas assíncronas.

**Trade-off:** maior autonomia e escalabilidade, em troca de maior complexidade operacional, monitoramento e consistência distribuída.

---

## Slide 4 — Aplicativo bancário

**Decisão: monólito modular**

- Aplicação organizada em módulos com limites claros.
- Facilita operações transacionais dentro do sistema.
- Menor complexidade operacional inicial.

**Trade-off:** estrutura mais simples de operar, mas módulos não são implantados nem escalados de forma independente.

---

## Slide 5 — Jogo multiplayer

**Decisão: cliente-servidor com WebSockets**

- Conexão persistente e bidirecional.
- Servidor mantém o estado oficial e valida ações.
- Adequado para atualizações frequentes da partida.

**Trade-off:** comunicação em tempo real, mas exige gerenciamento de conexões, distribuição de partidas e atenção à latência da rede.

---

## Slide 6 — Diagrama C4 do E-commerce

Inserir o diagrama de containers do arquivo c4-ecommerce.mmd.

**O que explicar:**
- O cliente acessa a aplicação web.
- O gateway encaminha as requisições aos serviços.
- Cada serviço possui uma responsabilidade definida.
- Eventos conectam processos assíncronos, como a confirmação do pedido e o fluxo de entrega.

---

## Slide 7 — Simulação de crise: e se o E-commerce crescer 10 vezes em um mês?

**Resposta arquitetural:**

- Identificar quais serviços receberam o maior aumento de demanda.
- Ampliar esses serviços de forma independente.
- Verificar limites do banco de dados, mensageria e integrações externas.
- Executar testes de carga e acompanhar métricas de resposta e erros.

**Limite reconhecido:** microserviços não garantem capacidade ilimitada. Sem dimensionamento e testes, filas podem crescer e serviços podem ficar indisponíveis.

---

## Slide 8 — Conclusão

- E-commerce: autonomia e escala, com maior custo operacional.
- Bancário: organização modular e simplicidade transacional, com escala menos independente.
- Multiplayer: comunicação persistente e servidor autoritativo, com desafios de conexão e latência.

**Mensagem final:** a melhor arquitetura é aquela cujos benefícios justificam os custos no contexto do negócio.

---

## Apoio: perguntas que podem surgir

**Por que não usar microserviços nos três sistemas?**

Porque microserviços aumentam a complexidade operacional. Essa complexidade só se justifica quando os benefícios de autonomia e escala compensam o custo.

**O monólito modular é ultrapassado?**

Não. Pode ser adequado quando a equipe precisa de limites internos claros sem assumir a complexidade de operar vários serviços.

**WebSockets eliminam a latência?**

Não. Eles oferecem comunicação persistente e bidirecional, mas a latência da rede e a distância até o servidor continuam existindo.

**O que o ADR acrescenta ao diagrama?**

O diagrama mostra a organização. O ADR registra o contexto, a decisão e as consequências que justificam essa organização.