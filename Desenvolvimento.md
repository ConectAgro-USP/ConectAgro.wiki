# Desenvolvimento

## Tecnologias

| Parte | Tecnologias |
|---|---|
| Back-end | Python 3.12, FastAPI, SQLModel, PostgreSQL, Alembic, pytest, Ruff |
| Front-end | React, TypeScript, Vite, Tailwind CSS, React Router, Vitest, ESLint |
| Infraestrutura | Docker na máquina local, Vercel, Render e Neon em produção |

Mais detalhes em [Back-end](Back‐end) e [Front-end](Front‐end).

## Branches

- `main` é a produção, a versão que os usuários acessam. Todo push nela gera um deploy, que publica o site.
- `dev` junta o trabalho do dia a dia.

Crie cada branch a partir da `dev`, com um prefixo.

- `feat/` para funcionalidades, como `feat/filtro-distancia`
- `fix/` para correções
- `refactor/` para refatorações, como `refactor/suite-de-testes`
- `docs/` para documentação

## Commits

Cada commit deve ter uma única mudança. Comece a mensagem pelo tipo.

| Tipo | Quando usar |
|---|---|
| `feat` | Funcionalidade nova |
| `fix` | Correção |
| `test` | Testes |
| `refactor` | Mudança no código que não muda o que ele faz |
| `docs` | Documentação |
| `ci` | Workflows do GitHub Actions |
| `chore` | Configuração e manutenção |

Se a mudança for só de uma parte, diga qual depois do tipo, com `server` ou `web`.

```
feat(server): adiciona a unidade de venda e a foto do produto
fix(web): leva o síndico sem compras às necessidades do prédio
test(server): cobre a trava do produto antes da remoção
docs: remove o DEVLOG, que não é mais usado
```

## Pull Requests

Um **Pull Request**, ou PR, pede para juntar a sua branch na `dev`.

1. Rode `make lint` e `make test`. Se der erro, corrija antes de abrir o PR.
2. Abra o PR para a `dev`, nunca para a `main`.
3. Cite a issue na descrição.
4. Mantenha o PR pequeno, um por problema.

O GitHub roda o lint, os testes e o SonarCloud em todo PR, o PR só será aceito quando todos eles derem sinal verde.

## Publicação

A `main` só recebe PRs vindos da `dev`. Quando a `dev` estiver pronta para ir ao ar, abra um PR da `dev` para a `main`. O merge dispara o deploy, como explicado em [Deploy e CI](Deploy-e-CI).
