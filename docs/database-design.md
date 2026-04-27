# Database Design — ServiMatch

Base de dados: PostgreSQL 15+ com extensão PostGIS

---

## Extensões necessárias

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS pg_trgm; -- pesquisa de texto
```

---

## Enums

```sql
CREATE TYPE user_role AS ENUM ('CLIENT', 'PRO', 'ADMIN');
CREATE TYPE request_status AS ENUM ('DRAFT', 'PUBLISHED', 'IN_PROGRESS', 'COMPLETED', 'CANCELLED', 'EXPIRED');
CREATE TYPE proposal_status AS ENUM ('PENDING', 'ACCEPTED', 'REJECTED', 'WITHDRAWN');
CREATE TYPE proposal_price_type AS ENUM ('FIXED', 'HOURLY', 'BY_STAGE');
CREATE TYPE booking_status AS ENUM ('SCHEDULED', 'COMPLETED', 'CANCELLED');
CREATE TYPE verification_status AS ENUM ('PENDING', 'APPROVED', 'REJECTED');
CREATE TYPE notification_channel AS ENUM ('PUSH', 'EMAIL', 'WHATSAPP');
```

---

## Tabelas

### users

```sql
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email       VARCHAR(255) NOT NULL UNIQUE,
    phone       VARCHAR(20),
    password_hash VARCHAR(255),                    -- null se social login
    role        user_role NOT NULL,
    is_active   BOOLEAN NOT NULL DEFAULT true,
    email_verified_at TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
```

### refresh_tokens

```sql
CREATE TABLE refresh_tokens (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash  VARCHAR(255) NOT NULL UNIQUE,      -- hash do token opaque
    expires_at  TIMESTAMPTZ NOT NULL,
    revoked_at  TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_refresh_tokens_user ON refresh_tokens(user_id);
```

### customer_profiles

```sql
CREATE TABLE customer_profiles (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id     UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    full_name   VARCHAR(255) NOT NULL,
    avatar_url  VARCHAR(500),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### provider_profiles

```sql
CREATE TABLE provider_profiles (
    id                  UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id             UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    business_name       VARCHAR(255) NOT NULL,
    bio                 TEXT,
    avatar_url          VARCHAR(500),
    nif                 VARCHAR(20),
    is_verified         BOOLEAN NOT NULL DEFAULT false,
    verification_status verification_status NOT NULL DEFAULT 'PENDING',
    avg_rating          NUMERIC(3,2) DEFAULT 0,
    total_reviews       INTEGER DEFAULT 0,
    response_rate       NUMERIC(5,2) DEFAULT 0,    -- percentagem 0-100
    avg_response_hours  NUMERIC(6,2) DEFAULT 0,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### provider_documents

```sql
CREATE TABLE provider_documents (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    provider_id UUID NOT NULL REFERENCES provider_profiles(id) ON DELETE CASCADE,
    doc_type    VARCHAR(50) NOT NULL,              -- 'NIF', 'NIPC', 'CERTIDAO', etc.
    file_url    VARCHAR(500) NOT NULL,
    status      verification_status NOT NULL DEFAULT 'PENDING',
    reviewed_by UUID REFERENCES users(id),
    reviewed_at TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### service_categories

```sql
CREATE TABLE service_categories (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    parent_id   UUID REFERENCES service_categories(id),
    name        VARCHAR(100) NOT NULL,
    slug        VARCHAR(100) NOT NULL UNIQUE,
    icon_url    VARCHAR(500),
    is_active   BOOLEAN NOT NULL DEFAULT true,
    sort_order  INTEGER DEFAULT 0,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_categories_parent ON service_categories(parent_id);
CREATE INDEX idx_categories_slug ON service_categories(slug);
```

### provider_categories

```sql
CREATE TABLE provider_categories (
    provider_id UUID NOT NULL REFERENCES provider_profiles(id) ON DELETE CASCADE,
    category_id UUID NOT NULL REFERENCES service_categories(id) ON DELETE CASCADE,
    PRIMARY KEY (provider_id, category_id)
);
```

### provider_zones

```sql
-- Cada prestador pode ter múltiplas zonas (raio circular ou polígono)
CREATE TABLE provider_zones (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    provider_id UUID NOT NULL REFERENCES provider_profiles(id) ON DELETE CASCADE,
    label       VARCHAR(100),                      -- ex.: "Lisboa", "Margem Sul"
    zone_geom   GEOGRAPHY(GEOMETRY, 4326) NOT NULL, -- ponto + raio ou polígono
    radius_meters INTEGER,                         -- se for zona circular
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_provider_zones_geom ON provider_zones USING GIST(zone_geom);
CREATE INDEX idx_provider_zones_provider ON provider_zones(provider_id);
```

### service_requests

```sql
CREATE TABLE service_requests (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    client_id       UUID NOT NULL REFERENCES users(id),
    category_id     UUID NOT NULL REFERENCES service_categories(id),
    title           VARCHAR(255) NOT NULL,
    description     TEXT NOT NULL,
    location        GEOGRAPHY(POINT, 4326) NOT NULL,
    address_approx  VARCHAR(255),                  -- morada aproximada (visível a todos)
    address_full    VARCHAR(500),                  -- morada exata (só após aceitação)
    radius_meters   INTEGER NOT NULL DEFAULT 25000,
    urgency         VARCHAR(20) NOT NULL DEFAULT 'NORMAL', -- NORMAL, URGENT, FLEXIBLE
    available_from  TIMESTAMPTZ,
    available_until TIMESTAMPTZ,
    status          request_status NOT NULL DEFAULT 'DRAFT',
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_requests_client ON service_requests(client_id);
CREATE INDEX idx_requests_status ON service_requests(status);
CREATE INDEX idx_requests_location ON service_requests USING GIST(location);
CREATE INDEX idx_requests_category ON service_requests(category_id);
```

### request_attachments

```sql
CREATE TABLE request_attachments (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    request_id  UUID NOT NULL REFERENCES service_requests(id) ON DELETE CASCADE,
    file_url    VARCHAR(500) NOT NULL,
    file_type   VARCHAR(50) NOT NULL,              -- 'image/jpeg', 'video/mp4', etc.
    file_size   INTEGER NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### proposals

```sql
CREATE TABLE proposals (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    request_id      UUID NOT NULL REFERENCES service_requests(id),
    provider_id     UUID NOT NULL REFERENCES provider_profiles(id),
    price_amount    NUMERIC(10,2) NOT NULL,
    price_type      proposal_price_type NOT NULL,
    description     TEXT NOT NULL,
    estimated_days  INTEGER,
    suggested_date  TIMESTAMPTZ,
    includes_materials BOOLEAN DEFAULT false,
    warranty_days   INTEGER DEFAULT 0,
    status          proposal_status NOT NULL DEFAULT 'PENDING',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (request_id, provider_id)               -- 1 proposta por prestador por pedido
);

CREATE INDEX idx_proposals_request ON proposals(request_id);
CREATE INDEX idx_proposals_provider ON proposals(provider_id);
CREATE INDEX idx_proposals_status ON proposals(status);
```

### conversations

```sql
CREATE TABLE conversations (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    request_id  UUID NOT NULL REFERENCES service_requests(id),
    client_id   UUID NOT NULL REFERENCES users(id),
    provider_id UUID NOT NULL REFERENCES users(id),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (request_id, client_id, provider_id)
);

CREATE INDEX idx_conversations_client ON conversations(client_id);
CREATE INDEX idx_conversations_provider ON conversations(provider_id);
```

### messages

```sql
CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    conversation_id UUID NOT NULL REFERENCES conversations(id),
    sender_id       UUID NOT NULL REFERENCES users(id),
    content         TEXT,
    attachment_url  VARCHAR(500),
    attachment_type VARCHAR(50),
    read_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_messages_conversation ON messages(conversation_id);
CREATE INDEX idx_messages_created ON messages(conversation_id, created_at DESC);
```

### bookings

```sql
CREATE TABLE bookings (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    request_id      UUID NOT NULL REFERENCES service_requests(id),
    proposal_id     UUID NOT NULL UNIQUE REFERENCES proposals(id),
    client_id       UUID NOT NULL REFERENCES users(id),
    provider_id     UUID NOT NULL REFERENCES provider_profiles(id),
    scheduled_at    TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    status          booking_status NOT NULL DEFAULT 'SCHEDULED',
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_bookings_client ON bookings(client_id);
CREATE INDEX idx_bookings_provider ON bookings(provider_id);
CREATE INDEX idx_bookings_scheduled ON bookings(scheduled_at);
```

### reviews

```sql
CREATE TABLE reviews (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    booking_id      UUID NOT NULL UNIQUE REFERENCES bookings(id),
    client_id       UUID NOT NULL REFERENCES users(id),
    provider_id     UUID NOT NULL REFERENCES provider_profiles(id),
    rating          SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    comment         TEXT,
    tag_punctuality BOOLEAN DEFAULT false,
    tag_quality     BOOLEAN DEFAULT false,
    tag_price       BOOLEAN DEFAULT false,
    tag_communication BOOLEAN DEFAULT false,
    provider_reply  TEXT,
    is_flagged      BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_reviews_provider ON reviews(provider_id);
```

### subscriptions

```sql
CREATE TABLE subscription_plans (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name        VARCHAR(100) NOT NULL,
    price_month NUMERIC(8,2) NOT NULL,
    price_year  NUMERIC(8,2),
    max_leads_month INTEGER,                       -- null = ilimitado
    features    JSONB,
    is_active   BOOLEAN DEFAULT true
);

CREATE TABLE subscriptions (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    provider_id     UUID NOT NULL REFERENCES provider_profiles(id),
    plan_id         UUID NOT NULL REFERENCES subscription_plans(id),
    starts_at       TIMESTAMPTZ NOT NULL,
    ends_at         TIMESTAMPTZ NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_subscriptions_provider ON subscriptions(provider_id);
CREATE INDEX idx_subscriptions_active ON subscriptions(provider_id, is_active, ends_at);
```

### credit_wallets

```sql
CREATE TABLE credit_wallets (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    provider_id UUID NOT NULL UNIQUE REFERENCES provider_profiles(id),
    balance     INTEGER NOT NULL DEFAULT 0,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE credit_transactions (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    wallet_id   UUID NOT NULL REFERENCES credit_wallets(id),
    amount      INTEGER NOT NULL,                  -- positivo = crédito, negativo = débito
    description VARCHAR(255),
    reference_id UUID,                             -- ex.: request_id
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### notifications

```sql
CREATE TABLE notifications (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    channel     notification_channel NOT NULL,
    title       VARCHAR(255) NOT NULL,
    body        TEXT NOT NULL,
    data        JSONB,
    read_at     TIMESTAMPTZ,
    sent_at     TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_notifications_user ON notifications(user_id, created_at DESC);
```

### notification_preferences

```sql
CREATE TABLE notification_preferences (
    user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    channel     notification_channel NOT NULL,
    event_type  VARCHAR(100) NOT NULL,
    enabled     BOOLEAN NOT NULL DEFAULT true,
    PRIMARY KEY (user_id, channel, event_type)
);
```

### audit_logs

```sql
CREATE TABLE audit_logs (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    actor_id    UUID REFERENCES users(id),
    action      VARCHAR(100) NOT NULL,
    entity_type VARCHAR(100),
    entity_id   UUID,
    details     JSONB,
    ip_address  INET,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_logs_actor ON audit_logs(actor_id);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_logs_created ON audit_logs(created_at DESC);
```

---

## Índices de Performance Críticos

```sql
-- Matching: prestadores por zona e categoria
CREATE INDEX idx_pz_geom_gist ON provider_zones USING GIST(zone_geom);

-- Pesquisa de categorias por texto
CREATE INDEX idx_categories_name_trgm ON service_categories USING GIN(name gin_trgm_ops);

-- Pedidos ativos por localização
CREATE INDEX idx_requests_location_gist ON service_requests USING GIST(location);

-- Mensagens não lidas
CREATE INDEX idx_messages_unread ON messages(conversation_id, read_at) WHERE read_at IS NULL;
```

---

## Notas RGPD

- `address_full` em `service_requests`: retornado pela API apenas quando `proposal.status = 'ACCEPTED'`
- Endpoint de anonimização: substitui dados pessoais por `[REMOVED]` e desativa conta
- Logs de auditoria retidos por 2 anos, depois purgados automaticamente
