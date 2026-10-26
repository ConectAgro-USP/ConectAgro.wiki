# Testes do Back-end

Os testes usam **pytest** e ficam em `server/tests`, com pastas que seguem as camadas do código.

## Como rodar

```bash
cd server
pytest                              # todos
pytest tests/test_auth.py           # um arquivo
pytest -k cnpj                      # testes com cnpj no nome
```

O `make test`, na raiz, roda os testes do back-end e do front-end.

## Como funcionam

- Cada teste usa um banco **SQLite em memória** novo, então não precisa do Docker nem do `.env`.
- As fixtures são objetos prontos que o pytest entrega ao teste pelo nome do parâmetro. Elas ficam em `tests/conftest.py`. A `client` chama a API e a `session` acessa o banco.
- Os testes nunca chamam as APIs externas de verdade. Eles usam respostas falsas, com o `fake_client` ou com `create_autospec`.

```python
def test_register(client: TestClient):
    response = client.post("/api/auth/register", json=signup_payload)

    assert response.status_code == status.HTTP_201_CREATED
```

## Boas práticas

- Teste o caso que dá certo e os casos de erro.
- Um teste verifica uma coisa só, e o nome diz qual.
- Para regras de negócio, teste o service direto.

Os testes também rodam em todo PR, como explicado em [Deploy e CI](Deploy-e-CI).
