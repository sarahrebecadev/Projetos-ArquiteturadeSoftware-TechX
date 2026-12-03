# ADR-002 — Arquitetura do Aplicativo Bancário

- **Status:** Aceito
- **Sistema:** Aplicativo bancário
- **Decisão:** Monólito modular

## 1. Contexto

O aplicativo permite consultar saldo e extrato, realizar transferências e gerenciar contas. As operações financeiras exigem segurança, rastreabilidade e consistência. Uma operação incorreta pode causar prejuízo e comprometer a confiança dos usuários.

## 2. Decisão

Adotar um monólito modular: uma aplicação implantável, dividida em módulos com responsabilidades claras, como autenticação, contas, transferências e extrato. Os limites entre módulos devem ser definidos para reduzir dependências indevidas. As operações financeiras devem utilizar transações e controles de persistência adequados ao domínio.

## 3. Consequências

### Benefícios
- Menor complexidade operacional inicial do que uma solução distribuída em vários serviços.
- Facilita transações que envolvem módulos do mesmo sistema.
- Permite organizar responsabilidades sem distribuir a aplicação.
- Pode simplificar testes integrados e auditoria.

### Custos e desafios
- Os módulos não são implantados nem escalados de forma independente.
- Uma falha na aplicação pode afetar várias funcionalidades.
- Sem regras de modularidade, pode surgir acoplamento entre módulos.
- Alterações e crescimento podem exigir maior capacidade para a aplicação como um todo.

## 4. Riscos e cuidados

Manter limites claros entre módulos, controle de acesso, autenticação forte, trilhas de auditoria, testes de transação, backups e procedimentos de recuperação. A consistência não decorre apenas da escolha do monólito: precisa ser garantida por regras de negócio e mecanismos transacionais.

## 5. Justificativa

O monólito modular oferece uma estrutura organizada sem introduzir, desde o início, a complexidade de comunicação e consistência de uma arquitetura distribuída. Para o cenário proposto, a simplicidade operacional e o controle das transações são benefícios relevantes.

A decisão não elimina a necessidade de segurança, alta disponibilidade ou escalabilidade. Esses requisitos continuam dependendo de projeto, implementação, infraestrutura e operação adequados.