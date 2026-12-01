# Serviços Externos

Em concordância com o solicitado no enunciado original da tarefa que deu origem a este projeto, fazemos uso de diversos serviços já prontos, em especial, de APIs públicas e gratuitas para a implementação deste projeto como listado a seguir.

## Login com Google

Os botões do Google usam credenciais OAuth do [Google Cloud Console](https://console.cloud.google.com/apis/credentials). Cada pessoa cria as suas, como explicado no [Setup](Setup#2-login-com-google).

## APIs públicas

O back-end usa duas APIs gratuitas, sem chave, por meio dos [connectors](Back‐end#connectors).

| Serviço | Uso |
|---|---|
| [BrasilAPI](https://brasilapi.com.br) | Endereço e coordenadas de um CEP |
| [CNPJá](https://cnpja.com) | Situação do CNPJ do prédio |

As coordenadas ficam salvas no cadastro, e a distância é calculada em linha reta. Para muitos CEPs, a BrasilAPI devolve o centro da cidade, então a distância é aproximada.

A CNPJá aceita só 5 consultas por minuto por IP. Por isso o back-end guarda cada CNPJ consultado por 1 hora. Assim o cadastro do prédio não consulta o mesmo CNPJ duas vezes. Essas consultas ficam na memória e somem quando a API reinicia.

## APIs que ficaram de fora

A [OSRM](https://project-osrm.org) calculava a distância de carro entre dois pontos. Cada cálculo levava cerca de meio segundo, então a busca por 30 agricultores demorava 15 segundos. Ela saiu do projeto, e a distância passou a ser em linha reta.

As APIs do CAF e do e-CAC validariam os agricultores e os síndicos. Elas pedem uma chave da SERPRO, que o projeto não tem.

## Produção

| Serviço | Uso |
|---|---|
| [Vercel](https://vercel.com) | Hospeda o front-end |
| [Render](https://render.com) | Hospeda o back-end |
| [Neon](https://neon.com) | Hospeda o banco de dados |
| [SonarCloud](https://sonarcloud.io) | Mede a qualidade do código a cada PR |

O deploy é automático, então no dia a dia não é preciso entrar nesses serviços. Veja [Deploy e CI](Deploy-e-CI).
