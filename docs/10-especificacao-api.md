# 10 — Especificação de API (REST + WebSocket)

Endpoints dos **módulos novos** do Evolva. Convenções do template: prefixo global `/api`,
guard JWT global (rotas protegidas por padrão; públicas usam `@unprotected()`), DTOs com
class-validator, Swagger em `/api/docs`, paginação via módulo `base`.

> Esboço de design — assinaturas finais definidas na implementação. Auth, usuários e créditos
> já têm endpoints no template e **não** são repetidos aqui.

## 10.1 Convenções
- Base URL: `/api`. Respostas JSON. Erros via exceptions do Nest (404/403/400…).
- Autenticação: `Authorization: Bearer <accessToken>` (refresh já existe no template).
- Paginação: `?page=&pageSize=` (padrão do módulo `base`).
- IDs são inteiros (auto-increment, MySQL).

## 10.2 Skills (catálogo) — `/api/skills`
| Método | Rota | Descrição | Acesso |
|--------|------|-----------|--------|
| GET | `/skills` | Lista habilidades ativas | autenticado |
| GET | `/skills/:id` | Detalhe (níveis, cenários, rubrica) | autenticado |
| POST | `/skills` | Cria habilidade | ADMIN |
| PUT | `/skills/:id` | Atualiza | ADMIN |

## 10.3 Avaliação — `/api/assessments`
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/assessments/questionnaire?skillId=` | Retorna o questionário (doc 11) |
| POST | `/assessments` | Envia respostas → cria `Assessment`, calcula `baselineAnxiety` e `startingLevel` |
| GET | `/assessments/me` | Última avaliação do usuário |

## 10.4 Metas — `/api/goals`
| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/goals` | Cria meta (skillId, title, motivation) → dispara geração de plano (job Bull) |
| GET | `/goals/me` | Metas do usuário |
| GET | `/goals/:id` | Detalhe |
| PATCH | `/goals/:id` | Pausar/concluir |

## 10.5 Plano — `/api/plans`
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/plans/:id` | Plano + itens (trilha) |
| GET | `/goals/:goalId/plan` | Plano da meta |
| POST | `/plans/:id/regenerate` | Recalcula/adapta a trilha (job Bull) |

## 10.6 Sessões — `/api/sessions`
| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/sessions` | Inicia sessão para um `planItemId` (debita crédito ao concluir) |
| GET | `/sessions/:id` | Sessão + mensagens |
| POST | `/sessions/:id/end` | Encerra → enfileira avaliação (observador) + feedback (coach) |
| GET | `/sessions/me` | Histórico de sessões |

> O **diálogo em tempo real** acontece via WebSocket (10.10), não por REST.

## 10.7 Feedback — `/api/feedbacks`
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/sessions/:id/feedback` | Feedback da sessão (reforço, ajustes, próximo passo, rubrica) |

## 10.8 Diário — `/api/journal`
| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/journal` | Cria reflexão (missionDone, anxietyBefore/After, note) |
| GET | `/journal/me` | Lista reflexões |

## 10.9 Progresso — `/api/progress`
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/progress/me` | Streak, sessões, níveis concluídos, evolução de ansiedade e rubrica |

## 10.10 WebSocket — namespace `/ws/session`
Streaming do role-play (doc [07](07-design-de-prompts-ia.md)).

**Cliente → servidor**
| Evento | Payload | Descrição |
|--------|---------|-----------|
| `session:join` | `{ sessionId }` | Entra na sala da sessão |
| `message:send` | `{ sessionId, content }` | Fala do usuário |
| `session:end` | `{ sessionId }` | Encerra (equivale ao POST `/end`) |

**Servidor → cliente**
| Evento | Payload | Descrição |
|--------|---------|-----------|
| `message:token` | `{ token }` | Streaming token a token da fala da IA |
| `message:done` | `{ messageId }` | Fim da fala da IA |
| `session:ended` | `{ sessionId }` | Sessão encerrada; feedback em processamento |
| `safety:redirect` | `{ message, resources }` | Guardrail acionado (doc 07 §7.6) |
| `error` | `{ code, message }` | Erro (ex.: sem créditos, IA indisponível) |

## 10.11 Respostas de erro relevantes
- `402`/`403` **sem créditos** para iniciar sessão de IA → front mostra empty state de créditos.
- `403` cenário/plano de outro usuário.
- `409` tentar iniciar sessão em `PlanItem` já concluído.
- `503` IA indisponível → permitir retomar sem perder transcrição.
