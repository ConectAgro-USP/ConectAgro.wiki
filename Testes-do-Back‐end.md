# Testes do Back-end

Os testes usam **pytest** e ficam em `server/tests`, divididos em três pastas.

| Pasta | O que tem |
|---|---|
| `journeys` | As jornadas, cada uma com uma funcionalidade inteira do ponto de vista de quem usa |
| `extras` | Casos que nenhuma rota consegue criar, como duas compras ao mesmo tempo |
| `infra` | Migrations, configuração e o build do site |

A pasta `support` guarda o que os testes dividem, como usuários prontos e as APIs externas falsas.

## Como rodar

```bash
cd server
pytest                                         # todos
pytest tests/journeys/test_account_access.py   # um arquivo
pytest -k cnpj                                 # testes com cnpj no nome
```

O `make test`, na raiz, roda os testes do back-end e do front-end e mede a cobertura. Se a cobertura ficar abaixo de 75%, ele falha.

## Como funcionam

- Os testes usam um banco **SQLite** próprio, então não precisam do Docker nem do `.env`.
- As fixtures são objetos prontos que o pytest entrega ao teste pelo nome do parâmetro.
- Em `extras` e `infra`, cada teste ganha um banco novo. A fixture `client` chama a API e a `session` acessa o banco. As duas ficam em `tests/support/isolation.py`.
- Os testes nunca chamam as APIs externas de verdade. A BrasilAPI e a CNPJá falsas ficam em `tests/support/fakes.py`.
- Os limites de tentativas e as consultas guardadas zeram antes de cada jornada. Em `extras` e `infra`, eles zeram antes de cada teste.

## Jornadas

Cada arquivo de `journeys` segue uma funcionalidade do começo ao fim, na ordem de uso. Os testes de um arquivo dividem o mesmo banco, então cada teste continua de onde o anterior parou.

A fixture `world`, de `tests/journeys/conftest.py`, cria o banco do arquivo e os visitantes que chamam a API. No exemplo, `phone` é um visitante criado com `world.visitor()`. A jornada confere a resposta e também o que ficou gravado no banco.

```python
def test_sign_up_creates_the_account(world, phone):
    body = {"name": "Ana Lima", "email": EMAIL, "password": PASSWORD}

    response = phone.post("/api/auth/register", json=body)

    assert response.status_code == 201
    with world.session() as db:
        user = db.exec(select(User)).one()
        assert user.email == "ana.lima@example.com"
```

## Como escolher os casos

Cada caso nasce de uma técnica.

| Técnica | Exemplo |
|---|---|
| Classes de equivalência | Um caso para o CPF válido e um para cada tipo de CPF inválido |
| Valor limite | Senhas de 7, 8, 128 e 129 caracteres |
| Causa e efeito | Produto vencido, sem estoque ou pausado não pode ser vendido |
| Critérios estruturais | Um caso para um desvio do código que as jornadas não cobrem |
| Baseada em erros | Um caso para um defeito que já aconteceu |

Para achar o que os testes deixam passar, usamos testes de mutação com o **cosmic-ray**. Ele muda um pedaço do código, como um `==` por um `>=`, e confere se algum teste falha. Se nenhum falhar, falta um caso. O cosmic-ray não roda no CI.
