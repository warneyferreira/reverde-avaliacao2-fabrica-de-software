# ReVerde — Avaliação 2

Entrega da **Avaliação 2** de Fábrica de Software I: manual do usuário, apresentação da solução e documentação técnica do MVP ReVerde.

> **ReVerde** é uma plataforma web responsiva que conecta resíduos orgânicos de feiras, mercados e CEASA de Teresina a produtores agrícolas urbanos e periurbanos.

## Entregáveis

| # | Entregável | Documento |
|---|---|---|
| 3 | **Manual do Usuário Simplificado** — guia básico de uso do sistema | [`docs/manual-do-usuario.md`](docs/manual-do-usuario.md) |
| 4 | **Apresentação da Solução** — demonstração do MVP e processo de desenvolvimento | [`docs/apresentacao-da-solucao.md`](docs/apresentacao-da-solucao.md) |
| 5 | **Documentação Técnica** — arquitetura, tecnologias e decisões de design | [`docs/documentacao-tecnica.md`](docs/documentacao-tecnica.md) |

## O MVP em uma frase

O gerador publica a sobra com tipo, peso, ponto e prazo; o receptor encontra no mapa, solicita a retirada e combina o horário; após a coleta, as duas partes confirmam o peso real, que alimenta o painel de impacto.

```mermaid
flowchart LR
  A[Gerador publica oferta] --> B[Receptor vê no mapa]
  B --> C[Solicita coleta]
  C --> D[Gerador aceita]
  D --> E[Retirada]
  E --> F[Confirmação do peso real]
  F --> G[Indicadores atualizados]
```

## Repositórios

| Repositório | Conteúdo |
|---|---|
| [reverde-backend](https://github.com/warneyferreira/reverde-backend) | API Django + DRF + PostGIS, Django Admin, testes e CI |
| [reverde-frontend](https://github.com/warneyferreira/reverde-frontend) | SPA React + Vite, mapa Leaflet, testes e CI |
| `reverde-avaliacao2-fabrica-de-software` (este) | Manual, apresentação e documentação técnica |

## Como executar localmente

Pré-requisito: Docker com Compose.

```bash
# Terminal 1 — banco + API
cd backend
cp .env.example .env
docker compose up -d --build

# Terminal 2 — SPA
cd frontend
cp .env.example .env
docker compose up -d --build
```

| Recurso | URL |
|---|---|
| Aplicação | http://localhost:5173 |
| API | http://localhost:8000/api/ |
| Swagger | http://localhost:8000/api/docs/ |
| Django Admin | http://localhost:8000/admin/ |

Contas de administrador são criadas com `docker compose exec backend python manage.py createsuperuser`.

## Equipe

| Integrante | Papel |
|---|---|
| Warney Rego | Product Owner |
| Ana Vitória | Scrum Master |
| Matheus Jucá | Desenvolvimento |
| Sávio | Desenvolvimento |

**Disciplina:** Estágio Curricular Supervisionado — Fábrica de Software I · iCEV
**Entrega:** 04/12/2026
