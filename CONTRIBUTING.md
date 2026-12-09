# Contribuindo com o `nph-client`

Obrigado pelo interesse em contribuir com o `nph-client`! Todas as alterações entram exclusivamente via **Fork e Pull Request** voltados para a branch `main`.

## Fluxo de contribuição (Fork & Pull Request)

1. Clique em **Fork** no topo do repositório `nphunisanta/nph-client`.
2. Clone o **seu fork** e configure o repositório oficial como `upstream`:

```bash
git clone [https://github.com/](https://github.com/)<seu-usuario>/nph-client.git
cd nph-client
git remote add upstream [https://github.com/nphunisanta/nph-client.git](https://github.com/nphunisanta/nph-client.git)
```

3. Crie um ambiente virtual e instale o pacote em modo editável com as dependências de desenvolvimento:

```bash
python -m venv .venv
source .venv/bin/activate  # No Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

4. Antes de começar, sincronize sua `main` com o repositório oficial e crie uma branch dedicada:

```bash
git checkout main
git pull upstream main
git checkout -b feat/minha-melhoria
```

5. Faça commits pequenos e descritivos (preferencialmente seguindo [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`).

6. Rode o linter, a verificação de formatação e os testes antes de abrir o PR:

```bash
ruff check src tests
ruff format --check src tests
pytest -v
```

*(Para corrigir formatação e problemas simples automaticamente, rode `ruff check --fix src tests && ruff format src tests`.)*

7. Envie a branch para o **seu fork** e abra um Pull Request contra `nphunisanta/nph-client` (`main`):

```bash
git push -u origin feat/minha-melhoria
```

## Boas práticas para aprovação rápida

- **Uma mudança por PR:** evite misturar correção de bug, refatoração e mudanças de estilo não relacionadas no mesmo PR.
- **Testes offline:** os testes unitários devem rodar sem chave de API nem acesso externo; use mocks para respostas HTTP da API.
- **Sem credenciais:** nunca inclua chaves (`apiKey`), tokens ou arquivos `.env` nos commits ou saídas de notebooks.
- **Issues primeiro:** para novas funcionalidades ou mudanças na interface pública, abra uma Issue antes para alinharmos a abordagem.