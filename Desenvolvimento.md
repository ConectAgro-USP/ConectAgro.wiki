# Desenvolvimento

Aqui estão as tecnologias do projeto e o que o time combinou sobre como escrever código, fazer commits e abrir Pull Requests.

## Tecnologias

**Back-end** (pasta `server/`)

- **Python 3.12**
- **FastAPI**: o framework que cria a API. Um framework já resolve a parte repetitiva (receber as chamadas e devolver as respostas), e você só escreve o que cada rota faz.
- **SQLModel**: liga as classes Python às tabelas do banco. Assim você escreve Python em vez de SQL na maior parte do tempo.
- **PostgreSQL**: o banco de dados.
- **Alembic**: cuida das *migrations*, que são as mudanças na estrutura do banco.
- **pytest**: os testes.
- **Ruff**: confere o estilo do código Python.

**Front-end** (pasta `web/`)

- **React** com **TypeScript**: a tela é montada com *componentes*, que são funções que devolvem um pedaço da página (um botão, um formulário) e podem ser reaproveitadas.
- **Vite**: roda o site em modo de desenvolvimento e gera a versão final que vai para o ar (o *build*).
- **Tailwind CSS**: a estilização, feita com classes direto no código das telas.
- **React Router**: a navegação entre páginas.
- **Vitest** e **Testing Library**: os testes.
- **ESLint**: confere o estilo do código TypeScript.

**Infraestrutura**

- **Docker**: para rodar o banco e o projeto na sua máquina.
- **Vercel** (front-end) e **Render** (back-end): onde o projeto roda em **produção**, isto é, a versão no ar que os usuários de verdade acessam.

Para entender cada parte com mais calma, veja [Back-end](Back-end) e [Front-end](Front-end).

## Branches

Temos duas branches fixas:

- `main`: o que está em produção. Todo push nela gera um deploy.
- `dev`: onde juntamos o trabalho do dia a dia.

Para cada issue, crie uma branch nova **a partir da `dev`**, com um nome que diga o que ela faz:

- `feat/nome-da-funcionalidade` para coisas novas (por exemplo, `feat/filtro-distancia`)
- `fix/nome-do-bug` para correções (por exemplo, `fix/login-email-maiusculo`)
- `docs/descricao` para documentação

Você vai encontrar branches antigas com `feature/` e `chore/`. Para as novas, prefira os prefixos acima.

## Commits

Cada commit deve ter **uma única mudança lógica**. Se você precisar da palavra "e" para descrever o commit, provavelmente ele deveria ser dois. Commits pequenos são mais fáceis de revisar e, se algo quebrar, de desfazer.

Comece a mensagem com o tipo da mudança:

```
feat: adicionar endpoint de listagem de produtores
fix: corrigir validação do formulário de login
docs: atualizar instruções de instalação
test: adicionar testes para o fluxo de autenticação
refactor: separar a validação de CEP em uma função
chore: atualizar dependências do front-end
```

## Pull Requests

Um **Pull Request** (PR) é o pedido para juntar o código da sua branch na `dev`. Outra pessoa do time revisa antes de aceitar.

1. Rode `make lint` e `make test` antes. Se algum falhar, o PR não é aceito, e é bem mais rápido descobrir isso na sua máquina do que esperar o GitHub.
2. Abra o PR para a `dev`, não para a `main`.
3. Cite na descrição a issue que o PR resolve.
4. Mantenha o PR pequeno: um PR por problema ou funcionalidade. PR pequeno é revisado mais rápido e com mais atenção.

Quando você abre o PR, o GitHub roda sozinho o lint, os testes e a análise do SonarCloud. Se algo ficar vermelho, clique no detalhe para ver o que falhou.

## Estilo de código

- O **Ruff** (back-end) e o **ESLint** (front-end) definem o estilo. Se o `make lint` passar, o estilo está certo.
- No Python, as linhas podem ter até 100 caracteres.
- Escreva comentários que expliquem **por que** algo foi feito, e não **o que** o código faz. Por exemplo, `# a BrasilAPI às vezes devolve o centro da cidade, então a distância é aproximada` ajuda quem lê; `# calcula a distância` não acrescenta nada.
- Não deixe código comentado "para depois". Se precisar dele, o Git guarda o histórico.

## Testes

Toda mudança deve vir com testes: é o que garante que a próxima pessoa não quebre o seu código sem perceber. Os detalhes de como escrever e rodar estão em:

- [Testes do Back-end](Testes-do-Back-end)
- [Testes do Front-end](Testes-do-Front-end)

## Por fim

Dê títulos curtos e claros às issues e aos PRs, e antes de abrir uma issue procure se já existe uma parecida. E, na dúvida, pergunte no grupo: ninguém sabe tudo, e perguntar cedo poupa retrabalho.
