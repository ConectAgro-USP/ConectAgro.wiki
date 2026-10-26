# Setup

Este é o passo a passo para rodar o ConectAgro na sua máquina. Leva uns 20 minutos na primeira vez.

## Como o projeto está dividido

O repositório tem duas partes principais:

- `server/`: o **back-end**. É uma API em Python, feita com FastAPI: o programa que recebe as chamadas do site e guarda os dados num banco de dados PostgreSQL.
- `web/`: o **front-end**. É o site que roda no navegador, feito em React (uma biblioteca para montar telas) com TypeScript (JavaScript com tipos).

Para não ter que instalar o banco e todo o resto na mão, usamos o **Docker**. Ele roda programas dentro de *containers*, que são ambientes isolados criados a partir de uma *imagem* (um "molde" com tudo já instalado).

Há dois jeitos de rodar o projeto:

- **Tudo no Docker** (`make up`): o mais simples. Bom para ver o sistema funcionando.
- **Modo de desenvolvimento**: só o banco fica no Docker, e o back-end e o front-end rodam direto na sua máquina. Toda vez que você salva um arquivo, a mudança aparece na hora (isso se chama *hot-reload*). É o modo que você vai usar para programar.

## O que instalar antes

- **Git**
- **Docker** e **Docker Compose**
- **GNU Make**, que roda os atalhos do arquivo `Makefile` (como `make up`), e um terminal Linux. No Windows, use o **WSL2**, que roda um Linux dentro do Windows.
- **Python 3.12** e **Node.js 22.12 ou mais novo**, para o modo de desenvolvimento e para rodar `make lint` e `make test`.

Depois, clone o repositório e mude para a branch `dev`, que é onde o trabalho do dia a dia acontece (veja [Desenvolvimento](Desenvolvimento#branches)):

```bash
git clone https://github.com/ConectAgro-USP/ConectAgro.git
cd ConectAgro
git checkout dev
```

## 1. Criar o arquivo `.env`

O `.env` guarda as configurações e senhas do projeto como *variáveis de ambiente*: linhas no formato `NOME=valor` que os programas leem ao iniciar. Comece copiando o exemplo:

```bash
cp .env.example .env
```

Os campos `SESSION_SECRET_KEY` e `JWT_SECRET_KEY` precisam de valores aleatórios com pelo menos 32 caracteres. Rode o comando abaixo duas vezes, uma para cada campo, e cole cada resultado depois do `=` (por exemplo, `JWT_SECRET_KEY=9f3a...`):

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

> Nunca faça commit do `.env`: ele guarda senhas, e uma senha que vai parar no GitHub precisa ser trocada. Ele já está no `.gitignore` (a lista de arquivos que o Git ignora), então é só não forçar com `git add -f`.

## 2. Credenciais do Google

Este passo só é necessário para usar o botão *"Continuar com Google"*. Se você não vai mexer no login agora, pode pular e voltar aqui depois.

O login com Google usa o **OAuth**, um padrão que deixa a pessoa entrar com a conta do Google sem passar a senha para o nosso site. Para isso, o Google precisa conhecer o nosso site:

1. Entre no [Google Cloud Console](https://console.cloud.google.com/apis/credentials) e crie um projeto, se ainda não tiver um.
2. Configure a *OAuth consent screen* (a tela que pergunta se a pessoa aceita entrar com o Google).
3. Crie um **OAuth 2.0 Client ID** do tipo **Web application**.
4. Em *Authorized redirect URIs* (os endereços para onde o Google pode mandar a pessoa de volta depois do login), adicione estes dois:
   - `http://localhost:5173/api/auth/callback/google` (modo de desenvolvimento)
   - `http://localhost:8000/api/auth/callback/google` (tudo no Docker)
5. Copie o *Client ID* e o *Client Secret* para `GOOGLE_CLIENT_ID` e `GOOGLE_CLIENT_SECRET` no `.env`.

## 3. Rodar tudo no Docker

```bash
make up
```

Esse comando monta a imagem do back-end (que já inclui o front-end pronto), sobe o banco e aplica as *migrations*, que são as mudanças na estrutura do banco (veja [Banco de Dados](Banco-de-Dados#migrations)).

O comando continua rodando e mostrando os logs. Quando aparecer `Uvicorn running on http://0.0.0.0:8000`, abra `http://localhost:8000`. Para parar, aperte `Ctrl+C` (ou rode `make down` em outro terminal).

## 4. Rodar no modo de desenvolvimento

Você vai precisar de três terminais.

**Terminal 1: banco de dados**

```bash
docker compose up db
```

**Terminal 2: back-end**

```bash
cd server
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
dotenv -f ../.env run -- alembic upgrade head
uvicorn src.main:app --reload --env-file ../.env
```

O que cada linha faz:

- `python3 -m venv .venv` cria um *ambiente virtual*: a pasta `.venv`, com as bibliotecas só deste projeto.
- `source .venv/bin/activate` ativa esse ambiente no terminal.
- `pip install` instala as bibliotecas nele.
- A linha do `alembic` aplica as migrations no banco. O `dotenv ... run --` só serve para o comando ler o `.env`.
- `uvicorn` é o servidor que deixa a API no ar.

Na primeira vez, rode tudo. Nas próximas, basta ativar o ambiente e rodar o `uvicorn`. Sempre que chegar uma migration nova (por exemplo, depois de um `git pull`), rode de novo a linha do `alembic`.

**Terminal 3: front-end**

```bash
cd web
npm install
npm run dev
```

Abra `http://localhost:5173`. O front-end manda todas as chamadas que começam com `/api` para o back-end na porta 8000, então os dois funcionam juntos sem configuração extra.

## Comandos do Makefile

O `Makefile` junta os comandos mais usados. Rode sempre a partir da raiz do repositório.

| Comando | O que faz |
|---|---|
| `make up` | Monta a imagem e sobe tudo no Docker |
| `make down` | Derruba os containers |
| `make build` | Só monta a imagem, sem subir nada |
| `make logs` | Mostra os logs dos containers |
| `make migrate` | Aplica as migrations pendentes |
| `make makemigration m="mensagem"` | Cria uma nova migration |
| `make server-shell` | Abre um terminal dentro do container do back-end |
| `make db-shell` | Abre o `psql` (o terminal do PostgreSQL) dentro do container do banco |
| `make dev-server` | Back-end com hot-reload |
| `make dev-web` | Front-end com hot-reload |
| `make lint` | Confere o estilo e os tipos do código do back-end e do front-end |
| `make test` | Roda os testes do back-end e depois os do front-end |

Os comandos `make dev-server`, `make lint` e `make test` precisam da `.venv` ativa. Na raiz do repositório, ative com `source server/.venv/bin/activate`. O `make lint` e o `make test` param no primeiro erro, então uma falha no back-end impede que o front-end seja verificado.

## Deu erro?

Veja a página de [Troubleshooting](Troubleshooting). Se o seu problema não estiver lá, peça ajuda ao time e depois adicione a solução na página.
