# ADR-003 — Arquitetura do Jogo Multiplayer

- **Status:** Aceito
- **Sistema:** Jogo multiplayer
- **Decisão:** Cliente-servidor com comunicação persistente por WebSockets

## 1. Contexto

Vários jogadores participam da mesma partida e precisam receber atualizações frequentes sobre ações e mudanças no estado do jogo. Atrasos elevados prejudicam a experiência, enquanto estados divergentes comprometem a partida.

## 2. Decisão

Adotar o modelo cliente-servidor. Os clientes enviam ações ao servidor e recebem atualizações por conexões persistentes utilizando WebSockets. O servidor mantém o estado oficial da partida e valida as ações recebidas.

O encaminhamento de jogadores para partidas pode ser realizado por um serviço de matchmaking. A distribuição de partidas entre servidores deve preservar a identificação e o estado de cada sessão.

## 3. Consequências

### Benefícios
- WebSockets permitem comunicação bidirecional persistente.
- Evita depender de requisições HTTP independentes para cada atualização.
- O servidor autoritativo centraliza a validação das ações.
- O estado oficial da partida fica sob controle do servidor.

### Custos e desafios
- Conexões simultâneas exigem gerenciamento e monitoramento.
- A distância entre jogador e servidor influencia a latência.
- Desconexões e reconexões precisam ser tratadas.
- Distribuir partidas entre servidores exige estratégia de encaminhamento e acompanhamento de sessões.
- O servidor pode se tornar um ponto de concentração de carga.

## 4. Riscos e cuidados

Monitorar latência, perda de conexão e quantidade de sessões ativas. Planejar reconexão, distribuição regional e balanceamento por partida. Validar ações no servidor e testar o comportamento em cenários de pico.

## 5. Justificativa

O modelo cliente-servidor com WebSockets atende à necessidade de comunicação frequente e bidirecional. O servidor autoritativo também permite validar ações e manter uma referência comum do estado da partida.

A escolha não elimina a latência da rede nem garante capacidade ilimitada. A experiência depende da localização dos servidores, da infraestrutura e do dimensionamento das conexões.