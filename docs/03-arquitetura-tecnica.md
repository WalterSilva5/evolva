# 03 — Arquitetura Técnica

> **Base do projeto:** template `project-templates/fullstack-nestjs-angular` (monorepo
> `back/` + `front/`). Esta etapa é de planejamento; nenhum código foi escrito ainda. As
> versões abaixo são as que o template já traz.

## 3.1 Stack (definida pelo template)

| Camada | Tecnologia | Situação |
|--------|-----------|----------|
| Backend / API | **NestJS 8** (TypeScript), prefixo `/api`, Swagger em `/api/docs` | Pronto no template. |
| ORM / Banco | **Prisma 4.8** + **MySQL 8** | Pronto (migrations versionadas + seed). |
| Cache / filas | **Redis** + **Bull** | Pronto (fila `email` como referência de job). |
| Auth | **JWT (local + refresh)**, **Google OAuth**, reset de senha | Pronto (guard global; `@unprotected()` libera rota). |
| Frontend | **Angular 20** (standalone) + Tailwind + Bootstrap + **NgRx** + SweetAlert2 | Pronto (`front/`). |
| Mobile / PWA | **Capacitor** + manifest PWA | Pronto (empacotamento disponível). |
| IA / LLM | **Claude API (Anthropic)** | **A adicionar** (módulo novo). |
| Tempo real | **WebSocket** (Nest Gateway, `@nestjs/websockets`) | **A adicionar** (streaming do role-play). |
| Voz (pós-MVP) | **STT + TTS** | A adicionar; stack já existe no ambiente (`wsi-stt`, XTTS). |

> **Front-end definido: Angular 20** (front principal e totalmente documentado do template).
> O template também traz uma variante **React** em `front-react/` como alternativa; trocar é
> possível, mas o plano assume Angular. Confirmar em [05](05-mvp-e-roadmap.md).

### O que o template já entrega (reaproveitar, não recriar)
- **Auth completo**, **User/perfil**, **app-config** (chave/valor), **health**, módulo
  **base** (CRUD genérico + paginação) e **fila Bull** de exemplo.
- **Sistema de créditos** (`credit-account` + `credit-transaction`, com crédito diário) —
  aproveitado para **controlar custo/uso de IA** (ver 3.4 e 3.6).
- **Gerador de módulos** (`back/module-generator/generate-module.py`) — scaffolda
  controller + service + repository + DTOs no padrão do template, acelerando os módulos de
  domínio novos.

## 3.2 Visão de componentes

```
┌─────────────┐      HTTPS / WS      ┌───────────────────────────┐
│  Angular 20 │ ───────────────────► │       API (NestJS 8)       │
│  (front/)   │ ◄─────────────────── │  [prontos no template]     │
└─────────────┘                      │   Auth · User · Credits    │
                                     │   AppConfig · Health · Base│
                                     │  [novos — domínio Evolva]  │
                                     │   Skill · Goal · Plan      │
                                     │   Session (role-play, WS)  │
                                     │   Feedback · Journal       │
                                     │   Progress                 │
                                     │   AI Orchestration ────────┼──► Claude API
                                     │   Voice (pós-MVP) ─────────┼──► STT / TTS
                                     └──────────┬─────────────────┘
                                          ┌─────┴──────┐
                                          │  Bull/Redis │  (jobs de IA assíncronos)
                                          └─────┬──────┘
                                       ┌────────┴────────┐
                                       │     MySQL 8     │
                                       └─────────────────┘
```

## 3.3 Módulos do backend (NestJS)

**Reaproveitados do template** (configurar, não construir):
- **auth**, **user**, **app-config**, **health**, **base**.
- **credit-account / credit-transaction** — passam a contabilizar consumo de IA: cada
  sessão de role-play e/ou feedback debita créditos; crédito diário dá uso gratuito limitado.
- **email** (fila Bull) — referência para os jobs assíncronos de IA.

**Novos (domínio Evolva)** — criados via gerador de módulos quando couber:
- **skill** — catálogo de habilidades comportamentais (níveis, cenários,
  comportamentos-alvo). Conteúdo curado, não gerado livremente.
- **goal** — meta(s) do usuário, vinculadas a habilidades.
- **plan** — trilha personalizada; geração inicial e adaptação. Orquestra chamadas à IA.
- **session** — ciclo de vida do role-play; gateway WebSocket; persiste transcrições.
- **feedback** — avaliação do observador + feedback do coach por sessão.
- **progress** — métricas, streak, conquistas.
- **journal** — reflexões pós-missão (autorrelato).
- **ai** (transversal) — abstração sobre o LLM: montagem de prompt, contexto, guardrails,
  parsing de saída estruturada, prompt caching. Não é um módulo de domínio.
- **voice** (pós-MVP) — integração STT/TTS.

## 3.4 Camada de IA (detalhe)

O módulo `ai` isola o resto da aplicação do provedor de LLM:

- **Prompt templates versionados** por papel (interlocutor, observador, coach,
  gerador de plano).
- **Contexto da sessão:** meta, habilidade, nível, cenário, histórico da conversa,
  comportamentos-alvo.
- **Saída estruturada** (JSON) para feedback e avaliação, validada por schema.
- **Guardrails:** detecção de conteúdo sensível/sinais de crise → resposta de
  encaminhamento (ver [05](05-mvp-e-roadmap.md)).
- **Prompt caching** para reduzir custo/latência (instruções de sistema e definição da
  habilidade são estáveis dentro de uma sessão).
- **Jobs assíncronos via Bull/Redis** para tarefas pesadas/não interativas (geração do
  plano inicial, feedback elaborado) — seguindo o padrão do módulo `email` do template.
- **Contabilização de custo via créditos:** cada chamada relevante debita o
  `credit-account` do usuário, dando limite de uso natural e métrica de custo por usuário.
- **Abstração de provedor** para trocar/atualizar modelo sem tocar nos módulos de negócio.

## 3.5 Modelo de dados (entidades principais)

Esboço conceitual — schema final no `back/prisma/schema.prisma` (MySQL). **User**,
**CreditAccount** e **CreditTransaction** já existem no template; as demais entidades são
novas. Seguir as convenções do template (soft delete via `deletedAt`, `@@map` para nome de
tabela).

- **User** *(existe)* — credenciais, perfil, papéis. Estender com preferências do Evolva.
- **CreditAccount / CreditTransaction** *(existem)* — passam a registrar consumo de IA.
- **Assessment** — respostas da avaliação inicial e escalas de autopercepção (linha de base).
- **Skill** — habilidade comportamental (catálogo). Tem muitos **SkillLevel**.
- **SkillLevel** — nível de dificuldade; contém **Scenario**(s) e comportamentos-alvo.
- **Scenario** — descrição do role-play (papel da IA, contexto, objetivo).
- **Goal** — meta do usuário; referencia Skill(s).
- **Plan** — trilha do usuário para uma Goal.
- **PlanItem** — passo da trilha (aponta para Scenario/SkillLevel; tem status/ordem).
- **Session** — uma execução de role-play (PlanItem, timestamps, canal: texto/voz).
- **Message** — turnos da conversa da sessão (papel, conteúdo).
- **Feedback** — avaliação do observador + texto do coach, ligado à Session.
- **JournalEntry** — reflexão pós-missão (autorrelato, escala de ansiedade etc.).
- **ProgressSnapshot** / métricas derivadas — streak, níveis concluídos, evolução.

Relações-chave: `User 1—N Goal`, `Goal 1—1 Plan`, `Plan 1—N PlanItem`,
`PlanItem 1—N Session`, `Session 1—N Message`, `Session 1—1 Feedback`.

## 3.6 Integrações e infraestrutura

- **LLM:** Claude API (chave em variável de ambiente; consumo debitado em créditos por usuário).
- **E-mail:** já configurado no template (fila Bull) — reusar para reset de senha e, no
  pós-MVP, nudges.
- **Voz (pós-MVP):** serviços STT/TTS internos já existentes no ambiente.
- **Observabilidade:** logs estruturados, métricas de uso de IA (tokens/custo por sessão).
- **Ambientes:** `docker-compose.yml` do template sobe MySQL + Redis + API (migrations +
  seed automáticos) + front. Homologação/produção a definir.

## 3.7 Privacidade e dados sensíveis

As conversas de treino e reflexões são **dados pessoais sensíveis** (revelam inseguranças,
contexto emocional). Premissas de design:

- Minimização: coletar só o necessário para o coaching.
- Controle do usuário: poder exportar e **apagar** seus dados/conversas.
- Transparência sobre o uso de IA e envio de conteúdo ao provedor de LLM.
- Conformidade com **LGPD** — detalhamento e checklist legal entre as questões abertas em
  [05](05-mvp-e-roadmap.md).
