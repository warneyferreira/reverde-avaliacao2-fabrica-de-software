# Manual do Usuário Simplificado — ReVerde

**Versão 1.0 · 04/12/2026**
Plataforma de destinação de resíduos orgânicos de feiras, mercados e CEASA de Teresina para a produção agrícola urbana e periurbana.

> Este guia cobre o uso básico do MVP: criar conta, publicar ofertas, encontrar resíduos no mapa, solicitar a coleta, confirmar a retirada e acompanhar os indicadores. Leitura estimada: 10 minutos.

---

## 1. O que é o ReVerde

O ReVerde conecta quem **tem sobra de alimento** a quem **precisa de matéria orgânica**:

- o **gerador** (feirante, permissionário de mercado ou box da CEASA) anuncia a sobra;
- o **receptor** (horticultor, agricultor familiar ou horta comunitária) encontra a oferta próxima, solicita a retirada e combina o horário;
- o **gestor** acompanha o volume desviado do aterro e modera os cadastros.

Cada coleta confirmada registra o peso real e alimenta o painel de impacto.

---

## 2. Perfis de acesso

| Perfil | Quem é | O que pode fazer |
|---|---|---|
| **Gerador** | Feirante, permissionário de mercado, responsável por box da CEASA | Cadastrar seu ponto, publicar e cancelar ofertas, aceitar/recusar pedidos, confirmar a retirada |
| **Receptor** | Horticultor, agricultor familiar, coordenador de horta comunitária | Ver ofertas no mapa e em lista, filtrar, solicitar coleta, confirmar a retirada |
| **Administrador** | Equipe do ReVerde / gestor público | Validar e bloquear cadastros, consultar ofertas, solicitações e coletas no Django Admin |

O cadastro pela tela cria apenas perfis **Gerador** e **Receptor**. Contas de administrador são criadas pela equipe.

---

## 3. Como acessar

1. Abra o navegador do celular ou do computador (Chrome, Firefox, Safari ou Edge atualizados).
2. Acesse o endereço informado pela equipe. No ambiente local de demonstração: **http://localhost:5173**.
3. Use o sistema na orientação vertical; o layout foi desenhado primeiro para telas a partir de 360 px.

> O ReVerde é uma aplicação web: não é preciso instalar aplicativo.

---

## 4. Criar conta e entrar

### 4.1 Criar conta

1. Na tela de entrada, toque em **Criar conta**.
2. Escolha como você vai usar o ReVerde: **Gerador** ou **Receptor**.
3. Preencha **Nome completo**, **Telefone com DDD**, **E-mail** e **Senha**.
4. Toque em **Criar conta**. Você entra automaticamente e é levado à tela inicial do seu perfil.

O e-mail é o identificador da conta e não pode ser repetido. A senha precisa atender aos critérios de segurança exibidos pelo sistema.

### 4.2 Entrar

1. Informe **E-mail** e **Senha**.
2. Toque em **Entrar**.

![Tela de entrada do ReVerde](img/01-login.webp)
*Tela 1 — Entrada no sistema.*

Se a senha for esquecida, toque em **Esqueci minha senha**. No MVP, a redefinição é feita pela equipe do ReVerde; informe o e-mail da conta à associação da feira ou ao administrador da plataforma.

### 4.3 Sair

Na aba **Perfil**, toque em **Sair da conta** e confirme em **Sair**.

---

## 5. Gerador: publicar sobras e combinar a retirada

### 5.1 Cadastrar o ponto de geração (uma única vez)

1. Entre como **Gerador** e abra a aba **Ofertas**.
2. Toque em **Marcar no mapa**.
3. Arraste o mapa até o pino ficar sobre a sua banca ou box. Use **Usar minha localização** se estiver no local.
4. Informe **Nome do ponto** (ex.: *Feira do Dirceu, box 12*), o **tipo** (Feira, Mercado, CEASA ou Outro) e o **Endereço ou referência**.
5. Salve. O ponto aparece no topo da aba **Ofertas**.

> Cada gerador tem um ponto no MVP. Para alterar o local depois, fale com o administrador.

### 5.2 Publicar uma oferta

1. Toque em **Doar**, o botão central da barra inferior.
2. Escolha o **tipo de resíduo**: frutas; verduras e legumes; cascas e folhas; restos de poda; outros orgânicos.
3. Ajuste o **peso estimado** em kg (use os botões − / + ou os pesos rápidos).
4. Informe **Data e hora** limite para retirada. O prazo precisa estar no futuro.
5. Se quiser, escreva uma **Observação** (ex.: *mamão e banana maduros, em caixas*).
6. Marque a declaração **O resíduo está separado de plástico e outros materiais**. Ela é obrigatória.
7. Toque em **Publicar oferta**. A oferta aparece imediatamente para os receptores.

Regras do MVP: o peso deve ser maior que zero e no máximo 2.000 kg; a oferta só pode ser editada ou cancelada enquanto estiver **Aberta**.

### 5.3 Acompanhar e editar ofertas

Na aba **Ofertas**:

- **Ativas** mostra as ofertas abertas e reservadas;
- **Encerradas** mostra concluídas, expiradas e canceladas;
- toque em uma oferta para **editar**, **ver os pedidos** ou **cancelar**.

Ao cancelar, a oferta sai do mapa e não pode mais ser aceita; os pedidos pendentes deixam de ter efeito.

### 5.4 Responder pedidos de coleta

1. Abra a aba **Pedidos**. O número vermelho indica pedidos novos.
2. Em **Novos**, confira quem pediu, o horário de retirada e a observação.
3. Toque em **Aceitar** ou **Recusar**.

Ao aceitar, a oferta fica **Reservada** e os demais pedidos da mesma oferta são recusados automaticamente. O receptor passa a ver seu nome e telefone para combinar a retirada.

### 5.5 Confirmar a retirada

1. Na aba **Pedidos**, abra **Aceitos**.
2. Toque em **Confirmar retirada**.
3. Informe o **peso real** retirado, em kg.
4. Confirme. A oferta passa a **Concluída** e o peso entra nos indicadores.

O gerador ou o receptor podem fazer essa confirmação; basta que a solicitação esteja aceita e ainda não tenha sido confirmada.

---

## 6. Receptor: encontrar resíduo e solicitar a coleta

### 6.1 Mapa de ofertas

A aba **Mapa** mostra as ofertas abertas em Teresina. Cada marcador exibe o peso estimado.

![Mapa de ofertas abertas](img/02-mapa.webp)
*Tela 2 — Ofertas abertas no mapa, com filtros por tipo e distância.*

- toque em um marcador ou na lista inferior para abrir a oferta;
- use os filtros **Todos / Frutas / Verduras e legumes / Cascas e folhas / Restos de poda / Outros orgânicos**;
- em **Distância máxima**, escolha um raio a partir da sua localização;
- **Centralizar em mim** usa a localização do navegador (é preciso permitir o acesso).

### 6.2 Lista de ofertas

A aba **Lista** mostra as mesmas ofertas em cartões, com tipo, ponto, prazo, peso e distância.

![Lista de ofertas abertas](img/03-lista.webp)
*Tela 3 — Lista de ofertas com o total disponível.*

### 6.3 Ver o detalhe e solicitar a coleta

![Detalhe de uma oferta](img/04-oferta.webp)
*Tela 4 — Detalhe da oferta, com local, prazo e declaração de separação.*

1. Toque em **Pedir coleta**.
2. Escolha o **dia** e o **horário** de retirada. Só aparecem horários dentro do prazo da oferta.
3. Se precisar, escreva um **Recado para o feirante** (ex.: *vou de moto com duas caixas*).
4. Toque no botão de confirmação (ex.: **Pedir para amanhã, 10:00**).

![Escolha de dia e horário](img/05-solicitar.webp)
*Tela 5 — Escolha do horário e recado para o feirante.*

Regras: apenas receptores podem solicitar; a data precisa estar no futuro e dentro do prazo da oferta; não é possível manter duas solicitações ativas para a mesma oferta.

### 6.4 Acompanhar as coletas

A aba **Coletas** tem duas visões:

- **Em andamento**: pedidos pendentes e aceitos;
- **Histórico**: coletas concluídas.

![Coletas em andamento](img/06-coletas.webp)
*Tela 6 — Coleta aceita, com contato do gerador e confirmação.*

Quando o pedido é aceito, o cartão mostra o contato do gerador e os atalhos **Ligar**, **WhatsApp** e **Rota**. Após a retirada, toque em **Já busquei, confirmar** e informe o peso real.

> O telefone do gerador só é exibido ao receptor depois que a solicitação é aceita (LGPD).

---

## 7. Painel de impacto

A aba **Impacto** resume o resultado das coletas confirmadas:

![Painel de impacto](img/07-impacto.webp)
*Tela 7 — Painel de impacto do mês.*

- **Este mês / Mês passado / 90 dias** altera o período;
- **Desviados do aterro** mostra o total em kg;
- **coletas** e **pontos ativos** contam as retiradas e os pontos que doaram;
- **Quilos por semana** mostra a evolução semanal;
- **Pontos que mais doaram** traz o ranking dos pontos de geração.

Só entram no painel as coletas efetivamente confirmadas, com peso real.

---

## 8. Perfil

![Perfil do usuário](img/08-perfil.webp)
*Tela 8 — Perfil e saída da conta.*

A aba **Perfil** mostra nome, perfil, e-mail e telefone. É também onde se encerra a sessão.

---

## 9. Administração (gestor)

O administrador usa o **Django Admin**:

1. Acesse **http://localhost:8000/admin/** (em produção, o endereço informado pela equipe).
2. Entre com a conta de administrador criada pela equipe.
3. Em **Usuários**, use as ações **Validar cadastros selecionados**, **Bloquear usuários selecionados** ou **Desbloquear usuários selecionados**.
4. Em **Ofertas**, **Solicitações de coleta** e **Coletas**, consulte e filtre os registros.

O bloqueio impede o login; a validação sinaliza o cadastro como conferido.

---

## 10. Mensagens e situações comuns

| Mensagem / situação | O que fazer |
|---|---|
| **E-mail ou senha não conferem** | Confira o e-mail digitado e a senha. Se necessário, use **Esqueci minha senha**. |
| **Você já possui uma solicitação ativa para esta oferta** | Acompanhe a solicitação na aba **Coletas**; não é preciso pedir de novo. |
| **Esta oferta não está mais disponível para coleta** | Outro receptor foi aceito ou o prazo venceu. Escolha outra oferta. |
| **Cadastre um ponto de geração antes de publicar ofertas** | Cadastre o ponto em **Ofertas → Marcar no mapa**. |
| **Oferta expirada / só é possível editar ofertas ABERTA** | O prazo passou ou a oferta já foi reservada. Publique uma nova oferta. |
| **A data de retirada não pode ultrapassar o prazo da oferta** | Escolha um horário anterior ao prazo exibido. |
| Mapa sem a minha localização | Permita o acesso à localização no navegador ou use os filtros normalmente. |
| A página não carrega | Verifique a conexão e se a API está no ar; tente atualizar. |

Mensagens de erro da API aparecem em português, no próprio formulário ou como aviso temporário na tela.

---

## 11. Privacidade e uso dos dados

- O telefone do gerador só é revelado ao receptor após o aceite da solicitação.
- Os dados pessoais são usados apenas para viabilizar a doação e a retirada.
- Senhas são armazenadas com hash; a sessão usa token com expiração.
- Para correção ou exclusão de dados, procure o administrador da plataforma.

---

## 12. Suporte

Em caso de dúvida ou problema:

- fale com a associação da sua feira ou com a equipe do ReVerde;
- informe o e-mail da conta e, se possível, o que estava tentando fazer e a mensagem exibida.

---

*ReVerde — Teresina, Piauí. A sobra da feira vira adubo na horta.*
