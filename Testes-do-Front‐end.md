# Testes do Front-end

Os testes usam **Vitest** e **Testing Library**. Cada teste fica ao lado do componente, como `Login.tsx` e `Login.test.tsx`.

## Como rodar

```bash
cd web
npm test
```

## Como escrever

Teste como o usuário usa a tela. Procure o elemento pelo texto, interaja e confira o resultado.

```tsx
it("calls login when the Google button is clicked", async () => {
  const { login } = renderLogin();

  await userEvent.click(screen.getByRole("button", { name: "Continuar com Google" }));

  expect(login).toHaveBeenCalledOnce();
});
```

- O `renderLogin` monta a página com um login falso e um `MemoryRouter`, então o teste não precisa do back-end.
- O `vi.fn()` cria uma função falsa para conferir se ela foi chamada.
- Não teste detalhes internos, como o valor de um `useState`.

Os testes também rodam em todo PR, como explicado em [Deploy e CI](Deploy-e-CI).
