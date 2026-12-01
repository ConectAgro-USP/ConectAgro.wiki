# Setup

## Estrutura

- `server/` é o **back-end**, uma API em Python com FastAPI e banco PostgreSQL. A API é o programa que recebe os pedidos do site e devolve os dados.
- `web/` é o **front-end**, o site em React com TypeScript.

Usamos o **Docker** para rodar o banco sem instalar nada na mão. Ele roda cada programa num ambiente isolado, chamado *container*.

## Pré-requisitos

- Git
- Docker e Docker Compose
- GNU Make e um terminal Linux, que no Windows é o WSL2
- Python 3.12 e Node.js 22.12 ou mais novo

Clone o repositório e mude para a branch `dev`, onde fica o trabalho do dia a dia.

```bash
git clone https://github.com/ConectAgro-USP/ConectAgro.git
cd ConectAgro
git checkout dev
```

## 1. Criar o `.env`

O `.env` guarda as configurações e senhas locais. Copie o exemplo.

```bash
cp .env.example .env
```

Gere um valor para `SESSION_SECRET_KEY` e outro para `JWT_SECRET_KEY` com este comando.

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

Nunca faça commit do `.env`.

## 2. Login com Google

Só é necessário para usar os botões do Google.

1. No [Google Cloud Console](https://console.cloud.google.com/apis/credentials), crie um projeto e configure a *OAuth consent screen*. Escolha *External* e adicione o seu e-mail em *Test users*.
2. Crie um **OAuth 2.0 Client ID** do tipo **Web application**.
3. Em *Authorized redirect URIs*, adicione `http://localhost:5173/api/auth/callback/google` e `http://localhost:8000/api/auth/callback/google`.
4. Copie o Client ID e o Client Secret para `GOOGLE_CLIENT_ID` e `GOOGLE_CLIENT_SECRET` no `.env`.

## 3. Rodar tudo no Docker

```bash
make up
```

Quando aparecer `Uvicorn running`, abra `http://localhost:8000`. Para parar, use `Ctrl+C`.

## 4. Modo de desenvolvimento

É o melhor modo para programar, porque cada arquivo salvo aparece na hora. Você vai precisar de três terminais.

```bash
# Terminal 1, banco
docker compose up db

# Terminal 2, back-end
cd server
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
dotenv -f ../.env run -- alembic upgrade head
uvicorn src.main:app --reload --env-file ../.env

# Terminal 3, front-end
cd web
npm install
npm run dev
```

Abra `http://localhost:5173`.

O `venv` cria um ambiente só com as bibliotecas do projeto, o `alembic` atualiza o banco e o `uvicorn` liga o back-end. Nas próximas vezes, o terminal 2 só precisa do `cd`, do `source`, do `alembic` e do `uvicorn`.

## Comandos do Makefile

| Comando | O que faz |
|---|---|
| `make up` | Sobe tudo no Docker |
| `make down` | Derruba os containers |
| `make build` | Só gera a imagem, sem recriar os containers |
| `make logs` | Acompanha os logs dos containers |
| `make migrate` | Atualiza o banco |
| `make makemigration m="msg"` | Cria uma migration |
| `make server-shell` | Abre o terminal do container do back-end |
| `make db-shell` | Abre o terminal do banco |
| `make lint` | Confere o estilo e os tipos do código |
| `make test` | Roda todos os testes e mede a cobertura |
| `make dev-server` | Liga o back-end no modo de desenvolvimento |
| `make dev-web` | Liga o front-end no modo de desenvolvimento |

Antes de `make lint`, `make test` e `make dev-server`, ative o ambiente com `source server/.venv/bin/activate`.

Se der algum erro, veja o [Troubleshooting](Troubleshooting).
