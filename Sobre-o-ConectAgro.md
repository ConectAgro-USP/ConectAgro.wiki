# Sobre o ConectAgro

## A ideia

Comprar direto do agricultor costuma sair mais barato e ajuda quem produz. O problema é que, sozinho, um morador compra pouco, e a entrega não compensa para o agricultor.

O ConectAgro resolve isso juntando os pedidos de um prédio inteiro. Os moradores registram o que querem, o síndico vê tudo somado e fecha uma compra coletiva com os agricultores.

## Quem usa a plataforma

Temos três perfis de usuário:

- **Agricultor**: cadastra os produtos que vende (com preço, quantidade e validade), recebe as compras e marca se entregou ou cancelou.
- **Síndico**: representa o prédio. Vê os interesses dos moradores somados, fecha as compras com os agricultores e acompanha o histórico do prédio.
- **Morador** (no código, chamado de *comprador* ou `Buyer`): navega pelo catálogo e diz quais produtos quer e em que quantidade.

Todo mundo cria uma conta comum (com e-mail e senha ou com Google) e depois escolhe o seu perfil.

## Como uma compra acontece

1. O agricultor cadastra seus produtos.
2. Os moradores olham o catálogo e registram interesse nos produtos que querem.
3. O síndico vê as necessidades do prédio, com as quantidades já somadas.
4. O síndico fecha a compra e informa a data prevista de entrega. A compra pode ter produtos de vários agricultores, e cada agricultor fica com a sua parte.
5. Cada agricultor entrega a sua parte e marca como **Entregue** (ou **Cancelada**).
6. Depois da entrega, síndico e moradores podem avaliar o agricultor.

Esse é o fluxo planejado nas user stories. Algumas partes ainda estão sendo construídas (veja [Em que pé estamos](#em-que-pé-estamos)).

## Milestones

Dividimos as funcionalidades em cinco áreas. Cada área é uma milestone no GitHub:

| Milestone | Do que trata |
|---|---|
| Autenticação e Login | Criar conta, entrar, escolher o perfil e editar os dados |
| Gestão de Produtos (Agricultor) | Cadastro e gestão dos produtos do agricultor |
| Descoberta de Produtos (Comprador) | Catálogo, pesquisa e filtros, como o filtro por distância |
| Gestão do Prédio (Síndico) | Necessidades do prédio e histórico de compras |
| Compra e Comunicação (Comprador : Agricultor) | Fechar compras, vendas, avaliações e contato por WhatsApp |

## User stories

Cada funcionalidade grande é escrita como uma **user story**: uma frase curta, do ponto de vista de quem usa, no formato *"Como [perfil], gostaria de [ação]"*.

Alguns exemplos do nosso projeto:

- Como usuário, gostaria de me identificar como agricultor, síndico ou morador.
- Como agricultor, gostaria de cadastrar e gerenciar meus produtos.
- Como síndico, gostaria de ver as necessidades do meu prédio.
- Como síndico, gostaria de fechar uma compra com um agricultor a partir das necessidades do prédio.

Você encontra todas elas filtrando as issues pela label **User Story**. Para saber como elas se dividem em tarefas, veja [Organização do Trabalho](Organização-do-Trabalho).

## Em que pé estamos

Na branch `dev`, a base do projeto já está pronta:

- login com Google;
- API de cadastro e login por e-mail e senha (a API é o programa que o site chama para buscar e salvar dados; veja [Back-end](Back-end));
- tabelas principais do banco;
- validação de telefone e de CNPJ;
- cálculo de distância entre CEPs (por enquanto só no código, ainda sem rota na API);
- deploy automático, ou seja, o sistema é publicado na internet sozinho (veja [Deploy e CI](Deploy-e-CI)).

Parte disso ainda não chegou em produção, que é a branch `main`. As telas e as rotas de cada user story estão sendo construídas agora. Para ver o andamento, o melhor lugar é a aba de [Milestones](https://github.com/ConectAgro-USP/ConectAgro/milestones).
