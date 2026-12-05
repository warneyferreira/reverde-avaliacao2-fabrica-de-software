# Apresentação da Solução — ReVerde

**Avaliação 2 · Fábrica de Software I · 04/12/2026**
Roteiro da demonstração do MVP e da discussão sobre o processo de desenvolvimento.

| Item | Definição |
|---|---|
| Duração total | 15 minutos (10 de apresentação + 5 de perguntas) |
| Demonstração ao vivo | 5 a 6 minutos, dentro da apresentação |
| Telas de apoio | Manual do Usuário (`docs/manual-do-usuario.md`) |
| Plano B | Capturas de tela do manual + vídeo curto gravado antes da aula |

**Equipe:** Warney Rego (Product Owner), Ana Vitória (Scrum Master), Matheus Jucá (desenvolvimento) e Sávio (desenvolvimento).

---

## 1. Roteiro por slide

### Slide 1 — Capa

**ReVerde: a sobra da feira vira adubo na horta**

Plataforma web responsiva que conecta resíduos orgânicos de feiras, mercados e CEASA de Teresina a produtores e hortas comunitárias.

*Fala (15 s):* apresentar a equipe e o objetivo da entrega: um MVP funcional do ciclo completo, não apenas telas.

---

### Slide 2 — O problema

- Feiras, mercados e CEASA geram sobras de frutas, verduras, legumes, cascas e folhas todos os dias.
- Na maioria dos casos, esse material é descartado como lixo comum e segue para o aterro.
- Ao mesmo tempo, produtores e hortas comunitárias da mesma cidade compram adubo para manter a produção.
- Combinações informais por mensagem não deixam histórico, localização nem indicadores.

*Fala (40 s):* o problema não é falta de resíduo nem falta de demanda; é falta de um canal confiável entre os dois lados.

---

### Slide 3 — A solução

O gerador publica uma oferta com **tipo de resíduo, peso estimado, ponto de retirada e prazo**. O receptor vê as ofertas no **mapa**, **solicita a coleta** e combina o horário. Depois da retirada, as duas partes **confirmam o peso real**, que alimenta o **painel de impacto**.

**Proposta de valor:** dar destino rápido e gratuito à sobra, reduzir o custo de adubo e medir o volume desviado do aterro.

---

### Slide 4 — Usuários e perfis

| Perfil | Necessidade | O que o MVP entrega |
|---|---|---|
| **Gerador** | Dar destino à sobra sem custo | Ponto no mapa, ofertas, pedidos, confirmação |
| **Receptor** | Encontrar matéria orgânica perto | Mapa, filtros, solicitação, contato após aceite |
| **Gestor** | Validar cadastros e acompanhar impacto | Django Admin + painel de indicadores |

*Fala (30 s):* o desenho priorizou o celular e o uso durante o expediente; a publicação de oferta foi reduzida a um formulário curto.

---

### Slide 5 — Fluxo ponta a ponta

```mermaid
flowchart LR
  A[Gerador<br/>marca o ponto] --> B[Publica oferta]
  B --> C[Receptor vê<br/>mapa e lista]
  C --> D[Solicita coleta<br/>dia e horário]
  D --> E[Gerador aceita]
  E --> F[Oferta RESERVADA<br/>contato liberado]
  F --> G[Retirada]
  G --> H[Confirmação<br/>peso real]
  H --> I[Oferta CONCLUÍDA<br/>indicadores atualizados]
```

*Fala (30 s):* cada etapa tem um estado explícito no banco; é isso que permite ao mapa mostrar apenas o que está disponível e ao painel somar apenas o que foi confirmado.

---

### Slide 6 — Demonstração ao vivo (5 a 6 min)

**Preparação:** duas abas ou dois navegadores — um logado como gerador e outro como receptor; dados de demonstração carregados; API e frontend no ar.

| Tempo | Ator | Ação | O que destacar |
|---|---|---|---|
| 0:00 | Receptor | Abrir **Mapa** e alternar **Lista** | Ofertas abertas, distância e filtros |
| 0:40 | Receptor | Abrir uma oferta e **Pedir coleta** | Horários limitados ao prazo; recado opcional |
| 1:20 | Gerador | Abrir **Pedidos → Novos** e **Aceitar** | Oferta vira **Reservada**; demais pedidos recusados |
| 2:00 | Receptor | Abrir **Coletas → Em andamento** | Contato do gerador liberado só após o aceite |
| 2:40 | Receptor/Gerador | **Confirmar retirada** com o peso real | Oferta vira **Concluída**; peso real registrado |
| 3:20 | Todos | Abrir **Impacto** | Total em kg, coletas, pontos e ranking |
| 4:00 | Gerador | Abrir **Ofertas → Doar** | Publicação em um formulário, com declaração obrigatória |
| 5:00 | Gestor | Abrir **Django Admin** | Validação e bloqueio de cadastros |

**Frase de fechamento da demo:** “O ciclo completo está funcionando: publicar, localizar, solicitar, aceitar, confirmar e medir.”

**Plano B:** se a rede ou o ambiente falhar, seguir com as capturas do manual e o vídeo gravado; não improvisar dados no banco durante a apresentação.

---

### Slide 7 — Arquitetura implementada

```mermaid
flowchart LR
  U[Celular / navegador] -->|HTTPS| F[React 18 + Vite<br/>SPA mobile-first]
  F -->|HTTP + JWT| B[Django 5 + DRF<br/>API REST]
  B -->|SQL| D[(PostgreSQL 16<br/>+ PostGIS)]
  B -->|SMTP/API| E[E-mails transacionais]
  G[GitHub Actions] -->|lint, testes, build| F
  G --> B
```

**Três camadas:** SPA, API REST e banco relacional com extensão geoespacial. O backend é dividido por domínio (`contas`, `pontos`, `ofertas`, `coletas`, `indicadores`, `notificacoes`).

*Fala (40 s):* a separação permite testar as regras no backend e manter o frontend focado em telas e validação de formulário.

---

### Slide 8 — Tecnologias e decisões

| Decisão | Escolha | Por quê |
|---|---|---|
| Interface | React + Vite + React Router | Componentização e build rápido |
| Mapa | Leaflet + OpenStreetMap | Gratuito, sem chave de API |
| API | Django 5 + DRF | ORM, validação e Admin prontos |
| Autenticação | JWT (simplejwt) | SPA stateless, access de 60 min e refresh de 7 dias |
| Geo | GeoDjango + PostGIS | Busca por distância no banco |
| Banco | PostgreSQL 16 + PostGIS | Consultas espaciais e integridade relacional |
| Qualidade | pytest, Vitest, Ruff, ESLint | CI com lint e testes |
| Infra local | Docker Compose | Ambiente igual para toda a equipe |

*Fala (40 s):* as decisões completas estão na documentação técnica; aqui destacar que a busca por raio é feita no banco, a oferta tem máquina de estados e o Django Admin cobre a moderação.

---

### Slide 9 — Processo de desenvolvimento

- **Scrum adaptado**, sprints de aproximadamente 10 dias, com Planning, Daily assíncrona, Review e Retrospectiva.
- **Backlog priorizado por MoSCoW**, histórias em pontos de história e divisão por épicos (EP01 a EP06).
- **Sprints:**
  - Sprint 0: repositórios, Docker, CI e base dos dois projetos.
  - Sprint 1: cadastro, autenticação, pontos e ofertas.
  - Sprint 2: mapa, busca geográfica, solicitações e aceite.
  - Sprint 3: confirmação, e-mails, indicadores, expiração e Admin.
  - Fechamento: testes, manual, documentação e apresentação.
- **Definição de Pronto:** código revisado por pull request, testes passando no CI, critérios de aceitação verificados e documentação da API atualizada.

*Fala (50 s):* o escopo foi cortado de forma explícita. As histórias *Could* (avaliação da coleta e ofertas recorrentes) ficaram fora do MVP; o que entrou está funcionando de ponta a ponta.

---

### Slide 10 — Qualidade e resultados

| Indicador | Resultado |
|---|---|
| Testes automatizados no backend | 76 testes (auth, pontos, ofertas, coletas, indicadores, e-mails, admin) |
| Testes automatizados no frontend | 12 testes de utilitários e formatação |
| Cobertura mínima exigida no CI | 60% no backend (`--cov-fail-under=60`) |
| Lint | Ruff (Python) e ESLint (JavaScript) |
| Integração contínua | GitHub Actions em cada push e pull request |
| Documentação da API | OpenAPI/Swagger em `/api/docs/` |

*Fala (40 s):* o CI roda lint, testes com banco PostGIS e build; o contrato da API é o mesmo usado pelo frontend.

---

### Slide 11 — Dificuldades e aprendizados

| Dificuldade | Como foi tratada | Aprendizado |
|---|---|---|
| GeoDjango e GDAL/GEOS no ambiente | Backend em contêiner Docker com as bibliotecas de sistema | Ambiente reproduzível vale mais que instalação manual |
| Concorrência no aceite da coleta | Transação com bloqueio de linha (`select_for_update`) e recusa automática dos demais pedidos | Regra de negócio crítica precisa de transação, não só validação no serializer |
| Sessão expirada no celular | Refresh token com renovação única no interceptor do Axios | Evitar tempestade de refresh em chamadas simultâneas |
| Mapa e geolocalização no celular | Leaflet + OpenStreetMap, centralização em Teresina e botão “Centralizar em mim” | Sem chave de API e com fallback quando a permissão é negada |
| LGPD no contato | Telefone exposto pelo serializer apenas com solicitação aceita | Privacidade se implementa na API, não só na tela |
| Limites da camada gratuita | Filtro de ofertas vencidas na consulta + job protegido por token | Não depender de um único mecanismo pago para regra de negócio |

*Fala (40 s):* escolher uma dificuldade e contar o que mudou no código, não apenas o que deu errado.

---

### Slide 12 — Limitações e próximos passos

**Fora do MVP, de forma consciente:**

- recuperação automática de senha por e-mail (hoje a equipe redefine);
- avaliação da qualidade do resíduo após a coleta (US15);
- ofertas recorrentes (US16);
- aplicativo nativo, pagamento e logística de transporte;
- paginação e busca textual na API.

**Evolução:**

1. Redefinição de senha por e-mail.
2. Avaliação e reputação entre gerador e receptor.
3. Ofertas recorrentes para feiras com sobra previsível.
4. Deploy público (Supabase + Render + Vercel) e monitoramento.
5. Métricas de impacto por bairro e relatórios para o poder público.

---

### Slide 13 — Encerramento

**O ReVerde fecha o ciclo:** a sobra que iria para o aterro vira matéria orgânica na horta, com registro, localização e indicador.

- Repositórios: [reverde-backend](https://github.com/warneyferreira/reverde-backend) e [reverde-frontend](https://github.com/warneyferreira/reverde-frontend)
- Documentação técnica e manual neste repositório
- Agradecimentos e abertura para perguntas

---

## 2. Checklist da demonstração

Antes de entrar na sala:

- [ ] Banco, backend e frontend no ar (`docker compose up -d` nos dois repositórios).
- [ ] Dados de demonstração carregados: dois geradores, dois receptores, ofertas abertas, um pedido pendente, uma coleta aceita e coletas confirmadas no mês.
- [ ] Duas sessões preparadas: gerador e receptor (abas anônimas ou navegadores diferentes).
- [ ] Geolocalização permitida ou mapa centralizado em Teresina.
- [ ] Conta de administrador testada em `/admin/`.
- [ ] Capturas do manual abertas como plano B.
- [ ] Celular espelhado ou janela do navegador em 390 × 844 para mostrar o layout real.
- [ ] Cronômetro: demo começa e termina no tempo combinado.

Depois da demonstração:

- [ ] Encerrar as sessões de teste.
- [ ] Não deixar ofertas de demonstração em um ambiente público.

---

## 3. Perguntas prováveis e respostas curtas

**Por que web e não aplicativo nativo?**
O público usa o celular durante o expediente e não quer instalar outro app. A aplicação web funciona no navegador, inclusive em aparelhos de entrada, e pode ser evoluída para PWA.

**Por que Django e não uma solução serverless?**
O Django oferece ORM, validação, autenticação e Admin prontos, além de GeoDjango para PostGIS. Isso reduziu o esforço de moderação e de regras de negócio no prazo do MVP.

**Como a busca por distância funciona?**
O ponto é armazenado como `PointField` (SRID 4326). A API calcula a distância com as funções do PostGIS e filtra pelo raio informado, ordenando pelo mais próximo.

**Como vocês garantem que duas pessoas não aceitem a mesma coleta?**
O aceite roda em transação com bloqueio da solicitação e da oferta; ao aceitar uma, as demais solicitações pendentes são recusadas e a oferta passa a `RESERVADA`.

**O telefone do gerador fica exposto?**
Não. O serializer só devolve o contato quando quem consulta é o receptor da solicitação e o status é `ACEITA`, conforme a LGPD.

**O que acontece com uma oferta vencida?**
A listagem já filtra ofertas com prazo no passado; além disso, um endpoint protegido marca as vencidas como `EXPIRADA`, acionado por um workflow agendado do GitHub Actions.

**Qual é o próximo passo do projeto?**
Redefinição de senha, avaliação/reputação, ofertas recorrentes e deploy público com monitoramento.
