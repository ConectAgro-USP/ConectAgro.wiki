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

## O site demora para abrir

No plano grátis, o Render desliga a API depois de 15 minutos sem uso. O primeiro acesso depois disso leva cerca de 2 minutos. Espere e recarregue a página.

## `Muitas tentativas. Tente novamente mais tarde`

Algum limite de tentativas foi atingido, como o de 5 senhas erradas em 15 minutos. Espere alguns minutos. Na sua máquina, reiniciar o back-end zera os limites.

## `Não foi possível consultar o CNPJ agora`

A CNPJá aceita só 5 consultas por minuto por IP. Espere um minuto e tente de novo.

## `Não conseguimos localizar este CEP no mapa`

A BrasilAPI não tem as coordenadas desse CEP. Use um CEP próximo, como o de uma rua vizinha.

## Agricultor fora da busca por distância

Agricultores cadastrados antes das coordenadas ficam fora da busca por raio. Rode este comando uma vez, de dentro da pasta `server`, com o `DATABASE_URL` do banco a corrigir.

```bash
python -m src.scripts.backfill_coordinates
```

Se algum CEP não tiver coordenadas, o perfil aparece no resumo para ser corrigido na mão.

## A etapa `migrations` do CI falha com os testes passando

Os testes usam SQLite e essa etapa usa PostgreSQL. Rode `make migrate` para ver o erro no seu banco.

## O deploy falha esperando a API

O `deploy.yml` espera até 20 minutos o `/api/health` responder com o commit novo. Veja os logs no painel do Render para saber por que a API não subiu.
