# 14 — Configuração e Variáveis de Ambiente

Referência de configuração para quando o scaffolding começar (E0). Combina o que o template
já traz com o que o Evolva precisa adicionar.

> Nunca commitar `.env` real — apenas `.env.example` (convenção do template). Secrets ficam
> fora do versionamento.

## 14.1 Variáveis já existentes no template (backend)
| Variável | Descrição |
|----------|-----------|
| `PORT` | Porta da API (default 5000) |
| `DATABASE_URL` | Conexão MySQL (Prisma) |
| `AT_SECRET` / `RT_SECRET` | Secrets dos JWT access/refresh |
| `JWT_ACCESS_LIFETIME` / `JWT_REFRESH_LIFETIME` | Validade dos tokens |
| `REDIS_HOST` / `REDIS_PORT` | Redis (filas Bull) |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_CALLBACK_URL` | OAuth Google (opcional) |
| `EMAIL_HOST` / `EMAIL_PORT` / `EMAIL_USER` / `EMAIL_PASSWORD` / `EMAIL_FROM` | SMTP (fila de e-mail) |
| `FRONTEND_URL` | URL do front (CORS, links de e-mail) |

## 14.2 Variáveis novas do Evolva (a adicionar)
| Variável | Descrição | Obrigatória |
|----------|-----------|-------------|
| `ANTHROPIC_API_KEY` | Chave da Claude API | Sim |
| `AI_MODEL` | Modelo do LLM usado pelos papéis de IA | Sim |
| `AI_MAX_TOKENS` | Limite de tokens por resposta | Sim |
| `AI_REQUEST_TIMEOUT_MS` | Timeout das chamadas de IA | Não (default) |
| `WS_PATH` | Caminho do namespace WebSocket (ex.: `/ws/session`) | Não (default) |
| `CREDITS_DAILY_FREE` | Crédito diário gratuito por usuário | Sim |
| `CREDITS_COST_SESSION` | Custo (créditos) de uma sessão de role-play | Sim |
| `CREDITS_COST_FEEDBACK` | Custo (créditos) de gerar feedback | Sim |
| `SAFETY_RESOURCES_REGION` | Conjunto de canais de apoio por região/idioma | Sim |

> Valores de créditos e o modelo de LLM dependem das decisões abertas em [05](05-mvp-e-roadmap.md)
> §5.8 e da política de custo descrita em [07](07-design-de-prompts-ia.md) §7.7.

## 14.3 Configuração de runtime do frontend
O front Angular lê config em runtime de `front/public/config.json` (não em build):
| Chave | Descrição |
|-------|-----------|
| `apiUrl` | URL da API (default `http://localhost:5000/api`) |
| `wsUrl` | URL do WebSocket de sessão (**novo**) |
| `app.name` | "Evolva" |
| `app.version` | Versão exibida |
| `app.theme` | Tema visual |

Base para produção: `front/public/config.example.json`.

## 14.4 Subida local (referência do template)
```bash
cp back/.env.example back/.env        # ajustar secrets + vars novas (14.2)
docker compose up --build             # MySQL + Redis + API (migrations/seed) + front
# front :4200 · api :5000/api · swagger :5000/api/docs
```

## 14.5 Checklist de configuração antes do primeiro treino end-to-end
- [ ] `ANTHROPIC_API_KEY` e `AI_MODEL` definidos.
- [ ] Política de créditos (`CREDITS_*`) definida e seedada nas contas.
- [ ] `SAFETY_RESOURCES_REGION` preenchido (canais de apoio reais).
- [ ] `wsUrl` no `config.json` do front apontando para o gateway.
- [ ] Habilidade "Iniciar conversas" seedada (doc [06](06-habilidade-iniciar-conversas.md)).
