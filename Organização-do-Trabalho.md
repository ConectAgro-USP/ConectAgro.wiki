# Organização do Trabalho

Este é o nosso jeito de organizar o trabalho no GitHub: issues, labels, milestones e o caminho de uma tarefa até chegar em produção. Se você só quer saber como pegar a sua primeira tarefa, vá direto para [Do começo ao fim](#do-começo-ao-fim).

## Issues

Todo trabalho começa com uma **issue**: um cartão de tarefa (ou de problema) dentro do repositório no GitHub, com título, descrição e espaço para conversa.

Não existe issue em branco. Ao clicar em *New issue*, você escolhe um dos modelos abaixo, e assim toda issue já chega com o que a pessoa que vai pegá-la precisa saber.

| Modelo | Quando usar |
|---|---|
| Tarefa | Um trabalho comum: uma tela, uma rota da API, uma modelagem |
| Nova funcionalidade | Sugerir algo novo para o ConectAgro |
| Bug | Algo não funciona como esperado, mas a aplicação continua de pé |
| Crash | Um erro grave, que trava ou derruba a aplicação |
| Interface | Problemas na aparência ou na usabilidade das telas |
| Performance | Lentidão e travamentos |
| Qualidade de código | Trechos muito complexos ou difíceis de manter |
| Documentação | Algo faltando ou errado na documentação |

Uma boa tarefa tem três partes:

- **Descrição**: o que fazer.
- **Critérios de aceite**: o que precisa estar pronto para fechar a issue. Por exemplo: *"a rota devolve 404 quando o produto não existe"*.
- **Contexto adicional**: links, dependências e observações.

## User stories e sub-issues

As funcionalidades grandes são **user stories** (veja [Sobre o ConectAgro](Sobre-o-ConectAgro#user-stories)). Uma user story é grande demais para fazer de uma vez. Por isso, nós a quebramos em **sub-issues**, que são as tarefas.

Por exemplo, a user story *"Como comprador, gostaria de filtrar agricultores por distância"* tem duas sub-issues:

- Criar API de busca de agricultores por distância
- Criar tela de filtro de agricultores por distância

No GitHub, a user story mostra quantas sub-issues já foram fechadas. Nesse exemplo, aparece `1 / 2` quando uma das duas estiver pronta.

Também usamos o campo **Type** das issues: user stories são do tipo **Feature**, e as sub-issues são do tipo **Task**.

## Labels

As labels dizem o que a issue é e em que situação ela está.

**O que é a issue**

- **User Story**: uma funcionalidade grande, vista pelo usuário, dividida em sub-issues.
- **Demanda**: uma tarefa, melhoria ou sugestão.
- **Bug**, **Crash**, **Interface**, **Performance**, **Qualidade do código** e **Documentação**: seguem os modelos da tabela acima.

**Status**

| Label | Significado |
|---|---|
| status: Aguardando revisão | Ninguém do time avaliou a issue ainda |
| status: Pendente | Aprovada, esperando alguém começar |
| status: Em progresso | Alguém está trabalhando nela agora |
| status: Resolvido | Pronta e entregue |
| status: Duplicado | Já existe outra issue igual |
| status: Rejeitado | Não vai ser feita |

Issues abertas com o modelo **Tarefa** já começam como **Pendente**. As dos outros modelos começam como **Aguardando revisão**.

Atualize a label de status quando começar e quando terminar uma issue. É assim que o resto do time sabe que a tarefa já tem dono, e ninguém faz o mesmo trabalho duas vezes.

## Milestones

Cada issue fica em uma **milestone**, que é a área do produto dela (as cinco áreas estão em [Sobre o ConectAgro](Sobre-o-ConectAgro#milestones)). As sub-issues ficam sempre na mesma milestone da user story delas.

## Bloqueios entre issues

Muitas tarefas dependem de outras. Por exemplo, quase todas as user stories dependem de *"me identificar como agricultor, síndico ou morador"*, porque sem isso o sistema não sabe quem é quem.

Quando isso acontece, a issue aparece como **Blocked** no GitHub, e o *Contexto adicional* diz de qual issue ela depende. Antes de pegar uma tarefa, confira se ela não está bloqueada.

## Trello

As user stories também ficam registradas no Trello. Cada issue traz, no *Contexto adicional*, o link para o card da user story correspondente.

## Do começo ao fim

1. Escolha uma issue **Pendente** que não esteja bloqueada e mude o status para **Em progresso**.
2. Crie uma branch a partir da `dev` (veja os nomes em [Desenvolvimento](Desenvolvimento#branches)).
3. Faça o trabalho com commits pequenos e claros.
4. Rode `make lint` e `make test`.
5. Abra um Pull Request para a `dev`, citando a issue.
6. Depois da revisão e do merge (quando o PR é aceito e o seu código entra na `dev`), mude o status para **Resolvido**.

De tempos em tempos, fazemos o merge da `dev` na `main`, e o código vai para produção (veja [Deploy e CI](Deploy-e-CI)).
