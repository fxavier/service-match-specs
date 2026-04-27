# Tasks — ServiMatch MVP

Estimativas em dias de desenvolvimento (1 dev). Ajustar conforme equipa.

---

## Sprint 0 — Setup (3 dias)

- [ ] T-000: Criar repositório Git (monorepo ou repos separados: backend / web / mobile)
- [ ] T-001: Setup Spring Boot 3 + Spring Modulith + PostgreSQL + PostGIS (Docker Compose local)
- [ ] T-002: Setup Angular 17 com Tailwind CSS e estrutura de módulos
- [ ] T-003: Setup Flutter 3 com Riverpod e go_router
- [ ] T-004: CI/CD básico (GitHub Actions: build + testes por push)
- [ ] T-005: Configurar Redis local (Docker Compose)
- [ ] T-006: Configurar bucket S3-compatible local (MinIO no Docker Compose)

---

## Sprint 1 — Auth e Perfis (5 dias)

### Backend
- [ ] T-010: Módulo Auth — registo, login, JWT, refresh token rotation
- [ ] T-011: Módulo Auth — verificação de email, recuperação de password
- [ ] T-012: Módulo Auth — rate limiting (Bucket4j + Redis)
- [ ] T-013: Módulo Profiles — CRUD perfil cliente
- [ ] T-014: Módulo Profiles — CRUD perfil prestador (bio, zonas, categorias)
- [ ] T-015: Módulo Profiles — upload de documentos (presigned URL + registo em BD)

### Web (Angular)
- [ ] T-016: Páginas de login, registo, recuperação de password
- [ ] T-017: Interceptor HTTP para JWT + refresh automático
- [ ] T-018: Página de perfil do cliente (editar)
- [ ] T-019: Página de perfil do prestador (editar, zonas, categorias)

### Mobile (Flutter)
- [ ] T-020: Ecrãs de login e registo
- [ ] T-021: Gestão de tokens (secure storage)
- [ ] T-022: Ecrã de perfil básico

---

## Sprint 2 — Catálogo e Pedidos (5 dias)

### Backend
- [ ] T-030: Módulo Catalog — árvore de categorias, CRUD admin, pesquisa por texto (pg_trgm)
- [ ] T-031: Módulo Requests — criar pedido (validação, geocodificação, estados)
- [ ] T-032: Módulo Requests — upload de anexos (presigned URL)
- [ ] T-033: Módulo Requests — listar pedidos do cliente, detalhe, cancelar
- [ ] T-034: Módulo Requests — expiração automática (scheduled job)

### Web (Angular)
- [ ] T-035: Formulário de criação de pedido (categoria, descrição, mapa, disponibilidade)
- [ ] T-036: Lista de pedidos do cliente com estados
- [ ] T-037: Detalhe do pedido

### Mobile (Flutter)
- [ ] T-038: Ecrã de criação de pedido com GPS e câmara
- [ ] T-039: Lista de pedidos do cliente

---

## Sprint 3 — Matching e Propostas (5 dias)

### Backend
- [ ] T-040: Módulo Matching — query PostGIS por zona + categoria + score
- [ ] T-041: Módulo Matching — consumir RequestPublishedEvent, distribuir leads
- [ ] T-042: Módulo Proposals — criar proposta (validação, limite por pedido)
- [ ] T-043: Módulo Proposals — listar propostas de um pedido (cliente)
- [ ] T-044: Módulo Proposals — aceitar proposta (transição de estados, criar booking)
- [ ] T-045: Módulo Proposals — retirar proposta (prestador)
- [ ] T-046: Módulo Proposals — listar leads recebidos (prestador)

### Web (Angular)
- [ ] T-047: Página de leads para o prestador (lista de pedidos elegíveis)
- [ ] T-048: Formulário de envio de proposta
- [ ] T-049: Página de comparação de propostas (cliente)
- [ ] T-050: Ação de aceitar proposta

### Mobile (Flutter)
- [ ] T-051: Ecrã de leads para o prestador
- [ ] T-052: Ecrã de propostas recebidas (cliente)

---

## Sprint 4 — Chat e Notificações (4 dias)

### Backend
- [ ] T-060: Módulo Messaging — CRUD conversas e mensagens (REST)
- [ ] T-061: Módulo Messaging — WebSocket STOMP para mensagens em tempo real
- [ ] T-062: Módulo Messaging — upload de anexos em mensagens
- [ ] T-063: Módulo Notifications — envio de push (Firebase FCM)
- [ ] T-064: Módulo Notifications — envio de email (SendGrid)
- [ ] T-065: Módulo Notifications — preferências de notificação
- [ ] T-066: Módulo Notifications — consumir eventos (nova proposta, nova mensagem, etc.)

### Web (Angular)
- [ ] T-067: Interface de chat (lista de conversas + thread de mensagens)
- [ ] T-068: Notificações in-app (badge + dropdown)

### Mobile (Flutter)
- [ ] T-069: Ecrã de chat com WebSocket
- [ ] T-070: Push notifications (Firebase)

---

## Sprint 5 — Agendamento, Avaliações e Monetização (4 dias)

### Backend
- [ ] T-080: Módulo Scheduling — criar booking após proposta aceite, reagendar, concluir
- [ ] T-081: Módulo Scheduling — lembretes automáticos (24h e 1h antes)
- [ ] T-082: Módulo Reviews — criar avaliação, resposta do prestador
- [ ] T-083: Módulo Reviews — atualizar avg_rating no perfil do prestador (trigger ou evento)
- [ ] T-084: Módulo Monetization — planos de subscrição, CRUD
- [ ] T-085: Módulo Monetization — verificar plano ativo antes de distribuir lead

### Web (Angular)
- [ ] T-086: Página de agendamentos (cliente e prestador)
- [ ] T-087: Formulário de avaliação pós-serviço
- [ ] T-088: Página de planos e subscrição (prestador)

### Mobile (Flutter)
- [ ] T-089: Ecrã de agendamentos
- [ ] T-090: Ecrã de avaliação

---

## Sprint 6 — Backoffice Admin (3 dias)

### Backend
- [ ] T-100: Módulo Admin — listar e aprovar/rejeitar prestadores
- [ ] T-101: Módulo Admin — bloquear/desbloquear utilizadores
- [ ] T-102: Módulo Admin — CRUD categorias
- [ ] T-103: Módulo Admin — dashboard de métricas (queries agregadas)
- [ ] T-104: Módulo Admin — logs de auditoria

### Web (Angular)
- [ ] T-105: Dashboard admin com métricas
- [ ] T-106: Página de moderação de prestadores
- [ ] T-107: Página de gestão de categorias
- [ ] T-108: Página de utilizadores (bloquear, ver histórico)

---

## Sprint 7 — Qualidade, Segurança e Deploy (3 dias)

- [ ] T-110: Testes de integração dos módulos críticos (Auth, Matching, Proposals)
- [ ] T-111: Testes E2E básicos (Playwright para web, integration tests para API)
- [ ] T-112: Revisão de segurança: OWASP Top 10, headers HTTP, CORS
- [ ] T-113: Configuração de produção (variáveis de ambiente, secrets, TLS)
- [ ] T-114: Deploy backend (Railway / Render / EC2 — conforme escolha)
- [ ] T-115: Deploy frontend Angular (Vercel / Netlify / S3+CloudFront)
- [ ] T-116: Build e publicação Flutter (TestFlight + Play Console interno)
- [ ] T-117: Monitorização básica (Sentry para erros, UptimeRobot para disponibilidade)

---

## Backlog Pós-MVP

- [ ] Pagamentos online (Stripe / MB Way)
- [ ] Verificação avançada de identidade
- [ ] IA de ranking (ML model ou regras avançadas)
- [ ] Agenda completa com sincronização Google Calendar
- [ ] Relatórios avançados no backoffice
- [ ] Login social (Google)
- [ ] WhatsApp Business API
- [ ] App do prestador com rota/mapa e check-in/out por GPS

---

## Dependências Críticas

```
T-001 → T-010 → T-013 → T-031 → T-040 → T-042 → T-060 → T-080 → T-082
                                                              ↓
                                                           T-063 (notificações)
```

O matching (T-040) depende de ter prestadores com zonas configuradas (T-014) e categorias (T-030).
