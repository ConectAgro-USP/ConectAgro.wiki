# Banco de Dados

Usamos PostgreSQL. Cada tabela é uma classe Python, chamada de **model**, em `server/src/models`.

## Tabelas

| Tabela | O que guarda |
|---|---|
| `users` | Contas de login |
| `farmers` | Agricultores |
| `apartments` | Prédios, representados pelo síndico |
| `buyers` | Moradores, cada um ligado a um prédio |
| `products` | Produtos de cada agricultor |
| `interests` | Quanto um morador quer de cada produto |
| `purchases` | Compras de um prédio |
| `purchase_products` | Itens de cada compra |
| `reviews` | Avaliações de agricultores, de 1 a 5 |

```mermaid
erDiagram
    farmers ||--o{ products : "vende"
    apartments ||--o{ buyers : "tem"
    buyers ||--o{ interests : "registra"
    products ||--o{ interests : "recebe"
    apartments ||--o{ purchases : "faz"
    farmers ||--o{ purchases : "recebe"
    purchases ||--o{ purchase_products : "contém"
    products ||--o{ purchase_products : "aparece em"
    purchases ||--o{ reviews : "gera"
    farmers ||--o{ reviews : "recebe"
```

`farmers`, `apartments` e `buyers` ainda não estão ligadas a `users`. Essa ligação vai ser feita na user story #23.

## Regras importantes

- O item da compra guarda o preço do momento da compra, então mudar o preço depois não altera compras antigas.
- Uma compra pode estar `EM PROGRESSO`, `ENTREGUE` ou `CANCELADA`.
- Não dá para cadastrar produto vencido.
- Cada morador tem no máximo um interesse por produto.

## id e public_id

O `id` é um número interno do banco. As outras tabelas também têm o `public_id`, um código aleatório que não dá para adivinhar, e é ele que a API deve mostrar. A tabela `users` ainda não tem `public_id`.

## Migrations

Uma **migration** é um arquivo em `server/alembic/versions` que registra uma mudança na estrutura do banco. Assim o banco de todos fica igual.

Para atualizar o seu banco, rode `make migrate`. O `make up` e o deploy já fazem isso sozinhos.

Depois de mudar um model, crie a migration com estes passos.

1. Se o model for novo, importe em `server/src/models/__init__.py`.
2. Rode `make makemigration m="descrição da mudança"`.
3. Confira o arquivo gerado e faça o commit junto com o model.

O teste `test_migrations.py` falha se algum model ficar sem migration.

Para abrir o banco no terminal, use `make db-shell`.
