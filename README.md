# Guilherme Gomes

Estudo Engenharia de Software e busco minha primeira oportunidade em **desenvolvimento back-end**. Gosto de partir de problemas do dia a dia de uma loja para aprender a construir APIs, modelar dados e testar regras de negócio.

![Python](https://img.shields.io/badge/Python-285780?style=flat&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=flat&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-345777?style=flat&logo=postgresql&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-24516B?style=flat&logo=pytest&logoColor=white)

## [Controle de Estoque](https://github.com/guilherme-gomesdasilva/controle-de-estoque)

**Quais produtos precisam de reposição hoje?** Desenvolvi um sistema web para pequenas lojas e assistências técnicas que compara o saldo de cada produto com o estoque mínimo e mostra primeiro os itens esgotados.

- **No balcão**, a equipe pode usar um leitor de código de barras para registrar entradas e saídas.
- **Na conferência**, o histórico mostra quem registrou cada movimentação e quando, incluindo perdas e ajustes.
- **No fechamento do mês**, a loja pode exportar um relatório em Excel com o resumo por produto.

Na API, uso **FastAPI** e **SQLAlchemy**. Os testes com **pytest** rodam no GitHub Actions com SQLite e PostgreSQL.

[Ver código e instruções de instalação](https://github.com/guilherme-gomesdasilva/controle-de-estoque#readme) · [Consultar testes automatizados](https://github.com/guilherme-gomesdasilva/controle-de-estoque/actions/workflows/testes.yml)
