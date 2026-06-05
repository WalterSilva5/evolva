# 13 — Registro de Decisões de Arquitetura (ADR)

Decisões relevantes já tomadas, com contexto e consequências. Formato ADR enxuto. Status:
**Aceita** | **Proposta** | **Substituída**.

---

### ADR-001 — Usar o template `fullstack-nestjs-angular`
- **Status:** Aceita.
- **Contexto:** havia templates separados; este é um monorepo pronto (auth, usuários,
  créditos, fila, Docker, gerador de módulos).
- **Decisão:** basear o Evolva neste template.
- **Consequências:** ganho grande de tempo (ver [04](04-plano-de-implementacao.md)); herda
  versões do template (NestJS 8, Prisma 4.8, MySQL 8).

### ADR-002 — Front-end em Angular 20 (React como alternativa)
- **Status:** Aceita.
- **Contexto:** o template traz `front/` (Angular, documentado) e `front-react/` (alternativa).
- **Decisão:** adotar **Angular 20** no MVP.
- **Consequências:** reuso direto de NgRx/Tailwind/PWA do template. Trocar para React depois
  é possível, mas custaria reescrever telas.

### ADR-003 — Banco MySQL 8 (default do template)
- **Status:** Aceita.
- **Contexto:** o planejamento inicial supunha PostgreSQL; o template usa MySQL via Prisma.
- **Decisão:** manter **MySQL 8** para não divergir do template.
- **Consequências:** schema segue convenções do template (`@@map`, soft delete). Sem custo de
  migração de banco.

### ADR-004 — Controle de custo de IA via sistema de créditos
- **Status:** Aceita.
- **Contexto:** chamadas de LLM têm custo; o template já tem `credit-account`/`credit-transaction`.
- **Decisão:** debitar créditos por sessão/feedback; crédito diário dá uso gratuito limitado.
- **Consequências:** limite de uso natural + métrica de custo por usuário, sem construir
  cobrança do zero. Política de valores ainda aberta (ver [05](05-mvp-e-roadmap.md)).

### ADR-005 — IA em papéis separados com saída estruturada
- **Status:** Aceita.
- **Contexto:** um único prompt genérico mistura encenar e avaliar, piorando qualidade.
- **Decisão:** separar **interlocutor / observador / coach / gerador de plano**, cada um com
  prompt próprio e saída validada por schema (doc [07](07-design-de-prompts-ia.md)).
- **Consequências:** mais chamadas de IA (custo/latência), porém maior qualidade e
  testabilidade; o personagem não "quebra o papel" para avaliar.

### ADR-006 — WebSocket para o role-play interativo
- **Status:** Aceita.
- **Contexto:** a conversa precisa de streaming fluido; REST puro daria UX pobre.
- **Decisão:** usar **Nest WebSocket Gateway** para o diálogo; REST para o resto.
- **Consequências:** adiciona `@nestjs/websockets` (não vem no template) e estado de sessão.

### ADR-007 — Texto antes de voz no MVP
- **Status:** Aceita.
- **Contexto:** voz agrega custo/UX e não é pré-requisito para validar a hipótese.
- **Decisão:** MVP só **texto**; voz (STT/TTS) fica para o pós-MVP.
- **Consequências:** time-to-MVP menor; arquitetura já prevê o canal `VOICE` para depois.

### ADR-008 — Profundidade antes de amplitude no conteúdo
- **Status:** Aceita.
- **Contexto:** validar o loop completo exige uma habilidade bem feita, não muitas rasas.
- **Decisão:** MVP com **uma** habilidade ("Iniciar conversas") completa.
- **Consequências:** catálogo cresce no pós-MVP (≈3d/habilidade, doc [04](04-plano-de-implementacao.md)).

---

## Decisões ainda em aberto (viram ADR quando decididas)
- Provedor/modelo de LLM e política de créditos por sessão.
- Canais de apoio (encaminhamento) por região/idioma.
- Estratégia de testes de qualidade da IA (ver [15](15-estrategia-de-testes.md)).
