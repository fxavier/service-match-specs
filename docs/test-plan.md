# Test Plan — ServiMatch

---

## 1. Estratégia

Pirâmide de testes:
- Base: testes unitários (lógica de negócio, utils)
- Meio: testes de integração (módulos + BD + API)
- Topo: testes E2E (fluxos críticos)

Foco no MVP: cobertura nos fluxos críticos (auth, matching, proposals, chat). Não perseguir 100% de cobertura — priorizar valor.

---

## 2. Testes Unitários (Backend — JUnit 5 + Mockito)

### Auth
| ID | Cenário | Resultado esperado |
|----|---------|-------------------|
| UT-AUTH-01 | Registo com email válido e password forte | Utilizador criado, evento publicado |
| UT-AUTH-02 | Registo com email duplicado | Exceção `EmailAlreadyExistsException` |
| UT-AUTH-03 | Registo com password fraca (< 8 chars) | Exceção de validação |
| UT-AUTH-04 | Login com credenciais corretas | Access token + refresh token retornados |
| UT-AUTH-05 | Login com password errada | `InvalidCredentialsException` |
| UT-AUTH-06 | Refresh com token válido | Novo par de tokens, token antigo revogado |
| UT-AUTH-07 | Refresh com token expirado | `TokenExpiredException` |

### Matching
| ID | Cenário | Resultado esperado |
|----|---------|-------------------|
| UT-MATCH-01 | Prestador dentro do raio + categoria correta | Incluído nos resultados |
| UT-MATCH-02 | Prestador fora do raio | Excluído |
| UT-MATCH-03 | Prestador sem plano ativo | Excluído |
| UT-MATCH-04 | Prestador inativo | Excluído |
| UT-MATCH-05 | Score: prestador verificado > não verificado (mesma distância) | Verificado tem score maior |
| UT-MATCH-06 | Score: prestador mais próximo > mais distante (mesmo rating) | Mais próximo tem score maior |
| UT-MATCH-07 | Limite de 10 prestadores notificados | Lista retornada tem máx. 10 |

### Proposals
| ID | Cenário | Resultado esperado |
|----|---------|-------------------|
| UT-PROP-01 | Prestador envia proposta para pedido elegível | Proposta criada com status PENDING |
| UT-PROP-02 | Prestador envia segunda proposta para o mesmo pedido | `DuplicateProposalException` |
| UT-PROP-03 | Cliente aceita proposta | Proposta ACCEPTED, restantes REJECTED, pedido IN_PROGRESS |
| UT-PROP-04 | Prestador retira proposta antes de aceite | Status WITHDRAWN |
| UT-PROP-05 | Aceitar proposta já retirada | `ProposalNotAvailableException` |

### Reviews
| ID | Cenário | Resultado esperado |
|----|---------|-------------------|
| UT-REV-01 | Avaliação com rating 1–5 | Criada com sucesso |
| UT-REV-02 | Avaliação com rating 0 ou 6 | Exceção de validação |
| UT-REV-03 | Avaliação duplicada para o mesmo booking | `ReviewAlreadyExistsException` |
| UT-REV-04 | Avaliação em booking não concluído | `BookingNotCompletedException` |

---

## 3. Testes de Integração (Backend — Spring Boot Test + Testcontainers)

Usar Testcontainers para PostgreSQL + PostGIS + Redis reais.

### Auth API
| ID | Cenário | HTTP | Resultado esperado |
|----|---------|------|--------------------|
| IT-AUTH-01 | POST /auth/register com dados válidos | 201 | Utilizador na BD, email de verificação enviado |
| IT-AUTH-02 | POST /auth/login com credenciais válidas | 200 | access_token no body, cookie rt |
| IT-AUTH-03 | POST /auth/refresh com cookie válido | 200 | Novo access_token |
| IT-AUTH-04 | Acesso a rota protegida sem token | 401 | Erro de autenticação |
| IT-AUTH-05 | Rate limit: 6 tentativas de login falhadas | 429 | Too Many Requests |

### Requests API
| ID | Cenário | HTTP | Resultado esperado |
|----|---------|------|--------------------|
| IT-REQ-01 | POST /requests com dados válidos | 201 | Pedido criado, evento RequestPublishedEvent disparado |
| IT-REQ-02 | POST /requests sem autenticação | 401 | Erro |
| IT-REQ-03 | POST /requests com role PRO | 403 | Forbidden |
| IT-REQ-04 | GET /requests/{id} — cliente dono | 200 | Pedido com address_full |
| IT-REQ-05 | GET /requests/{id} — outro utilizador | 200 | Pedido sem address_full |
| IT-REQ-06 | PUT /requests/{id}/cancel — pedido IN_PROGRESS | 409 | Não pode cancelar |

### Matching
| ID | Cenário | Resultado esperado |
|----|---------|-------------------|
| IT-MATCH-01 | Pedido publicado em Lisboa, prestador com zona Lisboa | Prestador recebe notificação de lead |
| IT-MATCH-02 | Pedido publicado em Lisboa, prestador com zona Porto | Prestador não recebe lead |
| IT-MATCH-03 | Pedido publicado, categoria "Canalização", prestador com categoria "Eletricidade" | Prestador não recebe lead |

### Proposals API
| ID | Cenário | HTTP | Resultado esperado |
|----|---------|------|--------------------|
| IT-PROP-01 | POST /requests/{id}/proposals — PRO elegível | 201 | Proposta criada |
| IT-PROP-02 | POST /requests/{id}/proposals — PRO sem plano | 403 | Forbidden |
| IT-PROP-03 | PUT /proposals/{id}/accept — cliente dono | 200 | Booking criado |
| IT-PROP-04 | GET /requests/{id}/proposals — prestador (não dono) | 403 | Forbidden |

### Chat API
| ID | Cenário | HTTP | Resultado esperado |
|----|---------|------|--------------------|
| IT-MSG-01 | POST /conversations/{id}/messages | 201 | Mensagem criada, notificação enviada |
| IT-MSG-02 | GET /conversations/{id}/messages — utilizador não participante | 403 | Forbidden |

---

## 4. Testes E2E (Playwright — Web Angular)

### Fluxo Completo: Pedido → Proposta → Aceitação

**TC-E2E-01: Cliente cria pedido e recebe proposta**
1. Cliente faz login
2. Navega para "Novo Pedido"
3. Seleciona categoria "Canalização > Reparação de fuga"
4. Preenche descrição, localização, disponibilidade
5. Submete pedido
6. Verifica que pedido aparece na lista com status "Publicado"
7. (Simular) Prestador envia proposta via API
8. Cliente vê notificação de nova proposta
9. Cliente navega para propostas do pedido
10. Verifica que proposta aparece com preço e detalhes
11. Cliente aceita proposta
12. Verifica que pedido passa a "Em Progresso"

**TC-E2E-02: Prestador recebe lead e envia proposta**
1. Prestador faz login
2. Navega para "Leads"
3. Vê pedido publicado na sua zona
4. Abre detalhe do pedido
5. Clica "Enviar Proposta"
6. Preenche preço, descrição, data sugerida
7. Submete proposta
8. Verifica que proposta aparece em "Minhas Propostas" com status "Pendente"

**TC-E2E-03: Chat entre cliente e prestador**
1. Cliente abre conversa com prestador (após proposta enviada)
2. Envia mensagem de texto
3. Prestador recebe notificação
4. Prestador responde
5. Cliente vê resposta em tempo real

**TC-E2E-04: Avaliação pós-serviço**
1. (Setup) Booking marcado como concluído via API
2. Cliente navega para "Agendamentos"
3. Clica "Avaliar" no booking concluído
4. Seleciona 5 estrelas, escreve comentário, seleciona tags
5. Submete avaliação
6. Verifica que avaliação aparece no perfil público do prestador

---

## 5. Testes de Segurança (Manual + Automatizado)

| ID | Teste | Ferramenta |
|----|-------|-----------|
| SEC-01 | SQL Injection nos campos de pesquisa | OWASP ZAP |
| SEC-02 | XSS nos campos de texto livre (descrição, comentário) | OWASP ZAP |
| SEC-03 | Acesso a recursos de outro utilizador (IDOR) | Manual |
| SEC-04 | JWT com assinatura inválida | Manual (curl) |
| SEC-05 | JWT expirado aceite | Manual (curl) |
| SEC-06 | Upload de ficheiro com extensão maliciosa (.php, .exe) | Manual |
| SEC-07 | Rate limiting — brute force no login | Manual (curl loop) |
| SEC-08 | address_full exposto antes de proposta aceite | Manual (curl) |
| SEC-09 | Headers de segurança (HSTS, CSP, X-Frame-Options) | securityheaders.com |

---

## 6. Testes de Performance (Pós-MVP)

Ferramenta: k6 ou Gatling

Cenários:
- 100 utilizadores simultâneos a criar pedidos
- 500 utilizadores a consultar listas de propostas
- Query de matching com 10.000 prestadores na BD

Critério de aceitação: p95 < 300ms para leituras, p95 < 500ms para escritas.

---

## 7. Testes Mobile (Flutter)

| ID | Cenário | Tipo |
|----|---------|------|
| MOB-01 | Criação de pedido com GPS | Widget test |
| MOB-02 | Receber push notification e navegar para lead | Integration test |
| MOB-03 | Chat em tempo real (WebSocket) | Integration test |
| MOB-04 | Offline: mostrar mensagem de erro adequada | Widget test |

---

## 8. Critérios de Aceitação para Deploy

- [ ] Todos os testes unitários passam (0 falhas)
- [ ] Todos os testes de integração passam
- [ ] Testes E2E dos 4 fluxos críticos passam
- [ ] Nenhuma vulnerabilidade crítica ou alta no scan OWASP ZAP
- [ ] Headers de segurança configurados
- [ ] Smoke test em produção: registo → pedido → proposta → aceitação

---

## 9. Ferramentas

| Camada | Ferramenta |
|--------|-----------|
| Unitários (backend) | JUnit 5 + Mockito |
| Integração (backend) | Spring Boot Test + Testcontainers |
| E2E (web) | Playwright |
| Mobile | Flutter test + integration_test |
| Segurança | OWASP ZAP, manual |
| Performance | k6 (pós-MVP) |
| CI | GitHub Actions |
