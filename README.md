# Demo Django — Programação Web (BCC481)

- **Nome completo:** Ciro Junio Teixeira de Oliveira
- **Curso:** Ciência da Computação — UFOP
- **Disciplina:** BCC481 — Programação Web

## Funcionalidades implementadas (Parte 4)

- Modelagem de relacionamento muitos-para-muitos (`ManyToManyField`) entre `Mensagem` e `Tag`.
- Registro de `Tag` no painel `/admin/` com filtro lateral e seleção dupla (`filter_horizontal`).
- Exibição dinâmica das tags (`#tag`) vinculadas a cada mensagem na página inicial.

## Como executar

    docker compose up --build

Acesse http://localhost:8000 (página inicial), http://localhost:8000/sobre/ ou http://localhost:8000/admin.

## Sistema em execução

![Listagem com Tags](docs/parte4-home.png)
![Admin com Seleção de Tags](docs/parte4-admin.png)
