# Desenvolvimento

## Tecnologias

| Parte | Tecnologias |
|---|---|
| Back-end | Python 3.12, FastAPI, SQLModel, PostgreSQL, Alembic, pytest, Ruff |
| Front-end | React, TypeScript, Vite, Tailwind CSS, React Router, Vitest, ESLint |
| Infraestrutura | Docker na máquina local, Vercel e Render em produção |

Mais detalhes em [Back-end](Back‐end) e [Front-end](Front‐end).

## Branches

- `main` é a produção, a versão que os usuários acessam. Todo push nela gera um deploy, que publica o site.
- `dev` junta o trabalho do dia a dia.

Crie cada branch a partir da `dev`, com um prefixo.

- `feat/` para funcionalidades, como `feat/filtro-distancia`
- `fix/` para correções
- `docs/` para documentação

## Commits

Cada commit deve ter uma única mudança. Comece a mensagem pelo tipo.

```
feat: adicionar endpoint de listagem de produtores
fix: corrigir validação do formulário de login
docs: atualizar instruções de instalação
test: adicionar testes para o fluxo de autenticação
```

## Pull Requests

Um **Pull Request**, ou PR, pede para juntar a sua branch na `dev`.

1. Rode `make lint` e `make test`. Se der erro, corrija antes de abrir o PR.
2. Abra o PR para a `dev`, nunca para a `main`.
3. Cite a issue na descrição.
4. Mantenha o PR pequeno, um por problema.

O GitHub roda o lint, os testes e o SonarCloud em todo PR.

## Estilo

- O Ruff e o ESLint definem o estilo. Se o `make lint` passa, está certo.
- Comentários explicam **por que** algo foi feito, não o que o código faz.
- Não deixe código comentado.

## Testes

Toda mudança vem com testes. Veja [Testes do Back-end](Testes-do-Back‐end) e [Testes do Front-end](Testes-do-Front‐end).
