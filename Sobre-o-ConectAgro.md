# Sobre o ConectAgro

O site está no ar em [conectagro-usp.vercel.app](https://conectagro-usp.vercel.app).

## A ideia

Muitos agricultores familiares não têm para quem vender, e parte da produção se perde. Isso pesa mais para os pequenos e pouco conhecidos. Boa parte deles nem está no Cadastro Nacional da Agricultura Familiar, o CAF.

Sozinho, um morador compra pouco e a entrega não compensa para o agricultor. O ConectAgro junta os pedidos do prédio inteiro numa compra coletiva, mais barata para quem compra e melhor para quem produz.

## Para quem

O produto partiu de duas **personas**, pessoas fictícias que representam quem vai usar o site.

- **Osvaldo** é agricultor, tem 62 anos e é de Rio Grande da Serra. Ele produz de forma artesanal, tem pouca prática com sites e quer vender sem telas complicadas.
- **Cíntia** é professora e prefere alimentos frescos e orgânicos. Ela quer ver os produtores perto dela e combinar as compras com os vizinhos.

Depois surgiu o **síndico**, que junta os pedidos do prédio e compra em nome dos moradores.

## Perfis

- **Agricultor** cadastra seus produtos, recebe as compras e marca se entregou.
- **Síndico** cadastra o prédio pelo CNPJ, aprova os moradores, vê os pedidos deles somados e fecha as compras.
- **Morador**, chamado de `Buyer` no código, pede para entrar num prédio e escolhe no catálogo o que quer comprar.
- **Visitante** é quem ainda não entrou na conta. Ele já vê o catálogo e a página de cada produto.

Todo mundo cria uma conta comum, com e-mail e senha ou com Google, e depois escolhe o seu perfil. O morador só usa o site depois que o síndico aprova a entrada dele no prédio.

## Como uma compra acontece

1. O agricultor cadastra os produtos.
2. Os moradores registram interesse nos produtos que querem.
3. O síndico vê as quantidades somadas, monta o carrinho e fecha a compra com a data de entrega.
4. Cada agricultor entrega a sua parte e marca como **Entregue** ou **Cancelada**.
5. Depois da entrega, síndico e moradores podem avaliar o agricultor.

## Busca e contato

O síndico e o morador acham agricultores perto do prédio, num raio de 5, 10 ou 15 km. A distância é em linha reta e aproximada.

As dúvidas sobre um produto vão pelo WhatsApp. O morador fala com o síndico, e o síndico fala com o agricultor. Um chat dentro do site ficou para uma próxima versão.

## Nomes no código

| No dia a dia | No código |
|---|---|
| Agricultor | `Farmer` |
| Prédio e síndico | `Apartment` |
| Morador | `Buyer` |
| Interesse | `Interest` |
| Compra do prédio | `Purchase` |
| Parte de cada agricultor numa compra | `PurchasePart` |

## O projeto

O ConectAgro nasceu como projeto da disciplina MAC0332, Engenharia de Software, do IME-USP. O professor é o Pedro Henrique Dias Valle, e o time tem cinco pessoas.

- João Viktor Souza Almeida
- João Pedro Calenzani Marinho
- Lucas Daniel da Costa Rabaquim
- Pedro Ribeiro Santana
- Matheus Silveira Feitosa

O trabalho foi entregue em quatro relatórios, um por etapa.

| Entrega | Assunto |
|---|---|
| 1 | Problema, personas e plano do projeto |
| 2 | Requisitos e protótipos das telas |
| 3 | Implementação e testes |
| 4 | Relatório final |
