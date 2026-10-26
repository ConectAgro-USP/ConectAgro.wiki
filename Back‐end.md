# Back-end

A API do ConectAgro, em Python com FastAPI, fica em `server/`. Ela recebe as requisições do site, aplica as regras de negócio e salva os dados no [banco](Banco-de-Dados).

## Camadas

O código em `server/src` é dividido por responsabilidade.

| Pasta | Responsabilidade |
|---|---|
| `api/routes` | Recebe as requisições e devolve as respostas |
| `services` | Regras de negócio |
| `repository` | Leitura e escrita no banco |
| `connectors` | Chamadas às APIs externas |
| `models` | Tabelas e formatos de entrada e saída |
| `auth` | Cliente do login com Google |
| `core` | Configuração, segurança e conexão com o banco |

A rota chama o service, que chama o repository. Quando algo dá errado, o service lança um erro de `services/exceptions.py` e a rota devolve o código HTTP certo.

## Rotas

| Rota | O que faz |
|---|---|
| `GET /api/health` | Diz se a API está no ar |
| `POST /api/auth/register` | Cria uma conta, sem fazer login |
| `POST /api/auth/login` | Login com e-mail e senha |
| `GET /api/auth/login/google` | Login com Google |
| `GET /api/auth/me` | Devolve o usuário logado |
| `POST /api/auth/logout` | Sai da conta |

`GET` busca dados e `POST` envia dados. Com o back-end rodando em modo `dev`, a lista completa das rotas fica em `http://localhost:8000/docs`.

## Autenticação

Depois do login, o back-end guarda um **token JWT** num cookie chamado `access_token`. O token identifica o usuário e vale por 7 dias. As senhas são salvas apenas como hash Argon2, nunca como texto.

Para uma rota exigir login, use o parâmetro `CurrentUser`.

```python
@router.get("/me", response_model=UserRead)
async def read_current_user(current_user: CurrentUser):
    return current_user
```

## Connectors

Só os connectors chamam as APIs públicas, e só os services usam os connectors.

| Connector | Uso |
|---|---|
| `BrasilApiConnector` | Endereço e coordenadas de um CEP |
| `OsrmConnector` | Distância entre dois pontos |
| `CnpjaConnector` | Dados de um CNPJ |

O `DistanceService` calcula a distância entre dois CEPs e o `CnpjService` valida o CNPJ, inclusive o novo CNPJ com letras. Se a API externa falhar ou passar de 5 segundos, o connector lança `ExternalServiceError`.

## Configuração

O `core/config.py` lê as configurações. Na sua máquina, elas vêm do `.env`. Em produção, vêm do painel do Render. Sem `APP_FLAVOR=dev`, o back-end roda como produção.

## Nova funcionalidade

1. Crie o model e importe em `models/__init__.py`.
2. Gere a [migration](Banco-de-Dados#migrations).
3. Escreva o repository e o service.
4. Crie a rota, receba o service por `api/deps.py` e registre a rota em `api/routes/__init__.py`.
5. Escreva os [testes](Testes-do-Back‐end).
