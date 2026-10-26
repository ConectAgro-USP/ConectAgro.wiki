# Deploy e CI

## Onde o projeto roda

```mermaid
flowchart LR
    U[Usuário] --> V[Vercel, site]
    V -->|/api| R[Render, API]
    R --> DB[(PostgreSQL)]
```

A Vercel serve o site e repassa as chamadas `/api` para a API no Render, como definido em `web/vercel.json`.

## CI

O CI é a conferência automática que o GitHub faz no código. O arquivo `.github/workflows/sonarcloud.yml` roda em todo PR para a `dev` ou a `main` e em todo push na `dev`. Ele roda o lint, os testes e o build, que gera a versão final do site, e envia a análise para o SonarCloud.

Se o PR ficar com um X vermelho, abra *Details* para ver o erro.

## Deploy

Todo push na `main` dispara o `deploy.yml`.

1. Roda o CI de novo.
2. Gera o build do front-end.
3. Avisa o Render para publicar o back-end, que aplica as migrations ao subir.
4. Publica o front-end na Vercel.

O GitHub não espera o Render terminar, então confira se `/api/health` responde depois de um deploy.

## Segredos

O token da Vercel e o deploy hook do Render ficam nos Secrets do ambiente `producao` no GitHub. As variáveis do back-end em produção ficam no painel do Render, listadas no `render.yaml`.
