# Front-end

O site do ConectAgro, em React com TypeScript, Vite e Tailwind CSS, fica em `web/`.

## Pastas

| Pasta | O que tem |
|---|---|
| `src/pages` | As páginas, como `Login` e `Catalog`, e as partes de cada uma em subpastas |
| `src/components` | Componentes reaproveitáveis, como o `ProtectedRoute` |
| `src/hooks` | Hooks que buscam e guardam os dados das telas, como o `useCart` |
| `src/api` | O `apiFetch`, em `client.ts`, e um arquivo para cada parte da API |
| `src/auth` | O controle de quem está logado |
| `src/test` | Ferramentas dos testes, como o `fakeApi` |
| `src/App.tsx` | As rotas do site |
| `src/restrictedPages.tsx` | As páginas que só alguns perfis abrem |

A página inicial, `/`, e a página de cada produto abrem sem login. A `/` mostra o catálogo, ou o início do agricultor. As outras páginas pedem login, e a maioria só abre para um perfil.

## Chamando o back-end

Use sempre o `apiFetch`. Ele adiciona o `/api`, envia o cookie de login e lança `ApiError` se a resposta der erro.

Cada parte da API tem o seu arquivo em `src/api`, com funções que usam o `apiFetch`. As páginas e os hooks chamam essas funções.

```ts
export function login(email: string, password: string): Promise<void> {
  return apiFetch("/auth/login", {
    method: "POST",
    body: JSON.stringify({ email, password }),
  });
}
```

## Login

O hook `useAuth` diz quem está logado e qual é o perfil dele. O `profileType` é `farmer`, `apartment` ou `buyer`, e o `loginWithGoogle` leva ao login com Google.

```tsx
const { user, profileType, loading, loginWithGoogle, logout } = useAuth();
```

Para exigir login numa página, coloque a rota dela dentro do `ProtectedRoute` no `App.tsx`. Quem não estiver logado vai para `/login`. Quem entrou e ainda não tem perfil vê a escolha de perfil. O morador que espera o síndico vê um aviso.

Se a página for de um perfil, coloque ela no `restrictedPages.tsx`, com os perfis em `profiles`. Essa lista cria a rota e o link no menu, então só quem pode abrir a página vê o link.

## Estilo

Usamos classes do Tailwind direto no componente. O único arquivo CSS é o `src/index.css`, que define a fonte do site, a Atkinson Hyperlegible.

Para botões, use os componentes de `components/Button.tsx`, como o `PrimaryButton`. Eles já têm o estilo do projeto. Os ícones vêm do **lucide-react**.

```tsx
<PrimaryButton>Entrar</PrimaryButton>
```

## Nova página

1. Crie o componente em `src/pages`.
2. Adicione a rota no `App.tsx` ou, se a página for de um perfil, no `restrictedPages.tsx`.
3. Escreva o teste ao lado, como em [Testes do Front-end](Testes-do-Front‐end).
