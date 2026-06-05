# 04 — Plano de Implementação

Plano organizado em **épicos** com tarefas e **esforço em homem-dia** (`Xd` = X dias de
trabalho de 8h). Os documentos **não** prescrevem quantas pessoas atuam nem prazos de
calendário: a conversão de homem-dia para cronograma e a alocação de equipe são decisão de
quem conduz o projeto.

> **Base:** template `fullstack-nestjs-angular` (NestJS 8 + Prisma/MySQL + Bull/Redis +
> Angular 20). Auth, usuário, créditos, fila, app-config, health, módulo base, Docker e
> gerador de módulos **já vêm prontos** — as estimativas abaixo já descontam isso.

## 4.1 Resumo

| Épico | Objetivo | Esforço | Escopo |
|-------|----------|--------:|--------|
| E0 — Setup e fundação | Subir o template, módulo de IA, WebSocket, créditos→IA | **6d** | MVP |
| E1 — Domínio comportamental | 1ª habilidade-alvo estruturada + modelo de catálogo | **5d** | MVP |
| E2 — Onboarding e avaliação | Meta, avaliação inicial, geração do plano | **7d** | MVP |
| E3 — Role-play por texto | Coração do produto: sessão de treino com IA | **9d** | MVP |
| E4 — Feedback | Observador + coach + UI de feedback | **6d** | MVP |
| E5 — Progresso, missões e reflexão | Loop de aplicação real e adaptação do plano | **10d** | MVP |
| E6 — Segurança e privacidade | Guardrails, LGPD, revisão de conteúdo | **6d** | MVP |
| E7 — Qualidade e release | Testes, hardening, deploy de homologação | **8d** | MVP |
| **Total MVP** | | **~57d** | |
| E8 — Voz | Role-play falado (STT + TTS) | **6d** | Pós-MVP |
| E9 — Catálogo expandido | Novas habilidades (≈3d por habilidade) | **3d+/un** | Pós-MVP |
| E10 — Nudges e lembretes | Push/e-mail (fila já existe), agendamento | **2d** | Pós-MVP |
| E11 — Gamificação avançada | Conquistas, metas sociais | **4d** | Pós-MVP |

> O total de ~57d é estimativa de esforço, **não** de duração; depende de quantas pessoas e
> em paralelo — decisão da liderança do projeto. (O template reduz o esforço em ~7d ante uma
> base do zero, sobretudo em auth, infra e scaffolding.)

## 4.2 Ordem e dependências

```
E0 ──► E1 ──► E2
   └──────────┴──► E3 ──► E4 ──► E5
E6 (transversal, começa cedo, valida antes do release)
E7 (fecha o MVP)
E8–E11 (pós-MVP)
```

- **E0** é pré-requisito de tudo.
- **E1** (domínio) destrava E2 e E3.
- **E3** destrava E4; **E4** destrava parte de E5.
- **E6** é transversal: guardrails entram junto com E3/E4; LGPD e revisão de conteúdo
  devem estar prontos **antes** do release (E7).

---

## 4.3 Detalhe dos épicos (MVP)

### E0 — Setup e fundação — 6d
- Copiar o template para `evolva/`, ajustar identidade do app (nome, `front/public/config.json`,
  `app-config`, README), subir com Docker e validar auth/seed/Swagger — **1d**.
- Limpar/decidir o que fica do template: o **sistema de créditos** será reaproveitado para
  IA; remover exemplos não usados — **1d**.
- Módulo **`ai`**: abstração da Claude API, prompt caching, saída estruturada validada por
  schema, base de guardrails, **job Bull** para chamadas assíncronas — **3d**.
- Base do **gateway WebSocket** para sessões + débito de créditos por chamada de IA — **1d**.

> Não precisa construir: auth (JWT+refresh+OAuth), user/perfil, migrations base, fila,
> health, módulo base e Docker já vêm do template.

### E1 — Domínio comportamental — 5d
- Estruturar a 1ª habilidade-alvo completa ("Iniciar conversas"): níveis, cenários,
  comportamentos-alvo observáveis, armadilhas — **2d** *(requer revisão de conteúdo, ver E6)*.
- Modelo `Skill` / `SkillLevel` / `Scenario` (via gerador de módulos) + migration + seed — **2d**.
- `Goal` e vínculo meta↔habilidade (via gerador) — **1d**.

### E2 — Onboarding e avaliação — 7d
- Fluxo de onboarding com escolha de meta (back + front; perfil/auth já prontos) — **2d**.
- Questionário de avaliação inicial + persistência (`Assessment`, linha de base/escala) — **2d**.
- Geração do plano inicial via IA (`Plan` / `PlanItem`) em job Bull, a partir de meta +
  avaliação — **3d**.

### E3 — Role-play por texto — 9d *(coração do MVP)*
- Ciclo de vida da sessão sobre o gateway WebSocket (criar, conduzir, encerrar) — **2d**.
- Orquestração de IA no papel de **interlocutor**, com contexto de cenário/nível — **3d**.
- UI de chat de treino (Angular), com streaming das mensagens — **3d**.
- Persistência de `Session` / `Message` — **1d**.

### E4 — Feedback — 6d
- Papel **observador**: avaliação estruturada contra os comportamentos-alvo — **2d**.
- Papel **coach**: geração de feedback estruturado (reforço + 1–2 ajustes + próximo passo) — **2d**.
- UI de feedback pós-sessão (Angular) — **2d**.

### E5 — Progresso, missões e reflexão — 10d
- Missão no mundo real: sugestão pela IA + marcação de conclusão — **2d**.
- Diário / reflexão pós-missão (`JournalEntry`, autorrelato) — back + front — **2d**.
- Painel de progresso básico (sessões, níveis concluídos, streak) — back + front — **3d**.
- Adaptação do plano com base em desempenho + autorrelato — **3d**.

### E6 — Segurança e privacidade — 6d
- Guardrails de IA: detecção de sinais de sofrimento/crise → mensagem de encaminhamento a
  ajuda profissional — **2d**.
- Disclaimers, consentimento, exportar/apagar dados do usuário (LGPD básico) — **3d**.
- Coordenação da **revisão do conteúdo comportamental por profissional** — **1d** *(esforço
  de coordenação; a revisão em si é externa ao desenvolvimento)*.

### E7 — Qualidade e release — 8d
- Testes (unitários + e2e dos fluxos principais: onboarding, sessão, feedback) — **4d**.
- Hardening, tratamento de erros e **limites de uso/custo de IA** (créditos já dão a base) — **2d**.
- Documentação técnica e de uso — **1d**.
- Deploy em ambiente de homologação (template já é dockerizado) — **1d**.

---

## 4.4 Épicos pós-MVP

### E8 — Voz — 6d
- Integração STT (fala → texto) na sessão — **2d**.
- Integração TTS (resposta da IA → voz) — **2d**.
- Ajustes de UX para sessão falada (turnos, latência) — **2d**.
- *Aproveita a stack de voz já existente no ambiente.*

### E9 — Catálogo expandido — ~3d por habilidade
- Cada nova habilidade: estruturar níveis/cenários/comportamentos + seed + revisão.

### E10 — Nudges e lembretes — 2d
- Push/e-mail (fila Bull já configurada), agendamento de treinos, lembretes de constância.

### E11 — Gamificação avançada — 4d
- Conquistas, metas, elementos sociais.

---

## 4.5 Marcos (definição de "pronto")

- **M1 — Fundação pronta:** E0 concluído; template no ar como `evolva`, é possível
  autenticar e chamar a IA com saída estruturada e débito de créditos.
- **M2 — Primeiro treino end-to-end:** E1+E2+E3 — usuário define meta, recebe plano e faz
  uma sessão de role-play por texto.
- **M3 — Loop completo:** +E4+E5 — sessão gera feedback, missão real e reflexão, e o plano
  se adapta.
- **M4 — MVP lançável:** +E6+E7 — guardrails, LGPD, testes e deploy de homologação prontos.
