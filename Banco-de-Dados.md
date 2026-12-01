# Banco de Dados

Usamos PostgreSQL. Em produção, o banco fica no Neon. Cada tabela é uma classe Python, chamada de **model**, em `server/src/models`.

## Tabelas

| Tabela | O que guarda |
|---|---|
| `users` | Contas de login |
| `farmers` | Agricultores |
| `apartments` | Prédios, representados pelo síndico |
| `buyers` | Moradores, cada um ligado a um prédio |
| `products` | Produtos de cada agricultor |
| `product_pictures` | A foto de cada produto |
| `interests` | Quanto um morador quer de cada produto |
| `purchases` | Compras de um prédio |
| `purchase_parts` | A parte de cada agricultor numa compra |
| `purchase_products` | Itens de cada parte da compra |
| `reviews` | Avaliações de agricultores, de 1 a 5 |

```mermaid
erDiagram
    users ||--o| farmers : "é"
    users ||--o| apartments : "é"
    users ||--o| buyers : "é"
    farmers ||--o{ products : "vende"
    products ||--o| product_pictures : "tem"
    apartments ||--o{ buyers : "tem"
    buyers ||--o{ interests : "registra"
    products ||--o{ interests : "recebe"
    apartments ||--o{ purchases : "faz"
    purchases ||--o{ purchase_parts : "é dividida em"
    farmers ||--o{ purchase_parts : "entrega"
    purchase_parts ||--o{ purchase_products : "contém"
    products ||--o{ purchase_products : "aparece em"
    purchase_parts ||--o{ interests : "atende"
    purchases ||--o{ reviews : "gera"
    farmers ||--o{ reviews : "recebe"
```

Cada usuário tem no máximo um perfil, em `farmers`, `apartments` ou `buyers`.

## Regras importantes

- O item da compra guarda o preço do momento da compra, então mudar o preço depois não altera compras antigas.
- Cada parte da compra pode estar `EM PROGRESSO`, `ENTREGUE` ou `CANCELADA`. O status da compra sai das partes.
- Não dá para cadastrar produto vencido.
- Cada morador tem no máximo um interesse por produto.
- A unidade de venda de um produto trava depois do primeiro interesse ou da primeira compra.
- O vínculo do morador com o prédio fica em `buyers`, com o status `PENDENTE`, `APROVADO` ou `RECUSADO`.
- Só dá para avaliar um agricultor depois que a parte dele foi entregue. Cada pessoa avalia cada agricultor uma vez por compra.

## id e public_id

O `id` é um número interno do banco. As tabelas que a API mostra também têm o `public_id`, um código aleatório que não dá para adivinhar. É ele que a API deve mostrar. A tabela `users` não tem `public_id`, e a API nunca mostra o `id` de um usuário.

## Migrations

Uma **migration** é um arquivo em `server/alembic/versions` que registra uma mudança na estrutura do banco. Assim o banco de todos fica igual.

Para atualizar o seu banco, rode `make migrate`. O `make up` e o deploy já fazem isso sozinhos.

Depois de mudar um model, crie a migration com estes passos.

1. Se o model for novo, importe em `server/src/models/__init__.py`.
2. Rode `make makemigration m="descrição da mudança"`.
3. Confira o arquivo gerado e faça o commit junto com o model.

O teste `tests/infra/test_migrations.py` falha se algum model ficar sem migration. Os testes usam SQLite, então o CI também aplica as migrations num PostgreSQL de verdade. Veja [Deploy e CI](Deploy-e-CI#ci).

Para abrir o banco no terminal, use `make db-shell`.
