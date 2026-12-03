# ADR-001 — Arquitetura do E-commerce

- **Status:** Aceito
- **Sistema:** E-commerce
- **Decisão:** Microserviços com comunicação orientada a eventos em processos assíncronos

## 1. Contexto

O sistema oferece catálogo, carrinho, pedidos, pagamentos e acompanhamento de entregas. O volume de acessos pode variar bastante em campanhas e datas promocionais. A arquitetura precisa permitir evolução e ampliação de capacidade sem exigir que todas as funcionalidades cresçam juntas.

## 2. Decisão

Adotar microserviços organizados por capacidades de negócio, como catálogo, pedidos, pagamentos e entregas. Eventos podem desacoplar etapas assíncronas, como comunicar a confirmação de um pedido aos processos seguintes.

A decisão mantém a proposta da Sprint 2. Nem toda comunicação será assíncrona: operações que precisam de resposta imediata podem utilizar comunicação síncrona.

## 3. Consequências

### Benefícios
- Permite ampliar serviços específicos conforme a demanda.
- Favorece a evolução independente de capacidades de negócio.
- Reduz a necessidade de implantar toda a aplicação para cada alteração isolada.
- Eventos podem desacoplar processos que não precisam ocorrer na mesma requisição.

### Custos e desafios
- Aumenta a complexidade de implantação, monitoramento e diagnóstico.
- A comunicação pela rede pode falhar ou sofrer atrasos.
- Eventos podem ser entregues mais de uma vez ou fora da ordem esperada.
- A consistência entre serviços exige tratamento explícito.
- A operação distribuída pode elevar custos de infraestrutura e equipe.

## 4. Riscos e cuidados

Utilizar identificadores de correlação, logs centralizados, monitoramento distribuído, retentativas controladas e operações idempotentes. Definir como tratar falhas e mensagens que não puderem ser processadas.

## 5. Justificativa

A possibilidade de escalar partes específicas do e-commerce atende à variação de demanda. A equipe aceita a maior complexidade operacional porque a autonomia dos serviços pode trazer benefícios quando o volume e a evolução do negócio justificarem esse investimento.

A arquitetura não garante escalabilidade automática: banco de dados, filas, integrações e infraestrutura ainda precisam ser dimensionados e testados.