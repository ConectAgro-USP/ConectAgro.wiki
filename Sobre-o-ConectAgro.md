# Sobre o ConectAgro

## A ideia

Sozinho, um morador compra pouco e a entrega não compensa para o agricultor. O ConectAgro junta os pedidos do prédio inteiro numa compra coletiva, mais barata para quem compra e melhor para quem produz.

## Perfis

- **Agricultor** cadastra seus produtos, recebe as compras e marca se entregou.
- **Síndico** representa o prédio, vê os pedidos dos moradores somados e fecha as compras.
- **Morador**, chamado de `Buyer` no código, escolhe no catálogo o que quer comprar.

Todo mundo cria uma conta comum, com e-mail e senha ou com Google, e depois escolhe o seu perfil.

## Como uma compra acontece

1. O agricultor cadastra os produtos.
2. Os moradores registram interesse nos produtos que querem.
3. O síndico vê as quantidades somadas e fecha a compra com a data de entrega.
4. Cada agricultor entrega a sua parte e marca como **Entregue** ou **Cancelada**.
5. Depois da entrega, síndico e moradores podem avaliar o agricultor.

## Milestones

As funcionalidades estão divididas em cinco milestones no GitHub.

| Milestone | Assunto |
|---|---|
| `Autenticação e Login` | Conta, login e escolha do perfil |
| `Gestão de Produtos (Agricultor)` | Cadastro dos produtos |
| `Descoberta de Produtos (Comprador)` | Catálogo, busca e filtros |
| `Gestão do Prédio (Síndico)` | Pedidos do prédio e histórico de compras |
| `Compra e Comunicação (Comprador : Agricultor)` | Compras, vendas, avaliações e WhatsApp |

## User stories

Cada funcionalidade grande é uma **user story**, escrita do ponto de vista de quem usa. Por exemplo, *Como síndico, gostaria de ver as necessidades do meu prédio*. Todas têm a label **User Story**.

## Situação atual

Na branch `dev` já existem o login, as tabelas principais do banco, a validação de telefone e CNPJ, o cálculo de distância entre CEPs e o deploy automático. As telas de cada user story estão em construção. O andamento fica na aba [Milestones](https://github.com/ConectAgro-USP/ConectAgro/milestones).
