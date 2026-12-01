# Testes do Front-end

Os testes usam **Vitest** e **Testing Library**. Cada teste fica ao lado da página ou do componente, como `Login.tsx` e `Login.test.tsx`. Uma página com muitos casos pode ter mais de um arquivo, como `Cart.test.tsx` e `CartSubmit.test.tsx`.

## Como rodar

```bash
cd web
npm test                  # todos
npm test -- Login         # arquivos com Login no nome
```

O CI e o `make test` medem a cobertura. Eles falham se os testes cobrirem menos de 75% das linhas.

## Como escrever

Teste como o usuário usa a tela. Procure o elemento pelo texto, interaja e confira o resultado. Confira também o que foi enviado para a API.

```tsx
it("signs in and goes back to the page asked", async () => {
  const api = fakeApi({
    "GET /api/profiles/me": [signedOut(), jsonResponse(anaAsBuyer("APROVADO"))],
    "POST /api/auth/login": jsonResponse({ message: "Login realizado com sucesso" }),
  });
  const { user } = renderApp("/login?proximo=%2Fperfil");

  await user.type(await screen.findByLabelText("E-mail"), "ana@example.com");
  await user.type(screen.getByLabelText("Senha"), "senha-forte");
  await user.click(screen.getByRole("button", { name: "Entrar" }));

  expect(await screen.findByRole("heading", { name: "Meu perfil" })).toBeInTheDocument();
  expect(api.to("POST /api/auth/login").map((sent) => sent.body)).toEqual([
    { email: "ana@example.com", password: "senha-forte" },
  ]);
});
```

- O `fakeApi`, de `src/test/fakeApi.ts`, faz o papel do back-end. Ele responde cada rota com o que o teste declarar. O `api.to` mostra o que chegou numa rota.
- O `renderApp` monta o site inteiro, com a sessão lida de `/api/profiles/me`. O `renderPage` monta uma página só, com um login falso.
- Um pedido sem resposta declarada faz o teste falhar, então nenhum erro de rede passa despercebido.
- Não teste detalhes internos, como o valor de um `useState`.
- Não teste estilo, como classes CSS e ícones. A aparência muda muito, então esses testes quebram à toa.

Os testes de mutação usam o **Stryker**, que funciona como o cosmic-ray do [back-end](Testes-do-Back‐end#como-escolher-os-casos).

Os testes também rodam em todo PR, como explicado em [Deploy e CI](Deploy-e-CI).
