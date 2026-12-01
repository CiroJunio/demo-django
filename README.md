# Demo Django — Programação Web (BCC481)

- **Nome completo:** Ciro Junio Teixeira de Oliveira
- **Curso:** Ciência da Computação — UFOP
- **Disciplina:** BCC481 — Programação Web

## Funcionalidades implementadas (Parte 3)

- Modelagem de relacionamento 1:N (`ForeignKey`) entre `Categoria` e `Mensagem`.
- Gerenciamento de categorias e filtro lateral por categoria no painel `/admin/`.
- Exibição dinâmica da categoria vinculada em cada mensagem na página inicial.

## Como executar

    docker compose up --build

Acesse http://localhost:8000 (página inicial), http://localhost:8000/sobre/ ou http://localhost:8000/admin.

## Sistema em execução

![Tela inicial em execução](docs/parte3-home.png)
![Painel administrativo em execução](docs/parte3-admin.png)
