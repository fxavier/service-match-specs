# API Contracts — ServiMatch

Base URL: `https://api.servimatch.pt/v1`

Autenticação: `Authorization: Bearer <access_token>` (exceto rotas públicas)

Formato: JSON. Datas em ISO 8601 (UTC).

---

## Auth

### POST /auth/register
Registo de novo utilizador.

Request:
```json
{
  "email": "user@example.com",
  "password": "MinhaPassword123!",
  "role": "CLIENT",
  "full_name": "João Silva"
}
```

Response `201`:
```json
{
  "user_id": "uuid",
  "email": "user@example.com",
  "role": "CLIENT",
  "message": "Verifique o seu email para ativar a conta."
}
```

Erros: `400` (validação), `409` (email já existe)

---

### POST /auth/login
Request:
```json
{
  "email": "user@example.com",
  "password": "MinhaPassword123!"
}
```

Response `200`:
```json
{
  "access_token": "eyJ...",
  "expires_in": 900,
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "role": "CLIENT"
  }
}
```
Refresh token enviado em httpOnly cookie `rt`.

Erros: `401` (credenciais inválidas), `403` (conta não verificada)

---

### POST /auth/refresh
Usa cookie `rt`. Retorna novo access token e roda refresh token.

Response `200`:
```json
{ "access_token": "eyJ...", "expires_in": 900 }
```

---

### POST /auth/logout
Revoga refresh token atual.

Response `204`

---

### POST /auth/forgot-password
```json
{ "email": "user@example.com" }
```
Response `200` (sempre, para não revelar se email existe)

---

### POST /auth/reset-password
```json
{ "token": "abc123", "new_password": "NovaPassword456!" }
```
Response `200`

---

## Perfil do Cliente

### GET /clients/me
Response `200`:
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "full_name": "João Silva",
  "email": "user@example.com",
  "phone": "+351912345678",
  "avatar_url": "https://..."
}
```

### PUT /clients/me
```json
{
  "full_name": "João Silva",
  "phone": "+351912345678"
}
```
Response `200` (objeto atualizado)

---

## Perfil do Prestador

### GET /providers/me
Response `200`:
```json
{
  "id": "uuid",
  "business_name": "Canalizações Silva Lda",
  "bio": "15 anos de experiência...",
  "nif": "123456789",
  "is_verified": true,
  "verification_status": "APPROVED",
  "avg_rating": 4.7,
  "total_reviews": 42,
  "response_rate": 95.0,
  "categories": [
    { "id": "uuid", "name": "Canalização", "slug": "canalizacao" }
  ],
  "zones": [
    { "id": "uuid", "label": "Lisboa", "radius_meters": 20000 }
  ]
}
```

### PUT /providers/me
```json
{
  "business_name": "Canalizações Silva Lda",
  "bio": "...",
  "nif": "123456789"
}
```

### GET /providers/{id}
Perfil público. Não requer autenticação.

Response `200`: igual a GET /providers/me mas sem campos privados (nif, etc.)

### PUT /providers/me/categories
```json
{ "category_ids": ["uuid1", "uuid2"] }
```
Response `200`

### PUT /providers/me/zones
```json
{
  "zones": [
    {
      "label": "Lisboa",
      "latitude": 38.7169,
      "longitude": -9.1399,
      "radius_meters": 20000
    }
  ]
}
```
Response `200`

### POST /providers/me/documents
Multipart form-data: `file` + `doc_type` (NIF, NIPC, CERTIDAO)

Response `201`:
```json
{ "id": "uuid", "doc_type": "NIF", "status": "PENDING" }
```

---

## Catálogo de Categorias

### GET /categories
Response `200`:
```json
{
  "categories": [
    {
      "id": "uuid",
      "name": "Casa",
      "slug": "casa",
      "children": [
        {
          "id": "uuid",
          "name": "Canalização",
          "slug": "canalizacao",
          "children": [
            { "id": "uuid", "name": "Reparação de fuga", "slug": "reparacao-fuga" }
          ]
        }
      ]
    }
  ]
}
```

### GET /categories/search?q=canaliz
Response `200`:
```json
{ "results": [ { "id": "uuid", "name": "Canalização", "slug": "canalizacao" } ] }
```

---

## Pedidos de Serviço

### POST /requests
```json
{
  "category_id": "uuid",
  "title": "Reparação de fuga na cozinha",
  "description": "Fuga de água debaixo do lava-loiça...",
  "latitude": 38.7169,
  "longitude": -9.1399,
  "address_approx": "Lisboa, Avenidas Novas",
  "address_full": "Rua X, nº 10, 2º Dto",
  "radius_meters": 25000,
  "urgency": "URGENT",
  "available_from": "2026-04-28T09:00:00Z",
  "available_until": "2026-04-30T18:00:00Z"
}
```

Response `201`:
```json
{
  "id": "uuid",
  "status": "PUBLISHED",
  "created_at": "2026-04-27T10:00:00Z"
}
```

### GET /requests/mine
Query params: `status`, `page`, `size`

Response `200`:
```json
{
  "content": [ { "id": "uuid", "title": "...", "status": "PUBLISHED", "proposals_count": 3 } ],
  "page": 0,
  "size": 20,
  "total": 5
}
```

### GET /requests/{id}
Response `200`: objeto completo. `address_full` só incluído se o utilizador for o cliente dono ou prestador com proposta aceite.

### PUT /requests/{id}/cancel
Response `200`: `{ "status": "CANCELLED" }`

### POST /requests/{id}/attachments
Multipart form-data: `file` (máx. 10 MB, tipos: image/*, video/mp4, application/pdf)

Response `201`: `{ "id": "uuid", "file_url": "https://..." }`

---

## Propostas

### POST /requests/{id}/proposals
Requer role PRO.
```json
{
  "price_amount": 150.00,
  "price_type": "FIXED",
  "description": "Inclui mão de obra e materiais básicos...",
  "estimated_days": 1,
  "suggested_date": "2026-04-29T10:00:00Z",
  "includes_materials": true,
  "warranty_days": 30
}
```

Response `201`:
```json
{ "id": "uuid", "status": "PENDING", "created_at": "..." }
```

Erros: `409` (já enviou proposta para este pedido), `403` (sem plano ativo)

### GET /requests/{id}/proposals
Requer role CLIENT (dono do pedido).

Response `200`:
```json
{
  "proposals": [
    {
      "id": "uuid",
      "provider": {
        "id": "uuid",
        "business_name": "...",
        "avg_rating": 4.7,
        "total_reviews": 42,
        "is_verified": true,
        "avatar_url": "..."
      },
      "price_amount": 150.00,
      "price_type": "FIXED",
      "description": "...",
      "estimated_days": 1,
      "suggested_date": "...",
      "status": "PENDING"
    }
  ]
}
```

### PUT /proposals/{id}/accept
Requer role CLIENT.

Response `200`: `{ "status": "ACCEPTED", "booking_id": "uuid" }`

Efeito: restantes propostas do pedido passam a REJECTED, pedido passa a IN_PROGRESS.

### PUT /proposals/{id}/withdraw
Requer role PRO (dono da proposta).

Response `200`: `{ "status": "WITHDRAWN" }`

---

## Chat / Mensagens

### GET /conversations
Response `200`:
```json
{
  "conversations": [
    {
      "id": "uuid",
      "request": { "id": "uuid", "title": "..." },
      "other_party": { "id": "uuid", "name": "...", "avatar_url": "..." },
      "last_message": { "content": "...", "created_at": "..." },
      "unread_count": 2
    }
  ]
}
```

### GET /conversations/{id}/messages?page=0&size=50
Response `200`:
```json
{
  "messages": [
    {
      "id": "uuid",
      "sender_id": "uuid",
      "content": "Bom dia, pode vir amanhã?",
      "attachment_url": null,
      "created_at": "2026-04-27T10:05:00Z",
      "read_at": null
    }
  ],
  "page": 0,
  "total": 15
}
```

### POST /conversations/{id}/messages
```json
{ "content": "Sim, posso às 10h." }
```
Ou multipart para anexo.

Response `201`: objeto da mensagem criada.

### WebSocket
Endpoint: `wss://api.servimatch.pt/ws`
Protocolo: STOMP

Subscribe: `/user/queue/messages` — recebe novas mensagens em tempo real
Publish: `/app/conversations/{id}/send`

---

## Agendamento

### GET /bookings/mine
Response `200`:
```json
{
  "bookings": [
    {
      "id": "uuid",
      "request": { "id": "uuid", "title": "..." },
      "provider": { "id": "uuid", "business_name": "..." },
      "scheduled_at": "2026-04-29T10:00:00Z",
      "status": "SCHEDULED"
    }
  ]
}
```

### PUT /bookings/{id}/reschedule
```json
{ "scheduled_at": "2026-04-30T14:00:00Z" }
```
Response `200`

### PUT /bookings/{id}/complete
Requer role PRO.
Response `200`: `{ "status": "COMPLETED" }`

---

## Avaliações

### POST /bookings/{id}/review
Requer role CLIENT.
```json
{
  "rating": 5,
  "comment": "Excelente trabalho, muito profissional.",
  "tag_punctuality": true,
  "tag_quality": true,
  "tag_price": false,
  "tag_communication": true
}
```
Response `201`

### GET /providers/{id}/reviews?page=0&size=10
Response `200`:
```json
{
  "reviews": [
    {
      "id": "uuid",
      "rating": 5,
      "comment": "...",
      "tags": ["punctuality", "quality"],
      "provider_reply": null,
      "created_at": "..."
    }
  ],
  "avg_rating": 4.7,
  "total": 42
}
```

### PUT /reviews/{id}/reply
Requer role PRO.
```json
{ "reply": "Obrigado pelo feedback!" }
```
Response `200`

---

## Notificações

### GET /notifications?page=0&size=20
Response `200`:
```json
{
  "notifications": [
    {
      "id": "uuid",
      "title": "Nova proposta recebida",
      "body": "Canalizações Silva enviou uma proposta para o seu pedido.",
      "read_at": null,
      "created_at": "..."
    }
  ],
  "unread_count": 3
}
```

### PUT /notifications/{id}/read
Response `200`

### PUT /notifications/read-all
Response `200`

### GET /notifications/preferences
Response `200`:
```json
{
  "preferences": [
    { "channel": "PUSH", "event_type": "NEW_PROPOSAL", "enabled": true },
    { "channel": "EMAIL", "event_type": "NEW_MESSAGE", "enabled": true }
  ]
}
```

### PUT /notifications/preferences
```json
{
  "preferences": [
    { "channel": "EMAIL", "event_type": "NEW_PROPOSAL", "enabled": false }
  ]
}
```
Response `200`

---

## Monetização

### GET /plans
Response `200`:
```json
{
  "plans": [
    {
      "id": "uuid",
      "name": "Básico",
      "price_month": 19.90,
      "price_year": 199.00,
      "max_leads_month": 20,
      "features": ["Perfil verificado", "20 leads/mês"]
    }
  ]
}
```

### GET /providers/me/subscription
Response `200`:
```json
{
  "plan": { "id": "uuid", "name": "Básico" },
  "starts_at": "2026-04-01T00:00:00Z",
  "ends_at": "2026-05-01T00:00:00Z",
  "is_active": true
}
```

### GET /providers/me/credits
Response `200`: `{ "balance": 5 }`

---

## Admin

Prefixo: `/admin` — requer role ADMIN

### GET /admin/providers?status=PENDING&page=0&size=20
Lista prestadores para verificação.

### PUT /admin/providers/{id}/verify
```json
{ "status": "APPROVED", "notes": "Documentos validados." }
```
Response `200`

### GET /admin/requests?status=PUBLISHED&page=0&size=20
### GET /admin/users?page=0&size=20
### PUT /admin/users/{id}/block
```json
{ "reason": "Comportamento abusivo" }
```
Response `200`

### GET /admin/stats
Response `200`:
```json
{
  "requests_today": 45,
  "proposals_today": 120,
  "conversion_rate": 0.32,
  "active_providers": 230,
  "active_clients": 890
}
```

### POST /admin/categories
```json
{
  "parent_id": "uuid",
  "name": "Reparação de fuga",
  "slug": "reparacao-fuga",
  "sort_order": 1
}
```
Response `201`

---

## Erros — Formato Padrão

```json
{
  "error": "VALIDATION_ERROR",
  "message": "O campo 'email' é obrigatório.",
  "details": [
    { "field": "email", "message": "must not be blank" }
  ],
  "timestamp": "2026-04-27T10:00:00Z"
}
```

Códigos HTTP usados: `200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`

---

## Upload de Ficheiros — Fluxo Presigned URL

1. Cliente pede URL: `POST /uploads/presign`
   ```json
   { "file_name": "foto.jpg", "content_type": "image/jpeg", "size_bytes": 204800 }
   ```
   Response: `{ "upload_url": "https://r2.../...", "file_key": "uploads/uuid/foto.jpg", "expires_in": 900 }`

2. Cliente faz PUT direto para `upload_url` com o ficheiro.

3. Cliente usa `file_key` no payload do pedido/mensagem/documento.
