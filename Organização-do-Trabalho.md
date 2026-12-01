# Organização do Trabalho

## Issues

Todo trabalho começa com uma **issue**, o cartão de tarefa do GitHub. Ao clicar em *New issue*, escolha um dos modelos.

| Modelo | Quando usar |
|---|---|
| Tarefa | Trabalho comum, como uma tela ou uma rota da API |
| Nova funcionalidade | Sugerir algo novo |
| Bug | Algo não funciona como deveria |
| Crash | Erro grave que derruba a aplicação |
| Interface | Problema visual ou de uso das telas |
| Performance | Lentidão |
| Qualidade de código | Código difícil de manter |
| Documentação | Documentação faltando ou errada |

Uma tarefa tem três campos.

- **Descrição**
- **Critérios de aceite**, que dizem quando ela está pronta
- **Contexto adicional**, com links e dependências

## User stories e sub-issues

Uma user story é grande demais para uma pessoa só, então ela é dividida em **sub-issues**. Por exemplo, a user story de filtrar agricultores por distância tem duas sub-issues, uma para a API e outra para a tela.

User stories são do tipo **Feature** e sub-issues são do tipo **Task**. As duas ficam na mesma milestone. Cada milestone junta as user stories de um assunto, como `Autenticação e Login` e `Gestão do Prédio (Síndico)`.

Cada issue também tem uma prioridade, no campo **Priority**, e um tamanho, no campo **Effort**.

## Labels

**User Story** marca uma user story e **Demanda** marca tarefas e sugestões. As outras labels seguem os modelos de issue, e as labels de status mostram em que pé está cada issue.

| Status | Significado |
|---|---|
| `status: Aguardando revisão` | Ninguém avaliou ainda |
| `status: Pendente` | Aprovada, esperando alguém começar |
| `status: Em progresso` | Alguém está fazendo |
| `status: Resolvido` | Pronta |
| `status: Duplicado` | Já existe outra igual |
| `status: Rejeitado` | Não vai ser feita |

Ao fechar uma issue, troque o status para `status: Resolvido`, `status: Duplicado` ou `status: Rejeitado`.

## Sprints

Usamos o Scrum, com três sprints de três semanas.

| Sprint | Foco |
|---|---|
| 1 | O agricultor e o comprador, cada um sozinho |
| 2 | O contato entre agricultores e compradores |
| 3 | Acabamento das funcionalidades |

Também reservamos dias só para testes, os *Testing Days*, e dias só para refatorar, os *Refactoring Days*. Os *Refactoring Days* acontecem pelo menos a cada duas semanas. Neles, revisamos o código que achamos ruim e os problemas que o SonarCloud aponta.
