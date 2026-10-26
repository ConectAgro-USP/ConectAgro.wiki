# Front-end

O site do ConectAgro, em React com TypeScript, Vite e Tailwind CSS, fica em `web/`.

## Pastas

| Pasta | O que tem |
|---|---|
| `src/pages` | As páginas, como `Login` e `Dashboard` |
| `src/components` | Componentes reaproveitáveis, como o `ProtectedRoute` |
| `src/auth` | O controle de quem está logado |
| `src/api/client.ts` | A função `apiFetch` |
| `src/App.tsx` | As rotas do site |

Por enquanto existem duas páginas, `/login` e `/`. A `/` exige login. As telas das user stories estão em construção.

## Chamando o back-end

Use sempre o `apiFetch`. Ele adiciona o `/api`, envia o cookie de login e lança `ApiError` se a resposta der erro.

```ts
const user = await apiFetch<User>("/auth/me");

await apiFetch("/auth/login", {
  method: "POST",
  body: JSON.stringify({ email, password }),
});
```

## Login

O hook `useAuth` diz quem está logado. O `login` dele leva ao login com Google.

```tsx
const { user, loading, login, logout } = useAuth();
```

Para exigir login numa página, coloque a rota dela dentro do `ProtectedRoute` no `App.tsx`, igual à rota `/`. Quem não estiver logado vai para `/login`.

## Estilo

Usamos classes do Tailwind direto no componente, sem arquivos CSS.

```tsx
<button className="rounded bg-slate-900 px-4 py-2 text-white">Entrar</button>
```

## Nova página

1. Crie o componente em `src/pages`.
2. Adicione a rota no `App.tsx`.
3. Escreva o teste ao lado, como em [Testes do Front-end](Testes-do-Front‐end).
