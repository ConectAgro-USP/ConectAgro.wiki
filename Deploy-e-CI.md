# Deploy e CI

## Onde o projeto roda

```mermaid
flowchart LR
    U[Usuário] --> V[Vercel, site]
    V -->|/api| R[Render, API]
    R --> DB[(Neon, PostgreSQL)]
    R --> B[BrasilAPI]
    R --> C[CNPJá]
    R --> G[Login com Google]
```

O site fica em [conectagro-usp.vercel.app](https://conectagro-usp.vercel.app). A Vercel serve o site e repassa as chamadas `/api` para a API no Render, como definido em `web/vercel.json`.

No plano grátis, o Render desliga a API depois de 15 minutos sem uso. Ela leva cerca de 2 minutos para voltar, então o primeiro acesso depois disso é lento.

## CI

O CI é a conferência automática que o GitHub faz no código. O arquivo `.github/workflows/ci.yml` roda em todo PR para a `dev` ou a `main` e em todo push na `dev`. Ele tem três etapas.

- **web** roda o lint, os testes com cobertura e o build, que gera a versão final do site.
- **server** roda o lint e os testes com cobertura.
- **migrations** aplica todas as migrations num PostgreSQL de verdade. Ela também confere que só existe uma *head*, a última migration da fila.

Os testes usam SQLite, então é a etapa **migrations** que pega os erros que só aparecem no PostgreSQL.

O `.github/workflows/sonarcloud.yml` roda nos mesmos casos, mede a cobertura e envia a análise para o SonarCloud. Ele não barra o deploy.

Se o PR ficar com um X vermelho, abra *Details* para ver o erro.

## Deploy

Todo push na `main` dispara o `deploy.yml`. Ele também pode ser rodado na mão, pela aba *Actions*.

1. Roda o CI de novo.
2. Gera o build do front-end.
3. Avisa o Render para publicar o back-end, que aplica as migrations ao subir.
4. Espera o `/api/health` responder com o commit novo, por até 20 minutos.
5. Publica o front-end na Vercel.

Assim o site novo só vai ao ar depois da API nova. Se a API não responder a tempo, o deploy falha antes de publicar o front-end.

O Render e a Vercel não publicam nada sozinhos. Tudo passa pelo `deploy.yml`.

## Segredos

O deploy hook do Render e os dados da Vercel ficam nos Secrets do ambiente `producao` no GitHub. São o `RENDER_DEPLOY_HOOK_URL`, o `VERCEL_TOKEN`, o `VERCEL_ORG_ID` e o `VERCEL_PROJECT_ID`. O `sonarcloud.yml` usa o `SONAR_TOKEN`.

As variáveis do back-end em produção ficam no painel do Render, listadas no `render.yaml`.
