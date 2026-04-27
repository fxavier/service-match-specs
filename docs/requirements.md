# Requirements — ServiMatch

## 1. Contexto e Objetivo

ServiMatch é um marketplace de serviços locais que liga clientes a prestadores/empresas por zona geográfica. O objetivo é reduzir o tempo até o cliente receber propostas, garantindo que só chegam prestadores relevantes para a zona e categoria pedida.

---

## 2. Atores

| Ator | Descrição |
|------|-----------|
| Cliente | Cria pedidos, compara propostas, comunica e avalia |
| Prestador / Empresa | Recebe leads, envia propostas, gere agenda e clientes |
| Administrador | Modera, verifica, gere categorias/zonas e analisa dados |

---

## 3. Requisitos Funcionais

### 3.1 Autenticação e Contas (AUTH)

- RF-AUTH-01: Registo com email + password
- RF-AUTH-02: Login com email/password e refresh token JWT
- RF-AUTH-03: Login social (Google) — opcional no MVP
- RF-AUTH-04: Verificação de email por código/link
- RF-AUTH-05: Recuperação de password por email
- RF-AUTH-06: Roles: CLIENT, PRO, ADMIN

### 3.2 Perfil do Cliente (CLI)

- RF-CLI-01: Criar e editar perfil (nome, telefone, foto)
- RF-CLI-02: Ver histórico de pedidos
- RF-CLI-03: Ver avaliações dadas

### 3.3 Perfil do Prestador (PRO)

- RF-PRO-01: Criar e editar perfil público (bio, foto, serviços, zonas)
- RF-PRO-02: Definir zonas de atuação (raio em km, concelhos, freguesias)
- RF-PRO-03: Definir categorias/serviços que presta
- RF-PRO-04: Upload de documentos para verificação (NIF/NIPC, certidões)
- RF-PRO-05: Ver histórico de propostas e jobs fechados
- RF-PRO-06: Gerir disponibilidade (dias/horas disponíveis)

### 3.4 Catálogo de Serviços (CAT)

- RF-CAT-01: Árvore de categorias (ex.: Casa → Canalização → Reparação de fuga)
- RF-CAT-02: Admin pode criar/editar/desativar categorias
- RF-CAT-03: Pesquisa de categorias por texto

### 3.5 Pedidos de Serviço (REQ)

- RF-REQ-01: Cliente cria pedido: categoria, descrição, localização, disponibilidade, urgência
- RF-REQ-02: Upload de fotos/vídeos no pedido (máx. 5 ficheiros)
- RF-REQ-03: Localização por GPS (mobile) ou morada aproximada (web)
- RF-REQ-04: Definir raio de procura (ex.: 10 km, 25 km, 50 km)
- RF-REQ-05: Estados do pedido: DRAFT → PUBLISHED → IN_PROGRESS → COMPLETED → CANCELLED
- RF-REQ-06: Cliente pode cancelar pedido antes de aceitar proposta
- RF-REQ-07: Cliente pode fechar pedido sem aceitar proposta
- RF-REQ-08: Pedido expira automaticamente após X dias sem proposta aceite (configurável)

### 3.6 Matching e Distribuição (MATCH)

- RF-MATCH-01: Ao publicar pedido, sistema identifica prestadores elegíveis por zona + categoria
- RF-MATCH-02: Critérios de elegibilidade: zona compatível, categoria compatível, prestador ativo
- RF-MATCH-03: Score de ranking: distância, rating, taxa de resposta, "verificado"
- RF-MATCH-04: Notificação enviada aos prestadores elegíveis (push + email)
- RF-MATCH-05: Limite de prestadores notificados por pedido (configurável, ex.: 10)

### 3.7 Propostas (PROP)

- RF-PROP-01: Prestador envia proposta: preço, prazo, descrição, datas sugeridas
- RF-PROP-02: Tipos de preço: fixo, por hora, por etapa
- RF-PROP-03: Prestador pode retirar proposta antes de ser aceite
- RF-PROP-04: Cliente compara propostas lado a lado
- RF-PROP-05: Cliente aceita uma proposta → job passa a IN_PROGRESS
- RF-PROP-06: Ao aceitar proposta, as restantes são automaticamente recusadas
- RF-PROP-07: Limite de propostas por pedido (configurável, ex.: 5)

### 3.8 Comunicação / Chat (MSG)

- RF-MSG-01: Chat in-app entre cliente e prestador por pedido/proposta
- RF-MSG-02: Envio de texto, fotos e PDFs
- RF-MSG-03: Notificação de nova mensagem (push + email)
- RF-MSG-04: Dados sensíveis (morada exata, telefone) só partilhados após proposta aceite

### 3.9 Agendamento (SCH)

- RF-SCH-01: Após aceitação, definir data/hora do serviço
- RF-SCH-02: Lembretes automáticos (24h e 1h antes)
- RF-SCH-03: Prestador pode marcar serviço como concluído

### 3.10 Avaliações (REV)

- RF-REV-01: Cliente avalia prestador após conclusão (1–5 estrelas + comentário)
- RF-REV-02: Tags de avaliação: pontualidade, qualidade, preço, comunicação
- RF-REV-03: Prestador pode responder à avaliação
- RF-REV-04: Avaliações visíveis no perfil público do prestador
- RF-REV-05: Sistema deteta avaliações suspeitas (mesmo IP, padrão anómalo)

### 3.11 Notificações (NOTIF)

- RF-NOTIF-01: Push (Firebase FCM) para mobile
- RF-NOTIF-02: Email transacional (novo pedido, proposta, mensagem, lembrete)
- RF-NOTIF-03: WhatsApp (alertas opcionais via API)
- RF-NOTIF-04: Utilizador gere preferências de notificação

### 3.12 Monetização (MON)

- RF-MON-01: Planos de subscrição para prestadores (mensal/anual)
- RF-MON-02: Sistema de créditos por lead (alternativa ou complemento)
- RF-MON-03: Destaque de perfil nas pesquisas (patrocínio)
- RF-MON-04: Prestador sem plano ativo não recebe leads

### 3.13 Backoffice Admin (ADM)

- RF-ADM-01: Listar, aprovar e rejeitar prestadores (verificação KYC leve)
- RF-ADM-02: Gerir categorias e zonas
- RF-ADM-03: Ver e gerir reclamações/disputas
- RF-ADM-04: Bloquear/desbloquear utilizadores
- RF-ADM-05: Dashboard com métricas: pedidos, propostas, conversão, receita
- RF-ADM-06: Logs de auditoria (ações sensíveis)

---

## 4. Requisitos Não Funcionais

| ID | Requisito |
|----|-----------|
| RNF-01 | API REST com latência < 300ms (p95) para operações normais |
| RNF-02 | Suporte a 1000 utilizadores simultâneos no MVP |
| RNF-03 | Disponibilidade 99.5% (excluindo manutenção planeada) |
| RNF-04 | Dados pessoais tratados conforme RGPD (minimização, consentimento, direito ao esquecimento) |
| RNF-05 | Passwords com bcrypt (custo ≥ 12) |
| RNF-06 | Tokens JWT com expiração curta (15 min access, 7 dias refresh) |
| RNF-07 | Rate limiting nas APIs públicas (ex.: 60 req/min por IP) |
| RNF-08 | Upload de ficheiros com validação de tipo e tamanho (máx. 10 MB por ficheiro) |
| RNF-09 | Morada exata do cliente só visível após proposta aceite |
| RNF-10 | Logs de auditoria para ações sensíveis (aprovação, bloqueio, pagamento) |

---

## 5. Fora de Âmbito (MVP)

- Pagamentos online / escrow
- Verificação avançada de identidade (biometria, etc.)
- IA de ranking avançada
- Agenda completa com sincronização de calendário externo
- Backoffice com relatórios avançados
- Login social (Google/Facebook)
