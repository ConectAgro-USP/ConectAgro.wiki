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

User stories são do tipo **Feature** e sub-issues são do tipo **Task**. As duas ficam na mesma milestone.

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

Tarefas já nascem como **Pendente**. Atualize o status ao começar e ao terminar, assim ninguém faz o mesmo trabalho duas vezes.

## Bloqueios

Se uma issue depende de outra, ela aparece como **Blocked**. O *Contexto adicional* diz de qual issue ela depende.

## Trello

As user stories também estão no Trello. Cada issue tem o link do card no *Contexto adicional*.

## Do começo ao fim

1. Pegue uma issue **Pendente** e sem bloqueio e mude para **Em progresso**.
2. Crie uma branch a partir da `dev`, como explicado em [Desenvolvimento](Desenvolvimento#branches).
3. Faça commits pequenos.
4. Rode `make lint` e `make test`.
5. Abra um Pull Request para a `dev` citando a issue.
6. Depois do merge, mude para **Resolvido**.
