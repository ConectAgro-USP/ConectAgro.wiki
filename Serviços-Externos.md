# Serviços Externos

O ConectAgro usa alguns serviços de fora. Uns você só precisa conhecer; para outros, vai precisar de acesso. Nesse caso, peça para alguém do time.

## Para trabalhar no dia a dia

**GitHub**

Onde ficam o código, as issues, os Pull Requests e esta Wiki. O GitHub também roda as verificações automáticas e o deploy (veja [Deploy e CI](Deploy-e-CI)).
Acesso: peça para ser adicionado à organização [ConectAgro-USP](https://github.com/ConectAgro-USP).

**Trello**

Onde ficam registradas as user stories. As issues do GitHub trazem o link do card do Trello no *Contexto adicional*.
Acesso: peça o convite para o quadro.

## Login

**Google OAuth (Google Cloud Console)**

É o que faz funcionar o botão *"Continuar com Google"*. Para usar esse login na sua máquina, você precisa criar as suas próprias credenciais no [Google Cloud Console](https://console.cloud.google.com/apis/credentials). O passo a passo está no [Setup](Setup#2-credenciais-do-google).

## APIs públicas usadas pelo back-end

Essas três não precisam de conta nem de chave. O back-end conversa com elas pelos *connectors*, em `server/src/connectors` (veja [Back-end](Back-end#connectors)).

| Serviço | Para que usamos |
|---|---|
| [BrasilAPI](https://brasilapi.com.br) | Descobrir o endereço e as coordenadas de um CEP |
| [OSRM](https://project-osrm.org) | Calcular a distância e o tempo de carro entre dois pontos |
| [CNPJá](https://cnpja.com) | Confirmar se o CNPJ do prédio existe e está ativo |

Dois cuidados com essas APIs:

- Para muitos CEPs, a BrasilAPI devolve as coordenadas do centro da cidade, e não da rua. Então a distância calculada é uma aproximação.
- A CNPJá tem limite de consultas. Se o limite estourar, a consulta falha. Se o serviço estiver fora do ar, o cadastro continua, mas com um aviso.

## Produção e qualidade

| Serviço | Para que serve |
|---|---|
| [Vercel](https://vercel.com) | Onde o front-end (o site) fica no ar |
| [Render](https://render.com) | Onde o back-end (a API) fica no ar |
| [SonarCloud](https://sonarcloud.io) | Analisa a qualidade do código e a cobertura dos testes a cada PR |

O GitHub faz o deploy na Vercel e no Render sozinho, então no dia a dia você não precisa entrar neles. Os detalhes estão em [Deploy e CI](Deploy-e-CI).
