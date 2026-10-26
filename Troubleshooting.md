# Troubleshooting

Se você resolver um problema que não está aqui, adicione a solução nesta página.

## `address already in use` ao subir o Postgres

Já existe um PostgreSQL usando a porta 5432. Troque `POSTGRES_PORT` no `.env`, por exemplo para 5433.

## O back-end não conecta no Postgres

Fora do Docker, o `DATABASE_URL` precisa usar `localhost`, e não `db`.

## O back-end não sobe por causa das chaves

`SESSION_SECRET_KEY` e `JWT_SECRET_KEY` precisam ter pelo menos 32 caracteres. Gere novas como no [Setup](Setup#1-criar-o-env).

## `redirect_uri_mismatch` no login com Google

A Redirect URI no Google Cloud Console deve ser exatamente `http://localhost:5173/api/auth/callback/google` no modo de desenvolvimento, ou `http://localhost:8000/api/auth/callback/google` no `make up`.

## Migration vazia ou tabela não encontrada

O model novo precisa estar importado em `server/src/models/__init__.py`.

## `test_migrations_match_models` falhou

Algum model mudou sem migration. Rode `make makemigration m="descrição"`.

## O front-end não muda no `make up`

O `make up` usa uma cópia pronta do site. Para programar, use o modo de desenvolvimento do [Setup](Setup#4-modo-de-desenvolvimento).
