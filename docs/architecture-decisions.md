# Architecture Decisions — ServiMatch

---

## ADR-001: Monolito Modular (Spring Modulith) em vez de Microserviços

**Estado:** Aceite

**Contexto:**
Projeto em fase inicial (MVP). Equipa pequena. Complexidade operacional de microserviços (service discovery, distributed tracing, múltiplos deployments) não se justifica nesta fase.

**Decisão:**
Usar Spring Boot com Spring Modulith para organizar o código em módulos com fronteiras claras (packages com API pública explícita), comunicação via eventos de domínio internos.

**Consequências:**
- Positivo: deploy simples (1 JAR), debugging fácil, sem latência de rede entre módulos
- Positivo: módulos bem isolados facilitam extração futura para microserviços se necessário
- Negativo: escala vertical em vez de horizontal por módulo (aceitável no MVP)
- Negativo: um bug crítico pode afetar todo o processo (mitigado com testes e circuit breakers internos)

---

## ADR-002: PostgreSQL + PostGIS para Dados Geoespaciais

**Estado:** Aceite

**Contexto:**
O matching geográfico é o core do produto. Precisamos de queries eficientes por raio/zona.

**Decisão:**
PostgreSQL com extensão PostGIS. Usar `geography` type e `ST_DWithin` para queries de proximidade com índices GIST.

**Alternativas consideradas:**
- MongoDB com geo queries: menos maduro para joins relacionais complexos
- Elasticsearch com geo: overhead operacional desnecessário no MVP
- Cálculo em memória (Haversine no Java): não escala com muitos prestadores

**Consequências:**
- PostGIS é battle-tested e suportado por todos os cloud providers
- Índices GIST garantem performance em queries geoespaciais
- Curva de aprendizagem ligeiramente maior para a equipa

---

## ADR-003: JWT com Refresh Token Rotation

**Estado:** Aceite

**Contexto:**
Necessidade de autenticação stateless para suportar web e mobile com a mesma API.

**Decisão:**
- Access token: JWT, expiração 15 minutos, guardado em memória no cliente
- Refresh token: opaque token, expiração 7 dias, guardado em httpOnly cookie (web) ou secure storage (mobile)
- Rotação: cada uso do refresh token gera um novo par (invalidando o anterior)

**Consequências:**
- Stateless para access token (sem consulta a BD por request)
- Refresh tokens armazenados em BD para permitir revogação
- Proteção contra token theft via rotação

---

## ADR-004: Comunicação entre Módulos via Spring ApplicationEvents

**Estado:** Aceite

**Contexto:**
Módulos precisam de reagir a eventos de outros módulos (ex.: Matching reage a RequestPublished) sem acoplamento direto.

**Decisão:**
Usar `ApplicationEventPublisher` do Spring para eventos síncronos dentro do mesmo processo. Para integrações externas (email, push), usar eventos assíncronos com `@Async` ou, futuramente, outbox pattern com Kafka.

**Alternativas consideradas:**
- Chamadas diretas entre serviços: cria acoplamento forte, viola fronteiras do Modulith
- Kafka desde o início: overhead operacional desnecessário no MVP

**Consequências:**
- Simples de implementar e testar
- Transacional: evento publicado na mesma transação (ou após commit com `@TransactionalEventListener`)
- Limitação: não há retry automático em caso de falha do handler (mitigado com outbox pattern quando necessário)

---

## ADR-005: Angular para Web, Flutter para Mobile

**Estado:** Aceite

**Contexto:**
Necessidade de interface web (cliente, prestador, admin) e app mobile (cliente e prestador).

**Decisão:**
- Web: Angular 17 com Tailwind CSS
- Mobile: Flutter (iOS + Android com uma codebase)

**Alternativas consideradas:**
- React: igualmente válido, Angular escolhido por estrutura mais opinionada (adequada para equipa)
- React Native: Flutter tem melhor performance nativa e UI consistente
- PWA apenas: experiência mobile inferior (GPS, câmara, push notifications)

**Consequências:**
- Flutter permite partilhar lógica de negócio entre iOS e Android
- Angular tem estrutura clara para apps enterprise com múltiplos roles
- Duas tecnologias frontend para manter (aceitável dado os diferentes casos de uso)

---

## ADR-006: Armazenamento de Ficheiros em S3-Compatible

**Estado:** Aceite

**Contexto:**
Clientes e prestadores fazem upload de fotos, documentos e vídeos.

**Decisão:**
Usar armazenamento S3-compatible (AWS S3 ou Cloudflare R2). Backend gera presigned URLs para upload direto do cliente, sem passar pelo servidor.

**Consequências:**
- Upload direto reduz carga no servidor
- Presigned URLs com expiração curta (15 min) para segurança
- Validação de tipo/tamanho feita no backend antes de gerar a URL
- Ficheiros de documentos KYC em bucket privado separado

---

## ADR-007: Sem DDD Formal

**Estado:** Aceite

**Contexto:**
O sistema tem complexidade moderada. DDD completo (aggregates, value objects, domain services, repositories por aggregate) adiciona cerimónia sem benefício proporcional nesta fase.

**Decisão:**
Usar arquitetura em camadas simples dentro de cada módulo: Controller → Service → Repository (Spring Data JPA). Entidades JPA simples. Lógica de negócio nos Services.

**Consequências:**
- Código mais simples e direto
- Mais fácil para novos membros da equipa
- Se a complexidade crescer, pode-se introduzir padrões DDD incrementalmente por módulo

---

## ADR-008: Redis para Cache e Rate Limiting

**Estado:** Aceite

**Contexto:**
Necessidade de cache para dados frequentemente lidos (categorias, perfis públicos) e rate limiting por IP/utilizador.

**Decisão:**
Redis como cache de segundo nível e para Bucket4j (rate limiting). TTL curto para dados mutáveis (5 min), TTL longo para dados estáticos (categorias: 1h).

**Consequências:**
- Reduz carga na BD para leituras frequentes
- Rate limiting distribuído (funciona com múltiplas instâncias do backend)
- Dependência operacional adicional (Redis deve estar disponível)
