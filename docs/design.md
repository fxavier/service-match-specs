# Design — ServiMatch

## 1. Visão Geral da Arquitetura

```
┌─────────────────────────────────────────────────────────┐
│                        Clientes                         │
│   Angular Web App          Flutter Mobile App           │
│   (cliente, pro, admin)    (cliente, pro)               │
└──────────────────┬──────────────────┬───────────────────┘
                   │ HTTPS/REST        │ HTTPS/REST
                   ▼                  ▼
         ┌─────────────────────────────────┐
         │         API Gateway / Nginx      │
         │   (TLS, rate limit, routing)     │
         └──────────────┬──────────────────┘
                        │
         ┌──────────────▼──────────────────┐
         │     Spring Boot (Modulith)       │
         │  ┌──────────┐  ┌─────────────┐  │
         │  │  Auth    │  │  Profiles   │  │
         │  ├──────────┤  ├─────────────┤  │
         │  │ Catalog  │  │  Requests   │  │
         │  ├──────────┤  ├─────────────┤  │
         │  │ Matching │  │  Proposals  │  │
         │  ├──────────┤  ├─────────────┤  │
         │  │Messaging │  │  Scheduling │  │
         │  ├──────────┤  ├─────────────┤  │
         │  │ Reviews  │  │Notifications│  │
         │  ├──────────┤  ├─────────────┤  │
         │  │  Admin   │  │Monetization │  │
         │  └──────────┘  └─────────────┘  │
         └──────────────┬──────────────────┘
                        │
         ┌──────────────▼──────────────────┐
         │           PostgreSQL             │
         │   + PostGIS (geo queries)        │
         └─────────────────────────────────┘
                        │
         ┌──────────────▼──────────────────┐
         │           Redis                  │
         │   (cache, sessões, rate limit)   │
         └─────────────────────────────────┘
```

Serviços externos:
- Firebase FCM — push notifications
- SendGrid / SES — email transacional
- Twilio / Meta API — WhatsApp (pós-MVP)
- S3 / Cloudflare R2 — armazenamento de ficheiros
- Google Maps / Nominatim — geocodificação

---

## 2. Módulos do Backend (Spring Modulith)

Cada módulo é um package Java com API pública bem definida. Comunicação entre módulos via eventos de domínio (Spring ApplicationEvents), nunca chamadas diretas entre repositórios.

### 2.1 Auth
Responsabilidade: registo, login, JWT, refresh tokens, roles.

Expõe:
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/refresh`
- `POST /auth/logout`
- `POST /auth/forgot-password`
- `POST /auth/reset-password`

Eventos publicados: `UserRegisteredEvent`

### 2.2 Profiles
Responsabilidade: perfis de cliente e prestador, zonas, verificação.

Expõe:
- `GET/PUT /clients/me`
- `GET/PUT /providers/me`
- `GET /providers/{id}` (perfil público)
- `POST /providers/me/documents`
- `GET/PUT /providers/me/zones`

Eventos publicados: `ProviderVerifiedEvent`

### 2.3 Catalog
Responsabilidade: árvore de categorias e tipos de serviço.

Expõe:
- `GET /categories` (árvore completa)
- `GET /categories/{id}/services`
- Admin: `POST/PUT/DELETE /admin/categories`

### 2.4 Requests
Responsabilidade: ciclo de vida do pedido de serviço.

Expõe:
- `POST /requests`
- `GET /requests/{id}`
- `GET /requests/mine` (cliente)
- `PUT /requests/{id}/cancel`
- `PUT /requests/{id}/complete`

Eventos publicados: `RequestPublishedEvent`, `RequestCompletedEvent`

### 2.5 Matching
Responsabilidade: encontrar prestadores elegíveis para um pedido.

Consome: `RequestPublishedEvent`
Lógica:
1. Filtrar prestadores por zona (PostGIS ST_DWithin) + categoria
2. Filtrar por ativo + plano válido
3. Ordenar por score (distância, rating, taxa resposta, verificado)
4. Publicar `LeadsDistributedEvent` com lista de prestadores

### 2.6 Proposals
Responsabilidade: propostas, aceitação, recusa.

Expõe:
- `POST /requests/{id}/proposals`
- `GET /requests/{id}/proposals` (cliente vê todas)
- `PUT /proposals/{id}/accept`
- `PUT /proposals/{id}/withdraw`

Eventos publicados: `ProposalAcceptedEvent`

### 2.7 Messaging
Responsabilidade: chat in-app por thread (pedido + par cliente/prestador).

Expõe:
- `GET /conversations` (lista do utilizador)
- `GET /conversations/{id}/messages`
- `POST /conversations/{id}/messages`
- WebSocket (STOMP) para mensagens em tempo real

### 2.8 Scheduling
Responsabilidade: agendamento após proposta aceite.

Expõe:
- `POST /bookings`
- `GET /bookings/mine`
- `PUT /bookings/{id}/complete`

Consome: `ProposalAcceptedEvent`

### 2.9 Reviews
Responsabilidade: avaliações pós-serviço.

Expõe:
- `POST /bookings/{id}/review`
- `GET /providers/{id}/reviews`

Consome: `BookingCompletedEvent`

### 2.10 Notifications
Responsabilidade: envio de notificações (push, email, WhatsApp).

Consome: todos os eventos relevantes
Expõe:
- `GET/PUT /notifications/preferences`
- `GET /notifications` (histórico)

### 2.11 Monetization
Responsabilidade: planos de subscrição e créditos.

Expõe:
- `GET /plans`
- `POST /subscriptions`
- `GET /providers/me/subscription`
- `GET /providers/me/credits`

### 2.12 Admin
Responsabilidade: backoffice, moderação, relatórios.

Expõe (prefixo `/admin`):
- Gestão de utilizadores, prestadores, categorias
- Aprovação/rejeição de documentos
- Gestão de reclamações
- Dashboard de métricas

---

## 3. Frontend Web (Angular)

Estrutura de módulos lazy-loaded:

```
src/app/
  core/           # guards, interceptors, serviços singleton
  shared/         # componentes reutilizáveis, pipes, directivas
  features/
    auth/         # login, registo, recuperação
    client/       # criar pedido, ver propostas, chat, avaliações
    provider/     # leads, propostas, agenda, perfil
    admin/        # moderação, categorias, relatórios
```

Stack: Angular 17+, Tailwind CSS, Angular Material (componentes de formulário), Leaflet (mapas).

Autenticação: JWT guardado em memória (access token) + httpOnly cookie (refresh token).

---

## 4. Mobile (Flutter)

Estrutura de features:

```
lib/
  core/           # DI, router, theme, network
  features/
    auth/
    client/       # pedido rápido, GPS, câmara, propostas, chat
    provider/     # leads, proposta, agenda, check-in
  shared/         # widgets, utils
```

Stack: Flutter 3+, Riverpod (state), go_router (navegação), google_maps_flutter, firebase_messaging.

---

## 5. Modelo de Dados (resumo)

Ver `database-design.md` para DDL completo.

Entidades principais:
- `users` + `user_roles`
- `customer_profiles`
- `provider_profiles` + `provider_zones` + `provider_categories`
- `service_categories`
- `service_requests` + `request_attachments`
- `proposals`
- `conversations` + `messages`
- `bookings`
- `reviews`
- `subscriptions` + `credit_wallets`
- `notifications`

---

## 6. Segurança

- JWT (access 15 min, refresh 7 dias, rotação no refresh)
- Passwords: BCrypt custo 12
- Rate limiting: Bucket4j no API Gateway
- Morada exata do cliente: campo `address_full` só retornado após `ProposalAcceptedEvent`
- Upload: validação de MIME type + antivírus (ClamAV ou equivalente)
- RGPD: endpoint `DELETE /users/me` anonimiza dados pessoais

---

## 7. Geo / Matching — Detalhe

Usa PostGIS:
```sql
-- Prestadores dentro do raio do pedido
SELECT p.id, ST_Distance(p.location, req.location) AS dist
FROM provider_zones pz
JOIN provider_profiles p ON p.id = pz.provider_id
WHERE ST_DWithin(pz.zone_geom, req.location::geography, req.radius_meters)
  AND pz.category_id = req.category_id
  AND p.is_active = true
ORDER BY score DESC
LIMIT 10;
```

Score (normalizado 0–1):
```
score = 0.35 * (1 - dist/max_dist)
      + 0.30 * (avg_rating / 5)
      + 0.20 * response_rate
      + 0.10 * is_verified
      + 0.05 * (1 - avg_response_hours / 48)
```

---

## 8. Decisões de Design Principais

Ver `architecture-decisions.md` para ADRs detalhados.

| Decisão | Escolha |
|---------|---------|
| Backend | Spring Boot (Modulith) — monolito modular |
| Base de dados | PostgreSQL + PostGIS |
| Cache | Redis |
| Frontend web | Angular 17 |
| Mobile | Flutter |
| Geo | PostGIS ST_DWithin |
| Eventos internos | Spring ApplicationEvents |
| Ficheiros | S3-compatible (R2 ou AWS S3) |
| Push | Firebase FCM |
| Email | SendGrid |
