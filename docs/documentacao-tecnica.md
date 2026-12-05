# Documentação Técnica — ReVerde

**Versão 1.0 · 04/12/2026**

Documento da arquitetura **implementada** no MVP, das tecnologias utilizadas e das decisões de design que sustentam o funcionamento do sistema. Complementa — e, quando diverge, prevalece sobre — o documento de stack da Avaliação 1.

---

## 1. Visão geral

O ReVerde é uma aplicação web responsiva para intermediar a doação de resíduos orgânicos de feiras, mercados públicos e CEASA de Teresina a produtores agrícolas urbanos e periurbanos.

O MVP entrega o ciclo completo:

1. cadastro e autenticação por perfil;
2. cadastro do ponto de geração no mapa;
3. publicação, edição e cancelamento de ofertas;
4. busca de ofertas abertas no mapa e em lista, com filtros de tipo e distância;
5. solicitação de coleta com data e horário;
6. aceite ou recusa pelo gerador;
7. confirmação da retirada com peso real;
8. painel de indicadores;
9. moderação de usuários e dados pelo Django Admin;
10. expiração de ofertas vencidas.

**Fora do escopo do MVP:** logística de transporte, pagamentos, aplicativo nativo, integração com sistemas da prefeitura, rastreamento em tempo real, avaliação da coleta (US15) e ofertas recorrentes (US16).

---

## 2. Arquitetura implementada

### 2.1 Estilo arquitetural

Cliente-servidor em **três camadas**, com backend organizado em **apps Django por domínio**:

```mermaid
flowchart TB
  subgraph Cliente
    SPA[SPA React 18<br/>Vite · React Router · Axios]
    MAP[Leaflet + OpenStreetMap]
    SPA --- MAP
  end

  subgraph Servidor
    API[API REST<br/>Django 5 + DRF]
    AUTH[Autenticação JWT<br/>simplejwt]
    DOM[Apps de domínio<br/>contas · pontos · ofertas<br/>coletas · indicadores · notificacoes]
    ADMIN[Django Admin]
    SWAGGER[OpenAPI / Swagger<br/>drf-spectacular]
    API --- AUTH
    API --- DOM
    API --- ADMIN
    API --- SWAGGER
  end

  subgraph Dados
    DB[(PostgreSQL 16 + PostGIS)]
  end

  EMAIL[E-mail transacional<br/>console em dev · Resend em produção]

  SPA -->|HTTPS + JSON + Bearer token| API
  DOM -->|ORM / SQL espacial| DB
  DOM --> EMAIL
```

### 2.2 Camadas e responsabilidades

| Camada | Responsabilidade | Não faz |
|---|---|---|
| **Frontend (SPA)** | Telas, navegação, validação de formulário, mapa, renovação de sessão, feedback ao usuário | Não decide regra de negócio crítica; não acessa o banco |
| **Backend (API REST)** | Autenticação, autorização por perfil, validação de regras, transações, busca geoespacial, agregações, e-mails | Não renderiza HTML da aplicação (exceto Django Admin) |
| **Banco (PostgreSQL + PostGIS)** | Persistência relacional, integridade, consultas de distância, índice espacial | Não contém regra de negócio |
| **Infra local** | Docker Compose com banco, API e SPA em contêineres separados | — |

### 2.3 Implantação local

```mermaid
flowchart LR
  B[Navegador<br/>localhost:5173] -->|proxy /api| F[reverde-frontend<br/>Node + Vite]
  B -->|HTTP + JWT| K[reverde-backend<br/>Django runserver :8000]
  K -->|db:5432 rede interna| D[(reverde-db<br/>PostGIS 16-3.4)]
  D --- V[(volume db_data)]
```

Cada repositório tem seu próprio `docker-compose.yml`:

- `reverde-backend`: `db` (PostGIS) + `backend` (Django), com migração automática na subida;
- `reverde-frontend`: `frontend` (Vite dev server), com proxy de `/api`, `/admin` e `/static` para `host.docker.internal:8000`.

O proxy do Vite mantém a API na **mesma origem** do ponto de vista do navegador. Isso elimina CORS no desenvolvimento e permite acessar o sistema pelo celular na rede local usando apenas a porta 5173.

---

## 3. Tecnologias utilizadas

### 3.1 Backend

| Tecnologia | Versão / faixa | Uso |
|---|---|---|
| Python | 3.12 | Linguagem |
| Django | `>=5.0,<5.1` | Framework web, ORM, Admin |
| Django REST Framework | `>=3.15,<3.17` | API REST |
| djangorestframework-simplejwt | `>=5.3,<6` | Autenticação JWT |
| djangorestframework-gis | `>=1.1,<2` | Serialização de campos geoespaciais |
| GeoDjango | embutido no Django | `PointField`, `Distance`, `D` |
| drf-spectacular | `>=0.27,<0.29` | OpenAPI/Swagger |
| django-cors-headers | `>=4.3,<5` | CORS |
| dj-database-url | `>=2.1,<4` | Configuração do banco por URL |
| psycopg | `>=3.1,<4` | Driver PostgreSQL |
| gunicorn | `>=22,<24` | Servidor WSGI em produção |
| whitenoise | `>=6.6,<7` | Estáticos do Admin |
| pytest / pytest-django / pytest-cov | ver `requirements.txt` | Testes e cobertura |
| Ruff | `>=0.6,<1` | Lint e formatação (PEP 8) |

O GeoDjango exige **GDAL** e **GEOS** no sistema; por isso o backend é executado em contêiner Docker (`python:3.12-slim` + `gdal-bin` + `libgeos-dev`).

### 3.2 Frontend

| Tecnologia | Versão / faixa | Uso |
|---|---|---|
| React | 18.3 | Interface |
| Vite | 5.4 | Build e dev server |
| React Router | 6.30 | Rotas por perfil |
| Axios | 1.7 | Cliente HTTP e interceptors |
| Leaflet / react-leaflet | 1.9 / 4.2 | Mapa e marcadores |
| OpenStreetMap | tiles públicos | Base cartográfica, sem chave de API |
| Motion | 14.14 | Transições de tela e feedback |
| Vitest + Testing Library | 2.1 / 16.1 | Testes |
| ESLint | 8.57 | Lint |

### 3.3 Banco e serviços

| Item | Escolha |
|---|---|
| Banco local | `postgis/postgis:16-3.4` |
| Banco de produção (previsto) | Supabase (PostgreSQL + PostGIS, Session pooler) |
| E-mail local | `django.core.mail.backends.console.EmailBackend` (impresso no log) |
| E-mail de produção (previsto) | Resend via API HTTP |
| CI | GitHub Actions (lint, testes, build) |
| Hospedagem prevista | Vercel (frontend) + Render (backend) |

---

## 4. Organização dos repositórios

```text
reverde-backend/
├── config/                 # settings, URLs, WSGI/ASGI, health check
├── contas/                 # usuário customizado, registro, JWT, perfis, Admin
├── pontos/                 # ponto de geração com PointField
├── ofertas/                # CRUD, busca geoespacial, expiração
├── coletas/                # solicitação, aceite, recusa, confirmação
├── indicadores/            # agregações do painel
├── notificacoes/           # e-mails transacionais
├── .github/workflows/      # ci.yml, expirar-ofertas.yml
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── manage.py

reverde-frontend/
├── src/
│   ├── api/                # Axios, renovação de token, serviços
│   ├── auth/               # AuthProvider, rotas protegidas
│   ├── components/         # AppShell, TabBar, mapa, sheets, UI
│   ├── pages/
│   │   ├── auth/           # Login, Register
│   │   ├── gerador/        # Ofertas, NovaOferta, Pedidos, Ponto
│   │   └── receptor/       # Mapa, Lista, Oferta, Coletas
│   ├── routes/             # AppRoutes, transições
│   └── utils/              # constantes, formatação, validação
├── .github/workflows/      # ci.yml
├── Dockerfile
├── docker-compose.yml
└── vite.config.js
```

**Decisão:** dois repositórios independentes, com contrato de API documentado em `STACK.md` (seção 6.4). O contrato é a fronteira compartilhada; mudanças nele são feitas primeiro na documentação.

---

## 5. Modelo de dados

### 5.1 Diagrama entidade-relacionamento

```mermaid
erDiagram
  USUARIO ||--o| PONTO_GERACAO : possui
  USUARIO ||--o{ SOLICITACAO_COLETA : faz
  PONTO_GERACAO ||--o{ OFERTA : publica
  OFERTA ||--o{ SOLICITACAO_COLETA : recebe
  SOLICITACAO_COLETA ||--o| COLETA : gera

  USUARIO {
    bigint id PK
    string nome
    string email UK
    string telefone
    string senha_hash
    enum perfil
    bool validado
    bool is_active
  }
  PONTO_GERACAO {
    bigint id PK
    bigint usuario_id FK
    string nome
    enum tipo
    string endereco
    point localizacao
  }
  OFERTA {
    bigint id PK
    bigint ponto_id FK
    enum tipo_residuo
    decimal peso_estimado_kg
    text descricao
    datetime disponivel_ate
    bool declaracao_separacao
    enum status
  }
  SOLICITACAO_COLETA {
    bigint id PK
    bigint oferta_id FK
    bigint receptor_id FK
    datetime data_retirada
    text observacao
    enum status
  }
  COLETA {
    bigint id PK
    bigint solicitacao_id FK,UK
    decimal peso_real_kg
    datetime confirmada_em
  }
```

### 5.2 Entidades e campos

**Usuario** (`contas.Usuario`): usuário customizado com `email` como `USERNAME_FIELD`, `nome`, `telefone`, `perfil` (`GERADOR`, `RECEPTOR`, `ADMIN`), `validado`, `is_active`, `is_staff`, `is_superuser`, `date_joined`. Senha via `PBKDF2` do Django. O manager normaliza o e-mail para minúsculas.

**PontoGeracao** (`pontos`): relação **um para um** com o gerador (`OneToOneField`), `nome`, `tipo` (`FEIRA`, `MERCADO`, `CEASA`, `OUTRO`), `endereco`, `localizacao` (`PointField(srid=4326)`). O índice espacial GiST é criado pelo PostGIS a partir do `PointField`.

**Oferta** (`ofertas`): `ponto`, `tipo_residuo` (`FRUTAS`, `VERDURAS_LEGUMES`, `CASCAS_FOLHAS`, `PODA`, `OUTROS`), `peso_estimado_kg` (0,01 a 2.000), `descricao`, `disponivel_ate`, `declaracao_separacao`, `status` (`ABERTA`, `RESERVADA`, `CONCLUIDA`, `EXPIRADA`, `CANCELADA`), datas de criação/atualização. Índice composto em `(status, disponivel_ate)`.

**SolicitacaoColeta** (`coletas`): `oferta`, `receptor`, `data_retirada`, `observacao`, `status` (`PENDENTE`, `ACEITA`, `RECUSADA`, `CANCELADA`), datas. Índices em `status` e `(oferta, status)`.

**Coleta** (`coletas`): `OneToOneField` para a solicitação, `peso_real_kg`, `confirmada_em`. A restrição de unicidade impede duas confirmações para a mesma solicitação.

### 5.3 Máquina de estados

**Oferta:**

```mermaid
stateDiagram-v2
  [*] --> ABERTA
  ABERTA --> RESERVADA: aceite de uma solicitação
  ABERTA --> EXPIRADA: prazo vencido
  ABERTA --> CANCELADA: cancelamento pelo gerador
  RESERVADA --> CONCLUIDA: coleta confirmada
  CONCLUIDA --> [*]
  EXPIRADA --> [*]
  CANCELADA --> [*]
```

**Solicitação:**

```mermaid
stateDiagram-v2
  [*] --> PENDENTE
  PENDENTE --> ACEITA: gerador aceita
  PENDENTE --> RECUSADA: gerador recusa ou outra é aceita
  ACEITA --> [*]: confirmação gera a Coleta
  RECUSADA --> [*]
```

Regras associadas:

- só ofertas `ABERTA` podem ser editadas ou canceladas;
- só solicitações `PENDENTE` podem ser aceitas ou recusadas;
- só solicitações `ACEITA` podem ser confirmadas;
- ao aceitar uma solicitação, as demais pendentes da oferta são recusadas e a oferta vira `RESERVADA`;
- a confirmação cria a `Coleta` e muda a oferta para `CONCLUIDA`.

---

## 6. API REST

### 6.1 Convenções

- Base: `/api/`.
- JSON em `snake_case`; datas ISO 8601 com fuso (`America/Fortaleza`).
- Decimais como número (`COERCE_DECIMAL_TO_STRING = False`).
- Autenticação: `Authorization: Bearer <access>`.
- Erros no padrão DRF: `{"campo": ["mensagem"]}` (400) ou `{"detail": "mensagem"}` (401/403/404).
- Sem paginação no MVP.
- Documentação interativa em `/api/docs/`; schema em `/api/schema/`.

### 6.2 Endpoints implementados

| Método | Rota | Perfil | Descrição |
|---|---|---|---|
| POST | `/api/auth/register/` | público | Cadastro de gerador ou receptor |
| POST | `/api/auth/token/` | público | Login por e-mail e senha; retorna access e refresh |
| POST | `/api/auth/token/refresh/` | público | Renova o access token |
| GET | `/api/auth/me/` | autenticado | Dados do usuário autenticado |
| GET | `/api/pontos/` | gerador | Ponto do gerador autenticado |
| POST | `/api/pontos/` | gerador | Cadastra o ponto (um por gerador) |
| GET | `/api/ofertas/` | autenticado | Ofertas abertas e não vencidas; `?tipo=&raio_km=&lat=&lng=`; `?minhas=true` para o gerador |
| POST | `/api/ofertas/` | gerador | Publica oferta no ponto do gerador |
| GET | `/api/ofertas/{id}/` | autenticado | Detalhe conforme permissão |
| PATCH | `/api/ofertas/{id}/` | gerador dono | Edita oferta `ABERTA` |
| DELETE | `/api/ofertas/{id}/` | gerador dono | Cancela oferta (`CANCELADA`) |
| POST | `/api/ofertas/{id}/solicitacoes/` | receptor | Solicita coleta |
| GET | `/api/solicitacoes/` | autenticado | Solicitações do usuário; `?status=` |
| POST | `/api/solicitacoes/{id}/aceitar/` | gerador dono | Aceita e recusa as demais |
| POST | `/api/solicitacoes/{id}/recusar/` | gerador dono | Recusa solicitação pendente |
| POST | `/api/solicitacoes/{id}/confirmar/` | gerador ou receptor | Confirma a coleta com peso real |
| GET | `/api/indicadores/` | autenticado | Painel; `?inicio=&fim=` (YYYY-MM-DD) |
| POST | `/api/ofertas/expirar/` | token de cron | Expira ofertas vencidas |
| GET | `/api/health/` | público | Health check |
| GET | `/api/docs/` | público | Swagger |

### 6.3 Exemplos de representação

```json
// Oferta
{
  "id": 7,
  "ponto": {
    "id": 1,
    "nome": "Feira do Dirceu – Box 12",
    "tipo": "FEIRA",
    "endereco": "Av. Noé Mendes, Dirceu Arcoverde",
    "latitude": -5.0925,
    "longitude": -42.803
  },
  "tipo_residuo": "FRUTAS",
  "peso_estimado_kg": 40.0,
  "descricao": "Mamão e banana maduros, em caixas.",
  "disponivel_ate": "2026-12-06T22:46:00-03:00",
  "declaracao_separacao": true,
  "status": "ABERTA",
  "distancia_km": 0.4
}
```

```json
// Solicitação (visão do receptor, após o aceite)
{
  "id": 2,
  "oferta": { "...": "Oferta" },
  "receptor": { "id": 11, "nome": "Ana Horticultura" },
  "data_retirada": "2026-12-05T02:46:00-03:00",
  "observacao": "Levo caixas reutilizáveis.",
  "status": "ACEITA",
  "contato_gerador": { "nome": "Maria da Feira", "telefone": "(86) 98888-1010" },
  "coleta": null
}
```

### 6.4 Indicadores

`GET /api/indicadores/?inicio=&fim=` retorna:

```json
{
  "total_kg": 237.0,
  "total_coletas": 3,
  "total_pontos": 2,
  "kg_por_semana": [
    { "semana": "2026-11-30", "kg": 237.0 },
    { "semana": "2026-12-07", "kg": 0.0 }
  ],
  "ranking_pontos": [
    { "ponto_id": 1, "nome": "Feira do Dirceu – Box 12", "kg": 161.0 }
  ]
}
```

- `inicio` e `fim` são inclusivos; sem parâmetros, o período é o mês corrente.
- O cálculo usa `America/Fortaleza` e considera apenas `Coleta` (peso real), nunca o peso estimado.
- Semanas sem coleta aparecem com `kg: 0`; o ranking tem no máximo 10 pontos.

---

## 7. Permissões e regras de negócio

### 7.1 Matriz de permissões

| Ação | Gerador | Receptor | Admin |
|---|---|---|---|
| Cadastrar ponto | ✅ (um) | ❌ | ❌ |
| Publicar oferta | ✅ (no próprio ponto) | ❌ | ❌ |
| Ver ofertas abertas | ✅ | ✅ | ✅ |
| Ver/editar suas ofertas | ✅ | ❌ | ✅ |
| Solicitar coleta | ❌ | ✅ | ❌ |
| Aceitar/recusar solicitação | ✅ (ofertas próprias) | ❌ | ❌ |
| Confirmar coleta | ✅ (ofertas próprias) | ✅ (solicitações próprias) | ❌ |
| Ver indicadores | ✅ | ✅ | ✅ |
| Moderar usuários | ❌ | ❌ | ✅ (Admin) |

### 7.2 Regras implementadas

- **RN01/RN02:** permissões `IsGerador` e `IsReceptor` nas views; o cadastro não permite `ADMIN`.
- **RN03:** uma oferta pode receber várias solicitações, mas somente uma é aceita. O aceite roda em transação com `select_for_update` na solicitação e na oferta; as demais pendentes são recusadas.
- **RN04:** `declaracao_separacao` deve ser `true` na criação e não pode ser desfeita na edição.
- **RN05:** indicadores somam apenas `Coleta.peso_real_kg`.
- **RF08:** filtro por tipo e raio; `lat`/`lng` validados, distância calculada no banco e resultado ordenado pelo mais próximo.
- **RF10:** apenas o gerador dono da oferta aceita ou recusa; a oferta precisa estar `ABERTA` e dentro do prazo.
- **RF11:** confirmação exclusiva para solicitação `ACEITA`, com `Coleta` única; a oferta vira `CONCLUIDA`.
- **RF14:** Django Admin com ações de validar, bloquear e desbloquear usuários; `is_active=False` impede o login.
- **RF15:** comando `expirar_ofertas` + endpoint protegido por `X-Cron-Token`; a listagem já filtra `disponivel_ate > now()`.

---

## 8. Decisões de design

### 8.1 SPA separada da API

**Contexto:** equipe pequena, prazo curto, necessidade de uso no celular.
**Decisão:** React + Vite consumindo uma API Django/DRF.
**Consequência:** frontend e backend evoluem e são testados separadamente; a API pode atender outros clientes no futuro. O custo é manter dois deploys e um contrato explícito.

### 8.2 JWT com access curto e refresh de 7 dias

**Decisão:** `simplejwt`, access de 60 minutos, refresh de 7 dias.
**Consequência:** a SPA não mantém sessão no servidor; o interceptor do Axios anexa o token e renova em caso de 401. A renovação é **single-flight** (`refreshPromise`), evitando várias chamadas simultâneas ao endpoint de refresh. Em caso de falha, os tokens são limpos e o usuário volta ao login.

### 8.3 GeoDjango/PostGIS em vez de cálculo em Python

**Decisão:** `PointField(srid=4326)` e anotação `Distance` sobre `ponto__localizacao`, com filtro por `D(km=...)`.
**Consequência:** a distância é calculada pelo banco, com índice espacial GiST disponível, e a resposta já inclui `distancia_km`. Evita carregar todas as ofertas para calcular distância na aplicação.

### 8.4 Um ponto de geração por gerador

**Decisão:** `OneToOneField` e validação explícita no cadastro.
**Consequência:** simplifica o fluxo e o modelo no MVP; um feirante com mais de uma banca precisa de uma conta por ponto ou de uma evolução futura do modelo. A troca de local é feita pelo administrador.

### 8.5 Oferta como máquina de estados

**Decisão:** status explícito (`ABERTA`, `RESERVADA`, `CONCLUIDA`, `EXPIRADA`, `CANCELADA`) em vez de inferir situação por datas e solicitações.
**Consequência:** o mapa mostra apenas `ABERTA`; a edição/cancelamento só ocorre em `ABERTA`; o aceite reserva; a confirmação conclui. O estado é auditável e simples de consultar.

### 8.6 Expiração em duas frentes

**Contexto:** cron job do Render é pago.
**Decisão:** (1) toda listagem de ofertas abertas filtra `disponivel_ate > now()`; (2) um endpoint protegido marca as vencidas como `EXPIRADA`, chamado por workflow agendado do GitHub Actions; (3) há também o comando `python manage.py expirar_ofertas` para execução manual.
**Consequência:** o mapa nunca exibe oferta vencida, mesmo que o job atrase; o status é corrigido periodicamente. O token é comparado em tempo constante (`constant_time_compare`).

### 8.7 Transações e bloqueio no fluxo de coleta

**Decisão:** solicitar, aceitar, recusar e confirmar usam `transaction.atomic()`; aceite e confirmação usam `select_for_update()`.
**Consequência:** evita duas aceitações ou duas confirmações concorrentes para a mesma oferta/solicitação. A recusa automática das demais solicitações acontece na mesma transação.

### 8.8 LGPD no serializer de solicitação

**Decisão:** `contato_gerador` é `null` por padrão e só é preenchido quando o solicitante é o receptor daquela solicitação e o status é `ACEITA`.
**Consequência:** o telefone não vaza na listagem do gerador, em solicitações pendentes ou para terceiros. A regra fica na API, não apenas na interface.

### 8.9 E-mail desacoplado do fluxo principal

**Decisão:** `send_mail` com `fail_silently=True`, backend de console no desenvolvimento e Resend na produção.
**Consequência:** falha de e-mail não desfaz a solicitação ou o aceite. No ambiente local, as mensagens aparecem no log do backend, o que facilita a demonstração sem serviço externo.

### 8.10 Django Admin como backoffice

**Decisão:** usar o Admin para validação/bloqueio de usuários e consulta de ofertas, solicitações e coletas.
**Consequência:** RF14 e a moderação entram sem telas próprias, reduzindo o escopo do frontend. O Admin é uma área separada, com autenticação de staff.

### 8.11 Frontend mobile-first com navegação nativa

**Decisão:** layout a partir de 360 px, barra inferior de cinco abas por perfil, transições com Motion, botões grandes, feedback tátil quando disponível e formulários em etapas curtas.
**Consequência:** o uso durante o expediente fica próximo de um aplicativo, sem instalação. O gerador tem a ação central **Doar**; o receptor tem **Mapa** e **Lista**; o gestor acessa o Admin.

### 8.12 Proxy same-origin no desenvolvimento

**Decisão:** o Vite encaminha `/api`, `/admin` e `/static` para o backend; a SPA usa caminhos relativos.
**Consequência:** não é preciso configurar CORS nem IP fixo para testar no celular; o mesmo código funciona com `VITE_API_URL` em produção.

### 8.13 Sem paginação no MVP

**Decisão:** listagens retornam todos os registros (ofertas abertas, solicitações do usuário, indicadores).
**Consequência:** simplicidade e menos chamadas. Com o crescimento da base, a paginação e a busca textual são a primeira otimização prevista.

---

## 9. Segurança

| Controle | Implementação |
|---|---|
| Senhas | Hash PBKDF2 (padrão Django); validação de senha no cadastro |
| Sessão | JWT `Bearer`; access de 60 min, refresh de 7 dias |
| Autorização | Permissões por perfil + verificação de propriedade (gerador dono da oferta) |
| Bloqueio | `is_active=False` pelo Admin impede autenticação |
| Cron | Header `X-Cron-Token`, comparação em tempo constante |
| CORS | Origens explícitas (`CORS_ALLOWED_ORIGINS`) |
| HTTPS | `SECURE_PROXY_SSL_HEADER` para o proxy do Render |
| Dados pessoais | Telefone do gerador só após aceite; sem exposição em listagens |
| SQL | ORM do Django; sem concatenação de SQL com entrada do usuário |
| Debug | `DEBUG=False` por padrão; produção exige `SECRET_KEY` e `ALLOWED_HOSTS` |

**Risco residual:** não há rate limiting nem bloqueio por tentativas de login no MVP; a camada gratuita do Render também impõe *cold start*. Ambos são candidatos à evolução.

---

## 10. Qualidade e integração contínua

### 10.1 Testes

| Suíte | Cobertura funcional |
|---|---|
| `contas` | Registro, login, refresh, `me`, perfis, admin |
| `pontos` | Cadastro, limite de um ponto, coordenadas |
| `ofertas` | CRUD, validações, busca por tipo/raio, expiração, permissões |
| `coletas` | Solicitação, aceite, recusa, confirmação, regras e concorrência |
| `indicadores` | Período, somas, semanas, ranking |
| `notificacoes` | Nova solicitação e resposta |
| Frontend | Formatação e regras de agrupamento de ofertas/solicitações |

**Números atuais:** 76 testes de backend e 12 testes de frontend. O backend tem gate de cobertura de **60%** (`--cov-fail-under=60`).

### 10.2 CI

Cada repositório tem seu workflow em `.github/workflows/ci.yml`:

| Etapa | Backend | Frontend |
|---|---|---|
| Lint | `ruff check .` | `npm run lint` |
| Testes | `pytest --cov --cov-fail-under=60` | `npm run test` |
| Banco | serviço `postgis/postgis:16-3.4` | — |
| Build | `docker build` | `npm run build` |

O workflow `expirar-ofertas.yml` chama o endpoint de expiração a cada hora, usando os secrets `API_URL` e `CRON_TOKEN`.

---

## 11. Ambiente local

### 11.1 Subir o sistema

Ordem: backend (banco + API), depois frontend.

```bash
# backend/
cp .env.example .env
docker compose up -d --build

# frontend/
cp .env.example .env
docker compose up -d --build
```

Acesse `http://localhost:5173`. A API fica em `http://localhost:8000/api/`, o Swagger em `/api/docs/` e o Admin em `/admin/`.

### 11.2 Variáveis principais

**Backend**

| Variável | Exemplo local |
|---|---|
| `DATABASE_URL` | `postgis://reverde:reverde@db:5432/reverde` |
| `DB_SSL` | `false` |
| `SECRET_KEY` | chave de desenvolvimento |
| `DEBUG` | `True` |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1` |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` |
| `EMAIL_BACKEND` | `django.core.mail.backends.console.EmailBackend` |
| `CRON_TOKEN` | token do job de expiração |

**Frontend**

| Variável | Exemplo local |
|---|---|
| `API_PROXY_TARGET` | `http://localhost:8000` |
| `VITE_API_URL` | vazio no dev (usa `/api`); URL da API em produção |

### 11.3 Comandos úteis (backend)

```bash
docker compose exec backend pytest --cov
docker compose exec backend ruff check .
docker compose exec backend python manage.py spectacular --file schema.yml --validate
docker compose exec backend python manage.py expirar_ofertas
docker compose exec backend python manage.py createsuperuser
```

---

## 12. Deploy previsto

| Componente | Serviço | Observação |
|---|---|---|
| Frontend | Vercel (Hobby) | Build `npm run build`, output `dist/`, rewrite para `index.html` |
| Backend | Render (Free, Docker) | Health check em `/api/health/`; gunicorn |
| Banco | Supabase (Free) | PostgreSQL + PostGIS; Session pooler na porta 5432 |
| E-mail | Resend (Free) | API HTTP; evita bloqueio de SMTP no Render |
| Expiração | GitHub Actions | `POST /api/ofertas/expirar/` a cada hora |
| Monitoramento | UptimeRobot | Ping em `/api/health/` a cada 10 min |

A migração troca apenas variáveis de ambiente (`DATABASE_URL`, `DB_SSL`, `EMAIL_BACKEND`, chaves); o código é o mesmo.

---

## 13. Limitações conhecidas

1. **Recuperação de senha (RF03):** a tela orienta o usuário a falar com a equipe; não há fluxo automático por e-mail no MVP.
2. **Avaliação da coleta (US15)** e **ofertas recorrentes (US16):** permanecem no backlog.
3. **Um ponto por gerador:** limitação de modelo, não apenas de tela.
4. **Sem paginação/busca textual:** adequado ao volume do MVP, insuficiente em escala.
5. **Sem rate limiting:** login e endpoints públicos dependem da infraestrutura de borda.
6. **E-mail em console no ambiente local:** os testes não enviam mensagens reais.
7. **Deploy público:** o ambiente de demonstração é local; a publicação em Supabase/Render/Vercel está especificada, mas depende das contas e secrets da equipe.
8. **Notificação em tempo real:** o receptor vê atualizações ao abrir/atualizar a tela; não há WebSocket nem push.

---

## 14. Rastreabilidade dos requisitos

| Requisito | Situação | Onde está |
|---|---|---|
| RF01 — Cadastro | ✅ Implementado | `contas.RegistroView` |
| RF02 — Login/JWT | ✅ Implementado | `contas.EmailTokenObtainPairView` |
| RF03 — Recuperação de senha | ⚠️ Parcial (orientação na tela; sem e-mail automático) | `Login.jsx` + Admin |
| RF04 — Ponto de geração | ✅ Implementado | `pontos.PontoListCreateView` |
| RF05 — Publicar oferta | ✅ Implementado | `ofertas.OfertaListCreateView` |
| RF06 — Listar/editar/cancelar | ✅ Implementado | `ofertas.OfertaDetailView` |
| RF07 — Mapa e lista | ✅ Implementado | `Mapa.jsx`, `Lista.jsx` |
| RF08 — Filtro por tipo/raio | ✅ Implementado | `ofertas.views` + GeoDjango |
| RF09 — Solicitar coleta | ✅ Implementado | `coletas.SolicitarColetaView` |
| RF10 — Aceitar/recusar | ✅ Implementado | `coletas.AceitarSolicitacaoView`, `RecusarSolicitacaoView` |
| RF11 — Confirmar com peso real | ✅ Implementado | `coletas.ConfirmarColetaView` |
| RF12 — E-mails | ✅ Implementado (console em dev; Resend previsto) | `notificacoes.services` |
| RF13 — Painel de indicadores | ✅ Implementado | `indicadores.IndicadoresView` |
| RF14 — Validar/bloquear usuários | ✅ Implementado | `contas.admin.UsuarioAdmin` |
| RF15 — Expirar ofertas | ✅ Implementado | `ofertas.services` + endpoint + workflow |
| US15 — Avaliar coleta | ⛔ Fora do MVP | Backlog |
| US16 — Ofertas recorrentes | ⛔ Fora do MVP | Backlog |

---

## 15. Referências

- ReVerde — Avaliação 1: Documentação, Requisitos e Arquitetura (PDF).
- `STACK.md`: stack, contrato da API, ambientes e deploy.
- Repositórios: [reverde-backend](https://github.com/warneyferreira/reverde-backend) e [reverde-frontend](https://github.com/warneyferreira/reverde-frontend).
- Manual do Usuário: `docs/manual-do-usuario.md`.
- Roteiro da apresentação: `docs/apresentacao-da-solucao.md`.
