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
| `core` | Configuração, segurança, conexão com o banco e validadores, como o de CPF |
| `scripts` | Scripts para rodar uma vez, como o que preenche as coordenadas que faltam |

A rota chama o service, que chama o repository. Quando algo dá errado, o service lança um erro de `services/exceptions.py` e a rota devolve o código HTTP certo. As mensagens de erro saem em português, inclusive as de validação, traduzidas em `api/validation_messages.py`.

## Autenticação

Depois do login, o back-end guarda um **token JWT** num cookie chamado `access_token`. O token identifica o usuário e vale por 7 dias. As senhas são salvas apenas como hash Argon2, nunca como texto.

O token também leva a versão da sessão do usuário. O logout muda essa versão, então todos os tokens antigos param de valer, em todos os aparelhos.

Para uma rota exigir login, use o parâmetro `CurrentUser`.

```python
@router.get("/me", response_model=UserRead)
async def read_current_user(current_user: CurrentUser):
    return current_user
```

Numa rota aberta a visitantes, use o `OptionalUser`, que fica `None` para quem não entrou.

## Limites de tentativas

O `api/rate_limits.py` limita o login, a criação de contas, o cadastro de perfis e o envio de fotos. Os limites contam por conta e por IP. Quem passa do limite recebe `Muitas tentativas. Tente novamente mais tarde`.

Os limites ficam na memória do processo. Por isso a API roda com um processo só, e os limites zeram quando ela reinicia.

## Connectors

Só os connectors chamam as APIs públicas, e só os services usam os connectors.

| Connector | Uso |
|---|---|
| `BrasilApiConnector` | Endereço e coordenadas de um CEP |
| `CnpjaConnector` | Dados de um CNPJ |

O `CepService` e o `CnpjService` guardam cada consulta por 1 hora. Assim a mesma pergunta não vai duas vezes para a API. O `CnpjService` também valida o CNPJ, inclusive o novo CNPJ com letras.

Se a API externa falhar ou passar de 5 segundos, o connector tenta mais uma vez. Se falhar de novo, ele lança `ExternalServiceError`.

As coordenadas do agricultor e do prédio são salvas no cadastro. Na busca por raio, o banco primeiro descarta os agricultores longe do prédio, por latitude e longitude. Depois, o `distance_service.py` calcula a distância em linha reta dos que sobraram.

## Configuração

O `core/config.py` lê as configurações. Na sua máquina, elas vêm do `.env`. Em produção, vêm do painel do Render. Sem `APP_FLAVOR=dev`, o back-end roda como produção.

Com o back-end rodando em modo `dev`, a lista completa das rotas fica em `http://localhost:8000/docs`. Em produção, essa lista fica desligada.

## Nova funcionalidade

1. Crie o model e importe em `models/__init__.py`.
2. Gere a [migration](Banco-de-Dados#migrations).
3. Escreva o repository e o service.
4. Crie a rota, receba o service por `api/deps.py` e registre a rota em `api/routes/__init__.py`.
