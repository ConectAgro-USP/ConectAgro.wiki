# Serviços Externos

Peça ao time o acesso aos serviços que precisar.

## Dia a dia

- **GitHub** guarda o código, as issues e esta Wiki, e roda o CI e o deploy. Peça para entrar na organização [ConectAgro-USP](https://github.com/ConectAgro-USP).
- **Trello** guarda as user stories. Peça o convite para o quadro.

## Login com Google

O botão *Continuar com Google* usa credenciais OAuth do [Google Cloud Console](https://console.cloud.google.com/apis/credentials). Cada pessoa cria as suas, como explicado no [Setup](Setup#2-login-com-google).

## APIs públicas

O back-end usa três APIs gratuitas, sem chave, por meio dos [connectors](Back‐end#connectors).

| Serviço | Uso |
|---|---|
| [BrasilAPI](https://brasilapi.com.br) | Endereço e coordenadas de um CEP |
| [OSRM](https://project-osrm.org) | Distância de carro entre dois pontos |
| [CNPJá](https://cnpja.com) | Situação do CNPJ do prédio |

Para muitos CEPs, a BrasilAPI devolve o centro da cidade, então a distância é aproximada. A CNPJá tem limite de consultas.

## Produção

| Serviço | Uso |
|---|---|
| [Vercel](https://vercel.com) | Hospeda o front-end |
| [Render](https://render.com) | Hospeda o back-end |
| [SonarCloud](https://sonarcloud.io) | Mede a qualidade do código a cada PR |

O deploy é automático, então no dia a dia não é preciso entrar nesses serviços. Veja [Deploy e CI](Deploy-e-CI).
